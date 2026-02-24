# Module 04 — Feature Store

## Table of Contents

- [Overview](#overview)
- [Offline Store](#offline-store)
- [Online Store](#online-store)
- [Feature Registry](#feature-registry)
- [Restaurant-Specific Features](#restaurant-specific-features)
- [Feature Pipelines](#feature-pipelines)

---

## Overview

The Feature Store provides a unified layer for storing, serving, and managing ML features with consistency guarantees between offline training and online serving.

```mermaid
graph TB
    subgraph Sources["Data Sources"]
        EventLog["Event Log (S3)"]
        PG["PostgreSQL"]
        Kafka["Kafka Streams"]
        ExternalAPIs["External APIs"]
    end

    subgraph OfflineStore["Offline Store"]
        S3Parquet["S3 / GCS\n(Parquet files)\nDaily snapshots"]
        BigQuery["BigQuery\n(Analytics queries\nTraining data joins)"]
    end

    subgraph OnlineStore["Online Store"]
        RedisCluster["Redis Cluster\n(<5ms latency SLA)\n(Hash, Sorted Set, String)"]
    end

    subgraph Registry["Feature Registry"]
        FeatureReg["Feature Registry\n(metadata, lineage, SLAs)"]
    end

    subgraph Consumers["Consumers"]
        Training["ML Training\n(Spark jobs)"]
        Serving["Online Serving\n(Recommendation Service)"]
        Analytics["Analytics\n(Metabase / BI)"]
    end

    Sources --> OfflineStore
    Kafka --> OnlineStore
    OfflineStore --> OnlineStore
    OfflineStore --> Training
    OnlineStore --> Serving
    OfflineStore --> Analytics
    FeatureReg --> Training
    FeatureReg --> Serving
```

---

## Offline Store

### Storage Architecture

| Component | Technology | Purpose |
|-----------|-----------|---------|
| **Primary Storage** | S3 / GCS (Parquet) | Partitioned columnar storage for large-scale feature data |
| **Analytics Layer** | BigQuery | Serverless SQL analytics, training data joins |
| **Partitioning** | `dt=YYYY-MM-DD / entity_type=user|restaurant` | Time-partitioned for efficient range scans |
| **Format** | Apache Parquet | Columnar compression, Spark-compatible, schema evolution support |

### Partition Strategy

```
s3://rr-feature-store/
├── features/
│   ├── user_features/
│   │   └── dt=2024-03-15/
│   │       └── part-00000.parquet
│   ├── restaurant_features/
│   │   └── dt=2024-03-15/
│   │       └── part-00000.parquet
│   └── interaction_features/
│       └── dt=2024-03-15/
│           └── part-00000.parquet
├── training_datasets/
│   └── ranking_model_v2/
│       └── dt=2024-03-15/
└── embeddings/
    ├── user_embeddings/
    │   └── dt=2024-03-15/
    └── restaurant_embeddings/
        └── dt=2024-03-15/
```

### Offline Feature Retention

| Feature Group | Retention Period | Notes |
|--------------|-----------------|-------|
| User behavior features | 24 months | Rolling window for seasonal pattern detection |
| Restaurant features | Indefinite | Full history; partitioned by date |
| Interaction features | 12 months | Training data construction |
| Embeddings | 6 months (last 3 versions) | Previous versions retained for model comparison |

---

## Online Store

### Architecture

- **Technology**: Redis Cluster (6 shards, 3 replicas each)
- **Latency SLA**: <5ms p99 for feature fetch
- **Capacity**: ~200GB for user features + ~50GB for restaurant features
- **Persistence**: AOF (append-only file) enabled; RDB snapshots every 6h
- **Eviction Policy**: `allkeys-lru` (LRU eviction when memory pressure)

### Data Structures

| Entity | Redis Key Pattern | Data Structure | Example Value |
|--------|------------------|----------------|--------------|
| User embedding | `feat:user:{user_id}:embedding` | Redis String (binary) | 128d float32 vector |
| User preferences | `feat:user:{user_id}:prefs` | Redis Hash | `cuisine_pref_1=japanese score=0.87` |
| User segment | `feat:user:{user_id}:segment` | Redis String | `active` |
| Restaurant features | `feat:rst:{restaurant_id}` | Redis Hash | `avg_rating=4.3 price_tier=2 ...` |
| Restaurant embedding | `feat:rst:{restaurant_id}:embedding` | Redis String (binary) | 128d float32 vector |
| Popularity sorted set | `pop:geo:{geohash_prefix6}` | Redis Sorted Set | `rst_abc123 = 0.87` |
| Session features | `sess:{session_id}` | Redis Hash | `click_count=5 viewed_cuisines=japanese,vietnamese` |

### Feature Freshness

| Feature Group | TTL in Redis | Refresh Mechanism |
|--------------|-------------|-------------------|
| User preferences | 6h | Daily batch + event-driven on significant action |
| User embedding | 12h | Weekly model retrain output |
| User segment | 6h | Daily batch |
| Restaurant features | 6h | Daily catalog refresh |
| Restaurant embedding | 24h | Weekly embedding rebuild |
| Session features | 30min (idle TTL) | Real-time via Flink |
| Popularity scores | 2h | Hourly batch update |

---

## Feature Registry

The Feature Registry is the single source of truth for all feature metadata, lineage, and SLAs.

### Registry Schema

```yaml
feature_name: user_cuisine_affinity
version: "2.1"
description: "Top-3 cuisine preferences with affinity scores for a user, derived from interaction history."
entity_type: user
data_type: array[{cuisine: string, score: float}]
dimensionality: 3 items × 2 fields
source:
  pipeline: user_profile_rebuild
  tables:
    - events.restaurant_views
    - events.orders
    - users.profiles
computation_logic: |
  For each user, aggregate cuisine interactions (views × 0.3 + clicks × 0.6 + orders × 1.0)
  over last 90 days. Normalize by total interactions. Return top 3 cuisines.
owner: "ml-platform-team"
freshness_sla:
  offline: "daily (by 5:00 AM UTC)"
  online: "6h TTL in Redis, refreshed by 7:30 AM UTC"
monitoring:
  null_rate_threshold: 0.02
  drift_detection: PSI with α=0.2
tags: [user, preference, cuisine, behavioral]
created_at: "2023-04-01"
updated_at: "2024-01-15"
```

### Feature Groups

| Feature Group | Entity | Count | Owner | Freshness |
|--------------|--------|-------|-------|-----------|
| `user_behavioral` | user | 24 features | ML Platform | Daily |
| `user_preference` | user | 12 features | ML Platform | Daily + event-driven |
| `user_embedding` | user | 1 (128d vector) | Recommendation Team | Weekly |
| `restaurant_static` | restaurant | 18 features | Catalog Team | Daily |
| `restaurant_dynamic` | restaurant | 10 features | ML Platform | Hourly |
| `restaurant_embedding` | restaurant | 2 (text 768d + image 512d) | ML Platform | Weekly |
| `geo_features` | restaurant | 6 features | Platform Team | Daily |
| `context_features` | request | 8 features | Serving Team | Real-time (computed) |

---

## Restaurant-Specific Features

The restaurant domain requires specialized features beyond generic item features:

### Geo Features

| Feature | Type | Description | Update Frequency |
|---------|------|-------------|-----------------|
| `lat` | float | Latitude (-90 to 90) | On catalog update |
| `lng` | float | Longitude (-180 to 180) | On catalog update |
| `geohash_7` | string | Geohash precision 7 (~153m × 153m) | On catalog update |
| `geohash_6` | string | Geohash precision 6 (~1.2km × 0.6km) | On catalog update |
| `city_id` | string | Normalized city identifier | On catalog update |
| `district_id` | string | Normalized district identifier | On catalog update |

### Cuisine Embeddings

| Feature | Type | Description |
|---------|------|-------------|
| `cuisine_embedding_32d` | float[32] | Learned cuisine taxonomy embedding (captures cuisine similarity) |
| `primary_cuisine_id` | int | Mapped integer ID from taxonomy (120+ cuisines) |
| `cuisine_type_ids` | int[] | All cuisine type IDs (multi-label) |

### Time-Based Features

| Feature | Type | Description | Update |
|---------|------|-------------|--------|
| `is_open_now` | bool | Computed from operating_hours + current time (UTC) | Request-time |
| `meal_type_open` | string | breakfast/lunch/dinner/late based on current hour | Request-time |
| `is_peak_hour_now` | bool | Peak hours: Lunch 11-14, Dinner 18-21 | Request-time |
| `avg_wait_time_min` | float | Estimated wait time from booking data | Hourly |

### Sentiment & Quality Scores

| Feature | Type | Description | Update |
|---------|------|-------------|--------|
| `sentiment_score` | float[0,1] | Aggregate sentiment from all reviews (DistilBERT) | Daily |
| `food_sentiment` | float[0,1] | Aspect-level food sentiment | Daily |
| `service_sentiment` | float[0,1] | Aspect-level service sentiment | Daily |
| `photo_quality_score` | float[0,1] | CNN-based photo quality assessment | Weekly |
| `review_recency_score` | float[0,1] | Weighted avg rating (recency-weighted, 90d) | Daily |

---

## Feature Pipelines

### Daily Batch Pipeline (Airflow DAG)

```mermaid
flowchart LR
    ExtractEvents["Extract Events\n(S3 Parquet)"] --> ComputeUserFeatures["Compute User Features\n(Spark)"]
    ExtractCatalog["Extract Catalog\n(PostgreSQL)"] --> ComputeRestFeatures["Compute Restaurant Features\n(Spark)"]
    ComputeUserFeatures --> WriteOffline["Write Offline Store\n(S3 Parquet + BigQuery)"]
    ComputeRestFeatures --> WriteOffline
    WriteOffline --> WarmOnline["Warm Online Store\n(Redis bulk upload)"]
    WarmOnline --> ValidateFeatures["Validate Features\n(null rates, schema, drift)"]
    ValidateFeatures --> Done["✅ Pipeline Complete"]
```

### Real-time Feature Update (Flink)

```mermaid
flowchart LR
    Kafka["Kafka:\nuser-events-enriched"] --> SessionWindow["Flink Session Window\n(30min idle timeout)"]
    SessionWindow --> UpdateSession["Update Session Features\n(Redis HSET)"]
    SessionWindow --> CheckThreshold{"Significant\naction?"}
    CheckThreshold -- "ORDER_PLACED\nFAVORITE_ADDED" --> UpdateUserPrefs["Update User Prefs\n(Redis HSET)"]
    CheckThreshold -- "No" --> Skip["Skip user profile update"]
    UpdateSession & UpdateUserPrefs --> Done["Feature Update Complete\n(<5s from event)"]
```
