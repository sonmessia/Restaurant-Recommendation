# Module 08 — Data Pipeline

## Table of Contents

- [Overview](#overview)
- [Daily Batch Pipelines](#daily-batch-pipelines)
- [Real-time Streaming Pipelines](#real-time-streaming-pipelines)
- [Pipeline DAGs](#pipeline-dags)
- [SLAs and Monitoring](#slas-and-monitoring)
- [Failure Handling & Retry Strategy](#failure-handling--retry-strategy)

---

## Overview

The Data Pipeline module orchestrates all data movement and transformation workflows across the system. It consists of two types of pipelines:

1. **Batch Pipelines** — scheduled daily/weekly jobs orchestrated by Apache Airflow
2. **Real-time Streaming Pipelines** — continuously running jobs using Apache Kafka + Apache Flink

```mermaid
graph TB
    subgraph BatchLayer["Batch Layer (Apache Airflow)"]
        UserRebuild["user_profile_rebuild\nDaily 2:00 AM"]
        CatalogRefresh["restaurant_catalog_refresh\nDaily 1:00 AM"]
        FeatureEng["feature_engineering\nDaily 3:00 AM"]
        OnlineWarmup["online_store_warmup\nDaily 6:30 AM"]
        ModelRetrain["model_retraining\nWeekly Sunday 3:00 AM"]
        EmbeddingRebuild["embedding_index_rebuild\nWeekly Sunday 6:00 AM"]
    end

    subgraph StreamingLayer["Streaming Layer (Kafka + Flink)"]
        EventIngest["Event Ingestion\n(always-on)"]
        SessionAgg["Session Aggregation\n(always-on)"]
        FeatureUpdate["Real-time Feature Update\n(always-on)"]
        RecTrigger["Recommendation Trigger\n(event-driven)"]
    end

    subgraph Storage["Storage"]
        S3["S3 / GCS\n(offline store)"]
        BQ["BigQuery\n(analytics)"]
        Redis["Redis\n(online store)"]
        Milvus["Milvus\n(vector index)"]
    end

    BatchLayer --> Storage
    StreamingLayer --> Redis
    Storage --> ModelRetrain
    Storage --> EmbeddingRebuild
```

---

## Daily Batch Pipelines

### Pipeline Schedule Summary

| Pipeline | Schedule (UTC) | SLA Deadline | Owner | Dependencies |
|----------|---------------|-------------|-------|-------------|
| `restaurant_catalog_refresh` | Daily 1:00 AM | 4:00 AM | Catalog Team | External APIs, PostgreSQL |
| `user_profile_rebuild` | Daily 2:00 AM | 5:00 AM | ML Platform | Event log (S3), Orders (PG) |
| `feature_engineering` | Daily 3:00 AM | 6:00 AM | ML Platform | user_profile_rebuild |
| `online_store_warmup` | Daily 6:30 AM | 7:30 AM | Platform Team | feature_engineering |
| `model_retraining` | Weekly Sunday 3:00 AM | 8:00 AM | ML Platform | feature_engineering (latest) |
| `embedding_index_rebuild` | Weekly Sunday 6:00 AM | 10:00 AM | ML Platform | model_retraining |
| `analytics_export` | Daily 7:00 AM | 9:00 AM | Data Engineering | feature_engineering |

---

## Pipeline DAGs

### `user_profile_rebuild` DAG

**Schedule**: Daily 2:00 AM UTC  
**SLA**: 5:00 AM UTC  
**Duration**: ~2.5h

```mermaid
flowchart LR
    A["extract_raw_events\n(S3 Parquet read)"] --> B["validate_event_schema\n(Great Expectations)"]
    A2["extract_orders\n(PostgreSQL)"] --> C["compute_interaction_features\n(Spark)"]
    B --> C
    A3["extract_user_registrations\n(PostgreSQL)"] --> D["compute_demographic_features\n(Spark)"]
    C --> E["compute_cuisine_affinities\n(Spark)\nTop-5 cuisines with affinity score"]
    C --> F["compute_rfm_features\n(Spark)\nRecency, Frequency, Monetary"]
    D & E & F --> G["join_user_features\n(Spark)"]
    G --> H["write_offline_store\n(S3 Parquet + BigQuery)"]
    H --> I["validate_output\n(Row count, null rate checks)"]
    I --> J["notify_downstream\n(Airflow sensor trigger)"]
```

**Key Tasks**:
- `extract_raw_events`: Reads last 90 days of events from S3, partitioned by `dt`
- `compute_interaction_features`: Aggregates view/click/order counts, weighted interaction score per restaurant-user pair
- `compute_cuisine_affinities`: Top-5 cuisines from interactions (weighted: order×1.0, click×0.6, view×0.3)
- `compute_rfm_features`: Recency (days since last order), Frequency (orders/month), Monetary (avg spend)
- `validate_output`: Checks null rates <2%, row counts within ±5% of previous day

---

### `restaurant_catalog_refresh` DAG

**Schedule**: Daily 1:00 AM UTC  
**SLA**: 4:00 AM UTC  
**Duration**: ~2h

```mermaid
flowchart LR
    A["pull_partner_updates\n(REST API / webhooks)"] --> D["merge_catalog_changes\n(PostgreSQL UPSERT)"]
    B["pull_google_places\n(Google Places API)"] --> C["normalize_external_data\n(Spark)"]
    C --> D
    D --> E["enrich_nlp_tags\n(BERT NLP service)"]
    D --> F["compute_text_embeddings\n(Sentence-BERT)"]
    D --> G["compute_image_embeddings\n(ResNet-50)"]
    E & F & G --> H["update_restaurant_features\n(S3 Parquet)"]
    H --> I["update_sentiment_scores\n(DistilBERT reviews)"]
    I --> J["write_catalog_snapshot\n(PostgreSQL + S3)"]
    J --> K["validate_catalog\n(count, schema, geo checks)"]
```

---

### `feature_engineering` DAG

**Schedule**: Daily 3:00 AM UTC (after `user_profile_rebuild`)  
**SLA**: 6:00 AM UTC  
**Duration**: ~2.5h

```mermaid
flowchart LR
    A["wait_user_profile_rebuild\n(Airflow ExternalTaskSensor)"] --> C
    B["wait_catalog_refresh\n(Airflow ExternalTaskSensor)"] --> C
    C["compute_cross_features\n(Spark)\n· user×cuisine affinity\n· user×price match\n· geo distance features"] --> D["compute_context_features\n(Spark)\n· time-of-day features\n· day-of-week features"]
    D --> E["compute_restaurant_dynamic\n(Spark)\n· review_recency_score\n· popularity decay\n· trend score"]
    C & D & E --> F["join_training_features\n(Spark)"]
    F --> G["write_feature_store\n(S3 Parquet + BigQuery)"]
    G --> H["validate_features\n(PSI vs previous day, null rates)"]
```

---

### `online_store_warmup` DAG

**Schedule**: Daily 6:30 AM UTC (after `feature_engineering`)  
**SLA**: 7:30 AM UTC  
**Duration**: ~45min

```mermaid
flowchart LR
    A["wait_feature_engineering\n(ExternalTaskSensor)"] --> B["export_user_features\n(Spark → Redis pipeline)"]
    A --> C["export_restaurant_features\n(Spark → Redis pipeline)"]
    A --> D["export_popularity_scores\n(→ Redis Sorted Sets)"]
    B & C & D --> E["validate_online_store\n(sample spot-check latency)"]
    E --> F["notify_serving_team\n(Slack notification)"]
```

---

### `model_retraining` DAG (Weekly)

**Schedule**: Weekly, Sunday 3:00 AM UTC  
**SLA**: Sunday 8:00 AM UTC  
**Duration**: ~4.5h

```mermaid
flowchart LR
    A["extract_training_data\n(last 28d, S3 + BigQuery)"] --> B["construct_training_samples\n(Spark)\n+/- sampling, label assignment, IPS weights"]
    B --> C["train_two_tower_cf\n(PyTorch, 8× GPU)\n~3h"]
    B --> D["train_lightgbm_ranker\n(CPU cluster)\n~1h"]
    B --> E["train_deepfm_ranker\n(TF, 4× GPU)\n~2h"]
    C & D & E --> F["evaluate_all_models\n(Holdout set)\nAUC-ROC, NDCG@10, MAP@10"]
    F --> G{All metrics\npass thresholds?}
    G -- Yes --> H["register_to_mlflow\n(version, artifacts, metrics)"]
    G -- No --> I["alert_ml_team\n(PagerDuty P2)"]
    H --> J["create_canary_deployment\n(5% traffic, 2h)"]
```

---

## Real-time Streaming Pipelines

### Event Ingestion Pipeline

**Technology**: Kafka (producer) + Flink (consumer)  
**Throughput**: ~10,000 events/second (peak)  
**Latency SLA**: End-to-end <5s from event to Redis update

```mermaid
flowchart LR
    SDK["Mobile/Web SDK\n(batch flush 500ms)"] --> KafkaRaw["Kafka:\nuser-events-raw"]
    KafkaRaw --> FlinkValidate["Flink:\nEvent Validation\n· Schema check\n· Dedup by event_id\n· Late event handling (5min)"]
    FlinkValidate --> FlinkEnrich["Flink:\nEvent Enrichment\n· Resolve restaurant metadata\n· Add geohash context\n· Lookup user segment"]
    FlinkEnrich --> KafkaEnriched["Kafka:\nuser-events-enriched"]
    KafkaEnriched --> AnalyticsSink["BigQuery\n(analytics, ~5min lag)"]
    KafkaEnriched --> SessionFlink["Flink:\nSession Aggregation"]
```

### Session Aggregation Pipeline

```mermaid
flowchart LR
    KafkaEnriched["Kafka:\nuser-events-enriched"] --> SessionWindow["Flink Session Window\n(30min idle gap)"]
    SessionWindow --> UpdateSession["Update Session State\n(Flink keyed state by user_id)"]
    UpdateSession --> WriteRedis["Write to Redis\n(HSET sess:{session_id})\n<5s from event"]
    UpdateSession --> CheckTrigger{"Trigger\ncondition?"}
    CheckTrigger -- "ORDER_PLACED\nor FAVORITE_ADDED" --> UpdateProfile["Update User Prefs\n(Redis HSET)"]
    CheckTrigger -- "N=5 clicks" --> InvalidateCache["Invalidate Rec Cache\n(Redis DEL rec:{user_id}:*)"]
    CheckTrigger -- "Session end\n(idle 30min)" --> WriteSessionLog["Write Session Summary\n(S3 → BigQuery)"]
```

---

## SLAs and Monitoring

### Batch Pipeline SLA Dashboard

| Pipeline | Scheduled | SLA | P50 Duration | P99 Duration | SLA Miss Alert |
|----------|-----------|-----|-------------|-------------|----------------|
| restaurant_catalog_refresh | 01:00 | 04:00 | 1h 45m | 2h 30m | PagerDuty P2 |
| user_profile_rebuild | 02:00 | 05:00 | 2h 20m | 2h 50m | PagerDuty P2 |
| feature_engineering | 03:00 | 06:00 | 2h 10m | 2h 45m | PagerDuty P2 |
| online_store_warmup | 06:30 | 07:30 | 40m | 55m | PagerDuty P2 |
| model_retraining (weekly) | 03:00 | 08:00 | 4h 20m | 5h 15m | PagerDuty P2 |

### Streaming Pipeline SLAs

| Pipeline | Latency SLA | Throughput SLA | Consumer Lag Alert |
|----------|-------------|---------------|-------------------|
| Event ingestion | <5s end-to-end | >8,000 ev/s | >10,000 records |
| Session aggregation | <3s to Redis update | >8,000 ev/s | >10,000 records |
| Analytics sink | <5min to BigQuery | — | >100,000 records |

---

## Failure Handling & Retry Strategy

### Batch Pipeline Retry Policy

| Scenario | Retry Behavior | Escalation |
|----------|---------------|-----------|
| Task failure (transient) | Retry 3× with exponential backoff (5min, 15min, 45min) | Alert after 2nd retry |
| External API unavailable (catalog) | Retry 5× with 10min intervals; use cached data if all retries fail | PagerDuty P2 |
| SLA miss | Alert sent; pipeline continues (no auto-retry of full DAG) | PagerDuty P2 |
| Upstream DAG late | Downstream waits up to 30min past SLA before alerting | Slack notification |
| Data quality check failure | Pipeline halts; does not update downstream stores | PagerDuty P1 |

### Streaming Pipeline Failure Handling

| Failure Type | Behavior | Recovery |
|-------------|----------|---------|
| Flink job crash | Restart from last successful checkpoint (checkpoint interval: 30s) | Auto-restart by Kubernetes |
| Kafka broker unavailable | Consumer pauses; resumes when broker recovers; processes backlog | Auto-recovery |
| Redis write failure | Retry 3×; log failure if all retries fail; feature staleness alert | Manual intervention |
| Late events (>5min) | Route to `user-events-late` topic; processed in hourly correction job | Automated correction job |
| Duplicate events | Deduplicated within 60s window using `event_id`; late deduplication in correction job | Automated |

### Airflow DAG Configuration

```python
default_args = {
    "owner": "ml-platform-team",
    "retries": 3,
    "retry_delay": timedelta(minutes=5),
    "retry_exponential_backoff": True,
    "max_retry_delay": timedelta(minutes=60),
    "email_on_failure": True,
    "email_on_retry": False,
    "sla": timedelta(hours=3),
    "on_failure_callback": pagerduty_alert,
    "on_sla_miss_callback": pagerduty_sla_alert,
}
```
