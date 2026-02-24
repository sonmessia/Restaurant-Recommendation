# Data Flow

## Table of Contents

- [Real-time Recommendation Flow](#real-time-recommendation-flow)
- [Batch Processing Flow](#batch-processing-flow)
- [Event Streaming Flow](#event-streaming-flow)

---

## Real-time Recommendation Flow

This flow describes how a user request is processed to produce personalized recommendations in real time (cache miss path).

```mermaid
flowchart TD
    A["👤 User Request\nGET /api/v1/recommendations/homepage"] --> B["API Gateway\n· Auth · Rate Limit"]
    B --> C{CDN/Redis\nCache Hit?}
    C -- HIT --> Z["✅ Return Cached Response\n~5ms"]
    C -- MISS --> D["Recommendation Service"]

    D --> E["Fetch User Features\nFeature Store (Redis)\n~3ms"]
    E --> F["Candidate Generation\n~10ms"]

    F --> F1["Collaborative Filtering\n(Two-Tower embedding ANN via Milvus)"]
    F --> F2["Content-Based Filtering\n(Item embedding ANN via Milvus)"]
    F --> F3["Geo / Location Filtering\n(Elasticsearch geo_distance)"]
    F --> F4["Popularity / Trending\n(Redis Sorted Set)"]
    F --> F5["Cuisine Matching\n(Postgres lookup)"]

    F1 & F2 & F3 & F4 & F5 --> G["Merge & Deduplicate\n500-2000 candidates"]

    G --> H["Batch Fetch Restaurant Features\nFeature Store (Redis)\n~5ms"]
    H --> I["Scoring & Ranking\nLightGBM / DeepFM inference\n~15ms"]

    I --> J["Re-ranking & Business Rules\n~5ms"]
    J --> J1["MMR Diversity Injection"]
    J --> J2["Operating Hours Filter"]
    J --> J3["Sponsored / Fairness Boost"]
    J --> J4["Cold Start Handling"]

    J1 & J2 & J3 & J4 --> K["Final Top 10-50 Results"]
    K --> L["Store in Redis Cache\nTTL: 30min"]
    L --> M["✅ Return Response\n~40-60ms total"]
```

### Flow Description

1. **Request arrives** at the API Gateway, which validates the JWT token and checks rate limits
2. **Cache check**: the system checks CDN edge cache (TTL 5–15 min) and Redis cache (TTL 30 min) before executing the full pipeline
3. **User features** are fetched from the online feature store (Redis) — includes user embedding (128d), segment, cuisine preferences, price preference, recency signals
4. **Candidate generation** runs multiple retrieval strategies in parallel:
   - *Collaborative filtering*: ANN search on Two-Tower user/item embeddings via Milvus
   - *Content-based*: ANN search on item text/image embeddings
   - *Geo filtering*: Elasticsearch geo_distance query within configurable radius (1–50km)
   - *Popularity*: Top-N restaurants from Redis time-decayed sorted set
   - *Cuisine matching*: Direct lookup of restaurants matching user's top cuisine preferences
5. **Candidates are merged** and deduplicated, yielding 500–2000 candidates
6. **Restaurant features** are batch-fetched from the online feature store
7. **Scoring and ranking** uses a pre-loaded LightGBM/DeepFM model to score each candidate with cross features (user × restaurant × context)
8. **Re-ranking** applies business rules, diversity constraints, and filters
9. **Result is cached** in Redis and returned to the client

---

## Batch Processing Flow

This flow describes the daily/weekly offline pipelines for model training, feature computation, and catalog enrichment.

```mermaid
flowchart LR
    subgraph Sources["Data Sources"]
        EventLog["Event Log\n(S3/GCS)"]
        PG["PostgreSQL\n(Catalog, Users, Orders)"]
        ReviewDB["Review DB\n(PostgreSQL)"]
    end

    subgraph Spark["Spark Batch Jobs (Airflow-orchestrated)"]
        FeatureEng["Feature Engineering\n· User behavior aggregates\n· Restaurant interaction stats\n· Temporal features"]
        EmbeddingJob["Embedding Generation\n· User collaborative embeddings\n· Restaurant text/image embeddings"]
        TrainingDataJob["Training Data Construction\n· Positive/negative sampling\n· Label assignment\n· Feature joining"]
    end

    subgraph Training["ML Training"]
        CFTrain["Collaborative Filtering Training\n(ALS / Two-Tower / Neural CF)"]
        RankTrain["Ranking Model Training\n(LightGBM / XGBoost / DeepFM)"]
        Evaluate["Model Evaluation\n· AUC-ROC · NDCG@K\n· MAP@K · Coverage · Diversity"]
    end

    subgraph Registry["Model Registry"]
        MLflowReg["MLflow Registry\n· Version tagging\n· Artifact storage\n· Lineage tracking"]
    end

    subgraph Deployment["Serving Update"]
        Canary["Canary Deploy\n5% traffic, 2h window"]
        Promote["Promote to 100%\n(if metrics pass)"]
        Rollback["Rollback\n(if guardrail breached)"]
    end

    subgraph OfflineStore["Offline Feature Store"]
        S3Parquet["S3/GCS Parquet\n(daily snapshots)"]
        BigQuery["BigQuery\n(analytics queries)"]
    end

    subgraph OnlineStore["Online Feature Store"]
        RedisCluster["Redis Cluster\n(warm-up from batch)"]
        MilvusIdx["Milvus Index\n(embedding rebuild)"]
    end

    Sources --> Spark
    Spark --> OfflineStore
    Spark --> Training
    OfflineStore --> Training
    Training --> Evaluate
    Evaluate --> MLflowReg
    MLflowReg --> Canary
    Canary --> Promote
    Canary --> Rollback
    OfflineStore --> OnlineStore
    EmbeddingJob --> MilvusIdx
```

### Batch Pipeline Schedule

| Pipeline | Schedule | SLA | Description |
|----------|----------|-----|-------------|
| `user_profile_rebuild` | Daily 2:00 AM | 5:00 AM | Rebuild user behavioral aggregates and preference vectors |
| `restaurant_catalog_refresh` | Daily 1:00 AM | 4:00 AM | Sync restaurant catalog, compute NLP tags and image embeddings |
| `feature_engineering` | Daily 3:00 AM | 6:00 AM | Compute all offline features, write to S3 Parquet + BigQuery |
| `online_store_warmup` | Daily 6:30 AM | 7:30 AM | Populate Redis from latest offline feature snapshot |
| `model_retraining` | Weekly, Sunday 3:00 AM | 8:00 AM | Full model retrain (CF + ranking) with last 30 days of data |
| `embedding_index_rebuild` | Weekly, Sunday 6:00 AM | 10:00 AM | Rebuild Milvus HNSW index with updated embeddings |

---

## Event Streaming Flow

This flow describes how real-time user behavior events are ingested, processed, and used to update session features and trigger near-real-time re-scoring.

```mermaid
flowchart TD
    subgraph Clients["Client Applications"]
        MobileSDK["📱 Mobile SDK"]
        WebSDK["🌐 Web SDK (JS)"]
        ServerEvents["Server-side Events\n(Order, Review)"]
    end

    subgraph Kafka["Apache Kafka Topics"]
        RawEvents["Topic: user-events-raw\n(partitioned by user_id)"]
        EnrichedEvents["Topic: user-events-enriched"]
        SessionUpdates["Topic: session-feature-updates"]
        RecTriggers["Topic: recs-refresh-triggers"]
    end

    subgraph Flink["Apache Flink Jobs"]
        Validate["Event Validation\n· Schema check\n· Dedup (event_id)\n· Late event handling"]
        Enrich["Event Enrichment\n· Resolve restaurant_id metadata\n· Add geo context\n· Lookup user segment"]
        SessionAgg["Session Aggregation\n· Real-time session features\n· Click sequences\n· Dwell time"]
        TriggerLogic["Trigger Logic\n· ORDER_PLACED → immediate refresh\n· N clicks → soft refresh\n· Idle >30min → session end"]
    end

    subgraph FeatureUpdates["Feature Updates"]
        RedisUpdate["Redis Cache Update\n(session features, <5s latency)"]
        CDNInvalidate["CDN Cache Invalidation\n(on significant behavior change)"]
    end

    subgraph Analytics["Analytics & Monitoring"]
        ClickstreamAnalytics["Clickstream Analytics\n(BigQuery / Elasticsearch)"]
        ABTracking["A/B Experiment Event Tracking"]
        AnomalyDetect["Anomaly Detection\n(unusual event patterns)"]
    end

    MobileSDK & WebSDK & ServerEvents --> RawEvents
    RawEvents --> Validate
    Validate --> Enrich
    Enrich --> EnrichedEvents
    EnrichedEvents --> SessionAgg
    SessionAgg --> SessionUpdates
    SessionUpdates --> RedisUpdate
    SessionAgg --> TriggerLogic
    TriggerLogic --> RecTriggers
    RecTriggers --> CDNInvalidate
    EnrichedEvents --> ClickstreamAnalytics
    EnrichedEvents --> ABTracking
    EnrichedEvents --> AnomalyDetect
```

### Event Processing SLAs

| Stage | Latency Target | Description |
|-------|---------------|-------------|
| SDK → Kafka | <500ms | Client SDK batches events and flushes every 500ms |
| Kafka → Flink (ingestion lag) | <1s | Flink consumer lag monitoring; alert if >5s |
| Flink validation + enrichment | <1s | Per-event processing |
| Session feature update (Redis) | <5s end-to-end | From user action to updated feature in Redis |
| Recommendation refresh trigger | <10s | After ORDER_PLACED event triggers fresh recommendations |
| Analytics sink (BigQuery) | <5min | Micro-batch write to BigQuery for analytics |

### Event Deduplication Strategy

Events are deduplicated using the `event_id` (UUID v4 generated by the client SDK) within a **60-second deduplication window** in Flink. Late-arriving events (up to 5 minutes) are handled via Flink's watermark mechanism and routed to a separate late-events correction topic to avoid corrupting real-time session state.
