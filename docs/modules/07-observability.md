# Module 07 — Observability

## Table of Contents

- [Overview](#overview)
- [System Monitoring](#system-monitoring)
- [ML Monitoring](#ml-monitoring)
- [Business Monitoring](#business-monitoring)
- [Logging](#logging)
- [Alerting Rules](#alerting-rules)
- [Dashboards](#dashboards)

---

## Overview

Observability covers three pillars: **metrics**, **logs**, and **traces**. The system is monitored at three layers:

1. **System Monitoring** — infrastructure and service-level health (Prometheus + Grafana)
2. **ML Monitoring** — model quality, feature drift, and prediction distribution (Evidently AI)
3. **Business Monitoring** — revenue attribution, CTR, user satisfaction (Metabase)

```mermaid
graph TB
    subgraph Services["Services & Infrastructure"]
        RecSvc["Recommendation Service"]
        FeatureStore["Feature Store"]
        ModelServing["Model Serving (Triton)"]
        Kafka["Kafka / Flink"]
        Redis["Redis"]
        PG["PostgreSQL"]
    end

    subgraph Collection["Collection Layer"]
        PrometheusExp["Prometheus Exporters\n(/metrics endpoints)"]
        OpenTelemetry["OpenTelemetry SDK\n(traces + logs)"]
        EventSink["Event Sink\n(BigQuery / S3)"]
    end

    subgraph Backends["Observability Backends"]
        Prometheus["Prometheus\n(metrics storage)"]
        Loki["Grafana Loki\n(log storage)"]
        Jaeger["Jaeger\n(trace storage)"]
        BigQuery["BigQuery\n(analytics)"]
        Evidently["Evidently AI\n(ML drift)"]
    end

    subgraph Visualization["Visualization & Alerting"]
        Grafana["Grafana\n(dashboards + alerts)"]
        Metabase["Metabase\n(business BI)"]
        PagerDuty["PagerDuty\n(on-call alerting)"]
    end

    Services --> Collection
    Collection --> Backends
    Backends --> Visualization
    Grafana --> PagerDuty
```

---

## System Monitoring

### Key Metrics

#### API / Serving Layer

| Metric | PromQL Key | Description | Alert Threshold |
|--------|-----------|-------------|----------------|
| Request rate | `rate(http_requests_total[5m])` | Requests per second by endpoint | — (informational) |
| Latency p50 | `histogram_quantile(0.50, http_duration_seconds)` | Median response time | >60ms |
| Latency p99 | `histogram_quantile(0.99, http_duration_seconds)` | 99th percentile response time | >200ms |
| Error rate | `rate(http_requests_total{status=~"5.."}[5m]) / rate(http_requests_total[5m])` | 5xx error rate | >1% |
| Cache hit ratio | `rate(cache_hits_total[5m]) / rate(cache_requests_total[5m])` | Redis cache hit rate | <70% |

#### ML Inference

| Metric | Description | Alert Threshold |
|--------|-------------|----------------|
| Model inference latency p99 | Triton inference time | >50ms |
| Model throughput (requests/s) | Triton requests per second | — |
| GPU utilization | Per GPU node utilization | >90% sustained |
| Inference error rate | Failed inference requests | >0.5% |
| Queue depth | Pending inference requests in Triton queue | >100 |

#### Feature Store

| Metric | Description | Alert Threshold |
|--------|-------------|----------------|
| Feature fetch latency p99 | Redis GET latency | >10ms |
| Feature cache miss rate | Redis keyspace misses / total | >20% |
| Redis memory utilization | Used memory / max memory | >85% |
| Feature staleness | Age of oldest feature in online store | >8h |

#### Kafka / Flink

| Metric | Description | Alert Threshold |
|--------|-------------|----------------|
| Consumer lag | Records behind latest offset | >10,000 events |
| Processing throughput | Events processed per second | — |
| Checkpoint duration | Flink checkpoint completion time | >30s |
| Kafka broker disk usage | Disk used per broker | >80% |

---

## ML Monitoring

Managed via **Evidently AI** with reports generated hourly and stored in S3.

### Prediction Distribution Monitoring

| Check | Metric | Alert Condition |
|-------|--------|----------------|
| Score distribution shift | Kullback-Leibler divergence | KL > 0.1 |
| Mean score drift | Moving average of recommendation scores | >5% change in 24h window |
| Rank position distribution | Distribution of top-1 restaurant positions | Significant shift |
| Score range | Min/max recommendation score | Outside [0.05, 0.99] |

### Feature Drift Detection (PSI)

Population Stability Index (PSI) is computed for all features daily:

```
PSI = Σ (actual_pct - expected_pct) × ln(actual_pct / expected_pct)
```

| PSI Range | Interpretation | Action |
|-----------|---------------|--------|
| PSI < 0.1 | No significant change | No action |
| 0.1 ≤ PSI < 0.2 | Minor change | Monitor closely |
| PSI ≥ 0.2 | Significant drift | Alert + investigate retraining |

### Online ML Metrics (Proxy)

| Metric | Description | Computation | Target |
|--------|-------------|-------------|--------|
| **NDCG@10 (proxy)** | NDCG estimated from click positions | Daily batch compute | ≥0.43 |
| **Coverage** | % of catalog appearing in top-10 recommendations | Daily batch | ≥28% |
| **Popularity bias** | Ratio of recommendations for top-10% restaurants | Daily | <60% |
| **Novelty score** | % recommendations user has never seen before | Daily | ≥40% |

### Drift Dashboard (Grafana)

The ML drift Grafana dashboard shows:
- PSI heatmap per feature (feature × time)
- Prediction score distribution over rolling 7 days
- Online NDCG proxy trend
- Feature importance change vs. previous week (SHAP values)

---

## Business Monitoring

Managed via **Metabase** with dashboards refreshed every 4 hours from BigQuery.

### Business Metrics

| Metric | Definition | Refresh |
|--------|-----------|---------|
| **CTR by placement** | Clicks / Impressions by page section (homepage, nearby, similar) | 4h |
| **Recommendation revenue attribution** | Orders originating from recommendation clicks | Daily |
| **Influenced conversion rate** | Orders / Users exposed to recommendations | Daily |
| **Avg session satisfaction score** | Avg post-session rating (voluntary feedback) | Daily |
| **Discovery rate** | % of orders at restaurants user never previously ordered from | Daily |
| **Repeat restaurant rate** | % of orders at previously visited restaurants | Daily |

### Business Alerts

| Alert | Threshold | Notification |
|-------|-----------|-------------|
| CTR drops >20% from 7d average | Daily check | Slack #product-alerts |
| Conversion rate drops >10% | Hourly check | Slack + PagerDuty (severity 2) |
| Revenue attribution anomaly | Statistical outlier detection | Slack #business-alerts |

---

## Logging

### Structured Log Format

Every recommendation API request produces a structured log entry:

```json
{
  "timestamp": "2024-03-15T14:32:07.456Z",
  "level": "INFO",
  "service": "recommendation-service",
  "version": "2.4.1",
  "request_id": "req_01HXZ789ABC",
  "user_id": "usr_9f3a8b2c1d4e5f6a",
  "session_id": "sess_7e2f1a3b4c5d6e7f",
  "endpoint": "/api/v1/recommendations/homepage",
  "http_status": 200,
  "model_version": "ranking_v2.4.1",
  "experiment_variants": {
    "ranking_model": "treatment_a",
    "diversity_weight": "control"
  },
  "pipeline": {
    "candidates_generated": 847,
    "candidates_after_geo_filter": 312,
    "candidates_ranked": 312,
    "final_results": 20
  },
  "latency_breakdown_ms": {
    "feature_fetch": 3,
    "candidate_generation": 11,
    "restaurant_feature_fetch": 4,
    "scoring": 14,
    "reranking": 4,
    "serialization": 2,
    "total": 38
  },
  "cache": {
    "l1_cdn_hit": false,
    "l2_redis_hit": false,
    "fallback_used": false
  }
}
```

### Log Retention Policy

| Tier | Storage | Retention | Access |
|------|---------|-----------|--------|
| **Hot** | Elasticsearch / Loki | 90 days | Real-time query via Kibana/Grafana |
| **Warm** | S3 (Parquet, compressed) | 12 months | Query via Athena / BigQuery |
| **Cold** | S3 Glacier | 3 years | Restore on demand (regulatory) |

### Log Levels

| Level | Condition | Includes |
|-------|-----------|---------|
| `ERROR` | 5xx response, fallback used, feature store unavailable | Full request context, stack trace |
| `WARN` | Latency SLA miss, cache miss rate spike, partial feature fetch | Request context, metric values |
| `INFO` | Every successful recommendation request | Full structured log (see above) |
| `DEBUG` | Detailed candidate scoring (disabled in production) | Per-candidate scores, feature values |

---

## Alerting Rules

### Severity Levels

| Level | Response Time | Channels |
|-------|--------------|----------|
| **P1 (Critical)** | Immediate (24/7) | PagerDuty + Slack + SMS |
| **P2 (High)** | 15 min (business hours), 30 min (off-hours) | PagerDuty + Slack |
| **P3 (Medium)** | Next business day | Slack #alerts |
| **P4 (Low)** | Weekly review | Slack #metrics-review |

### Alert Rules

| Alert | Condition | Severity | Runbook |
|-------|-----------|----------|---------|
| High API error rate | error_rate > 1% for 5min | P1 | runbook/api-errors |
| API latency SLA breach | p99 > 300ms for 5min | P1 | runbook/latency |
| Model serving down | inference_error_rate = 100% | P1 | runbook/model-serving |
| Redis memory critical | memory_utilization > 90% | P1 | runbook/redis |
| Kafka consumer lag | consumer_lag > 50,000 for 10min | P2 | runbook/kafka-lag |
| Feature staleness | feature_age_hours > 8 | P2 | runbook/feature-store |
| ML drift detected | PSI > 0.2 on any key feature | P2 | runbook/ml-drift |
| Low cache hit rate | cache_hit_ratio < 60% for 1h | P3 | runbook/caching |
| NDCG proxy decline | ndcg_proxy < 0.40 for 24h | P3 | runbook/model-quality |
| Airflow DAG failure | DAG past SLA deadline | P2 | runbook/airflow |

---

## Dashboards

### Grafana Dashboard Suite

| Dashboard | Audience | Key Panels |
|-----------|---------|-----------|
| **Recommendation Service Overview** | Engineering | RPS, latency p50/p99/p999, error rate, cache hit rate |
| **ML Inference Performance** | ML Team | Triton throughput, GPU utilization, inference latency, queue depth |
| **Feature Store Health** | ML Team | Redis memory, fetch latency, staleness per feature group |
| **Kafka / Flink Pipeline** | Data Engineering | Consumer lag, throughput, checkpoint success rate |
| **ML Drift Monitor** | ML Team | PSI heatmap, prediction distribution, NDCG proxy trend |
| **Infrastructure Overview** | SRE | Pod CPU/memory, node health, disk usage, network I/O |

### Metabase Business Dashboards

| Dashboard | Audience | Refresh |
|-----------|---------|---------|
| **Recommendation Performance** | Product / Business | 4h |
| **A/B Experiment Results** | Product / ML | 4h |
| **User Engagement Funnel** | Product | Daily |
| **Revenue Attribution** | Business / Finance | Daily |
