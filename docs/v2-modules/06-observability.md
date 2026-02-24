# Module 06 — Observability

## Table of Contents
1. [System Monitoring](#system-monitoring)
2. [ML Monitoring](#ml-monitoring)
3. [Chatbot Monitoring](#chatbot-monitoring)
4. [Logging & Alerting](#logging--alerting)
5. [Dashboard Overview](#dashboard-overview)

---

## System Monitoring

### FalkorDB

| Metric | Description | Alert Threshold |
|---|---|---|
| `falkordb_memory_bytes` | RAM used by FalkorDB process | > 80% of allocated RAM |
| `falkordb_query_latency_p99_ms` | p99 query execution time | > 50 ms |
| `falkordb_query_latency_p50_ms` | p50 query execution time | > 10 ms |
| `falkordb_graph_nodes_total` | Total node count in CRKG | Alert if drops > 5% unexpectedly |
| `falkordb_graph_edges_total` | Total edge count in CRKG | Alert if drops > 5% unexpectedly |
| `falkordb_queries_per_second` | Query throughput | < 10 during business hours |
| `falkordb_connected_clients` | Active connections | > 100 |

### CocoIndex Pipeline

| Metric | Description | Alert Threshold |
|---|---|---|
| `pipeline_sync_lag_seconds` | Time between CDC event and FalkorDB write | > 300 s (5 min) |
| `pipeline_events_processed_total` | Total events processed | — |
| `pipeline_events_failed_total` | Total events in dead-letter queue | > 100 |
| `pipeline_indexing_throughput_eps` | Events per second indexed | < 10 during batch |
| `pipeline_llm_extraction_latency_p95_ms` | LLM extraction call p95 | > 3 000 ms |
| `pipeline_dlq_size` | Dead-letter queue depth | > 50 items |

### API Gateway (FastAPI)

| Metric | Description | Alert Threshold |
|---|---|---|
| `api_request_latency_p50_ms` | p50 end-to-end API latency | > 500 ms |
| `api_request_latency_p95_ms` | p95 end-to-end API latency | > 1 500 ms |
| `api_request_latency_p99_ms` | p99 end-to-end API latency | > 2 500 ms |
| `api_error_rate_percent` | % of 5xx responses | > 1% |
| `api_requests_per_second` | Total RPS | — |
| `api_rate_limited_total` | 429 responses issued | — |

### GPT-4o (OpenAI API)

| Metric | Description | Alert Threshold |
|---|---|---|
| `openai_api_latency_p95_ms` | p95 time to first token | > 3 000 ms |
| `openai_tokens_used_input_total` | Cumulative input tokens | Billing alert > $10/day |
| `openai_tokens_used_output_total` | Cumulative output tokens | Billing alert |
| `openai_api_errors_total` | API error count (5xx, rate limit) | > 5 in 5 min |
| `openai_cost_usd_daily` | Estimated daily cost | > $5/day |

---

## ML Monitoring

### GNN Model Quality

| Metric | Description | Alert Threshold |
|---|---|---|
| `gnn_ndcg_at_10` | NDCG@10 on test set after each nightly run | Drops > 5% vs baseline |
| `gnn_hit_rate_at_10` | Hit Rate@10 on test set | Drops > 5% vs baseline |
| `gnn_training_loss_final` | Final training loss | Increases > 20% vs previous run |
| `gnn_training_duration_minutes` | Nightly training duration | > 180 min (6:00 AM deadline) |
| `gnn_recommended_edges_written` | `RECOMMENDED_FOR` edges written to FalkorDB | < 90% of previous run |

### Embedding Distribution

Monitored nightly after training:

| Check | Method | Alert |
|---|---|---|
| Embedding drift | Cosine similarity between old and new user embeddings | Mean cosine < 0.7 |
| Embedding collapse | Std deviation of embedding norms | < 0.01 (all embeddings collapsing to same vector) |

### Graph Quality

| Check | Cypher Query | Alert |
|---|---|---|
| Orphan nodes (no edges) | `MATCH (n) WHERE NOT (n)--() RETURN count(n)` | > 1% of total nodes |
| Disconnected components | Periodic connected-components analysis | > 5 components |
| Data freshness | Newest `ORDERED` edge timestamp | > 2 h old during business hours |

---

## Chatbot Monitoring

### Conversation Quality

| Metric | Description | Target |
|---|---|---|
| `chat_completion_rate` | % of conversations with ≥ 1 recommendation returned | > 90% |
| `chat_satisfaction_positive_rate` | % of sessions with thumbs-up | > 70% |
| `chat_avg_turns_per_session` | Average messages per session | 2–5 (healthy engagement) |
| `chat_sessions_per_day` | Total chatbot sessions | Monitored for growth |
| `chat_fallback_rate` | % of sessions using static template fallback | < 5% |

### Hallucination Detection

Automatic sampling pipeline (1% of responses):

```
Chat Response (1% sample)
        │
        ▼
  Extract recipe_ids from JSON response
        │
        ▼
  Cross-check against retrieved_recipe_ids stored with session
        │
        ├── Match  → OK
        └── Mismatch → hallucination_detected = True → log + alert
```

| Metric | Alert Threshold |
|---|---|
| `chat_hallucination_rate` | > 0.5% of sampled responses |

### Intent Classification

| Metric | Description | Alert |
|---|---|---|
| `intent_classification_accuracy` | Accuracy on labelled test set (weekly eval) | < 85% |
| `intent_unknown_rate` | % of queries with no intent matched | > 10% |

---

## Logging & Alerting

### Structured Log Format (JSON)

All services emit JSON-structured logs:

```json
{
  "timestamp": "2024-09-15T10:30:00.123Z",
  "level": "INFO",
  "service": "ai-agent-service",
  "trace_id": "abc-123-def",
  "user_id": "u123",
  "session_id": "s456",
  "event": "graph_rag_retrieval_complete",
  "latency_ms": 42,
  "intent": "health_query",
  "candidate_count": 10,
  "subgraph_nodes": 87
}
```

Log levels:
- `INFO` — normal operational events.
- `WARN` — degraded state, retry in progress.
- `ERROR` — failed operation, sent to dead-letter queue.
- `CRITICAL` — system down; PagerDuty alert triggered.

### Alert Rules (Prometheus)

```yaml
groups:
  - name: restaurant-recommendation-alerts
    rules:

      - alert: FalkorDBHighMemory
        expr: falkordb_memory_bytes / falkordb_memory_limit_bytes > 0.8
        for: 5m
        labels:
          severity: warning
        annotations:
          summary: "FalkorDB memory usage above 80%"

      - alert: APIHighLatency
        expr: histogram_quantile(0.99, api_request_latency_ms) > 2500
        for: 2m
        labels:
          severity: warning
        annotations:
          summary: "API p99 latency exceeds 2.5s"

      - alert: PipelineSyncLag
        expr: pipeline_sync_lag_seconds > 300
        for: 5m
        labels:
          severity: critical
        annotations:
          summary: "CocoIndex pipeline sync lag > 5 minutes"

      - alert: GNNMetricDrop
        expr: gnn_ndcg_at_10 < (gnn_ndcg_at_10 offset 1d) * 0.95
        for: 0m
        labels:
          severity: warning
        annotations:
          summary: "GNN NDCG@10 dropped more than 5% from yesterday"

      - alert: HallucinationRateHigh
        expr: chat_hallucination_rate > 0.005
        for: 10m
        labels:
          severity: critical
        annotations:
          summary: "Chatbot hallucination rate exceeds 0.5%"

      - alert: OpenAICostSpike
        expr: openai_cost_usd_daily > 5
        for: 0m
        labels:
          severity: warning
        annotations:
          summary: "OpenAI daily cost exceeds $5"
```

### Tooling Stack

| Tool | Purpose |
|---|---|
| **Prometheus** | Metrics collection and alerting |
| **Grafana** | Dashboards and visualisation |
| **ELK Stack** | Structured log aggregation, search, and analysis |
| **PagerDuty** | On-call alerts for critical incidents |
| **Sentry** | Application error tracking and stack traces |

---

## Dashboard Overview

### Recommended Grafana Dashboards

1. **System Health** — FalkorDB memory, API latency (p50/p95/p99), error rate, RPS.
2. **Pipeline Health** — CDC lag, indexing throughput, DLQ depth, LLM extraction latency.
3. **GNN Training** — Training loss curve, NDCG@10 trend, embedding drift, run duration.
4. **Chatbot Quality** — Completion rate, satisfaction score, hallucination rate, intent distribution.
5. **Cost Tracking** — OpenAI token usage, daily cost, projection.
