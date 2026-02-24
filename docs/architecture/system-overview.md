# System Overview

## Table of Contents

- [System Architecture Diagram](#system-architecture-diagram)
- [Core Components](#core-components)
- [Request Lifecycle](#request-lifecycle)
- [Latency Budget](#latency-budget)
- [Deployment Topology](#deployment-topology)

---

## System Architecture Diagram

```mermaid
graph TB
    subgraph Clients["Client Layer"]
        Mobile["📱 Mobile App"]
        Web["🌐 Web App"]
        Partner["🔗 Partner API"]
    end

    subgraph Ingress["Ingress Layer"]
        CDN["CDN / Edge Cache\n(CloudFront)"]
        LB["Load Balancer\n(L7 — NGINX / ALB)"]
    end

    subgraph Gateway["API Gateway"]
        APIGW["API Gateway\n· JWT Auth\n· Rate Limiting\n· Request Routing\n· TLS Termination"]
    end

    subgraph ServingLayer["Serving Layer"]
        RecSvc["Recommendation Service\n(FastAPI)"]
        SearchSvc["Search Re-rank Service\n(FastAPI)"]
        CatalogSvc["Catalog Service\n(Go)"]
    end

    subgraph Engine["Recommendation Engine"]
        CandGen["Candidate Generation\n(500-2000 candidates)"]
        Ranker["Scoring & Ranking\n(top 50-200)"]
        ReRanker["Re-ranking & Business Rules\n(final top 10-50)"]
    end

    subgraph DataStores["Data Layer"]
        Redis[("Redis Cluster\n(Cache / Sessions)")]
        Postgres[("PostgreSQL\n(User / Restaurant data)")]
        ES[("Elasticsearch\n(Full-text / Geo search)")]
        Milvus[("Milvus\n(Vector / ANN search)")]
        S3[("S3 / GCS\n(Offline feature store)")]
    end

    subgraph ML["ML Platform"]
        FeatureStore["Feature Store\n(Online: Redis | Offline: BigQuery)"]
        ModelServing["Model Serving\n(TF Serving / Triton)"]
        MLflow["MLflow\n(Model Registry)"]
        Training["Training Pipeline\n(Spark + Airflow)"]
    end

    subgraph Streaming["Event Streaming"]
        Kafka["Apache Kafka"]
        Flink["Apache Flink"]
    end

    subgraph Observability["Observability Stack"]
        Prometheus["Prometheus"]
        Grafana["Grafana"]
        ELK["ELK / Loki"]
        Evidently["Evidently AI\n(ML Monitoring)"]
    end

    Clients --> CDN
    CDN --> LB
    LB --> APIGW
    APIGW --> ServingLayer
    RecSvc --> CandGen --> Ranker --> ReRanker
    ReRanker --> RecSvc
    CandGen --> Redis
    CandGen --> Milvus
    CandGen --> ES
    Ranker --> FeatureStore
    ModelServing --> Ranker
    MLflow --> ModelServing
    Training --> MLflow
    DataStores --> Training
    Kafka --> Flink --> FeatureStore
    ServingLayer --> Kafka
    ServingLayer --> Observability
    Engine --> Observability
```

---

## Core Components

### API Gateway
- **Role**: Single entry point for all client traffic
- **Responsibilities**: JWT authentication, rate limiting (100 req/min per user), request routing, TLS termination, request/response logging
- **Technology**: NGINX / AWS API Gateway

### Recommendation Service
- **Role**: Orchestrates the full recommendation pipeline
- **Responsibilities**: Calls candidate generation, ranking, and re-ranking; manages caching; returns final recommendations
- **Technology**: FastAPI (Python)

### Candidate Generation
- **Role**: Retrieves 500–2000 candidate restaurants from multiple retrieval sources
- **Sources**: Collaborative filtering, content-based (vector ANN), geo/location filtering, popularity/trending, cuisine matching, knowledge graph
- **Technology**: Milvus (HNSW), Elasticsearch, Redis

### Scoring & Ranking
- **Role**: Scores and ranks the candidate set down to top 50–200
- **Approach**: Multi-objective ranking model combining relevance, distance, price, and rating signals
- **Technology**: LightGBM, XGBoost, DeepFM / Wide&Deep

### Re-ranking & Business Logic
- **Role**: Applies diversity, freshness, and business rules to produce the final top 10–50
- **Key operations**: MMR diversity injection, operating hours filter, sponsored boost, fairness constraints

### Feature Store
- **Role**: Serves pre-computed user and restaurant features with low latency
- **Online store**: Redis Cluster (<5ms p99), **Offline store**: S3/GCS + BigQuery

### ML Platform
- **Role**: Manages the full model lifecycle — training, evaluation, registration, and serving
- **Technology**: Apache Spark (training), MLflow (registry), TF Serving / Triton (inference)

### Event Streaming
- **Role**: Processes real-time user behavior events to update session features and trigger near-real-time re-scoring
- **Technology**: Apache Kafka (transport), Apache Flink (stream processing)

---

## Request Lifecycle

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant CDN as CDN/Edge
    participant GW as API Gateway
    participant Svc as Rec Service
    participant Cache as Redis Cache
    participant CG as Candidate Gen
    participant FS as Feature Store
    participant Rank as Ranker
    participant RR as Re-ranker

    C->>CDN: GET /api/v1/recommendations/homepage
    alt Cache HIT (CDN)
        CDN-->>C: 200 OK (cached, <5ms)
    else Cache MISS
        CDN->>GW: Forward request
        GW->>GW: Auth + Rate limit check (~2ms)
        GW->>Svc: Route request

        Svc->>Cache: Lookup user recommendation cache
        alt Redis Cache HIT
            Cache-->>Svc: Cached recommendations (~2ms)
            Svc-->>GW: 200 OK
            GW-->>CDN: Response
            CDN-->>C: 200 OK
        else Cache MISS
            Svc->>FS: Fetch user features (~3ms)
            FS-->>Svc: user_embedding, segments, prefs

            Svc->>CG: Generate candidates (~10ms)
            CG-->>Svc: 500-2000 restaurant candidates

            Svc->>FS: Batch fetch restaurant features (~5ms)
            FS-->>Svc: restaurant features

            Svc->>Rank: Score & rank candidates (~15ms)
            Rank-->>Svc: top 50-200 ranked

            Svc->>RR: Apply business rules (~5ms)
            RR-->>Svc: final top 10-50

            Svc->>Cache: Store result (TTL 30min)
            Svc-->>GW: 200 OK
            GW-->>CDN: Response
            CDN-->>C: 200 OK
        end
    end
```

---

## Latency Budget

The system targets **p50 ≤ 60ms** and **p99 ≤ 150ms** for the homepage recommendation endpoint (cache miss path).

| Step | Component | p50 | p99 | Notes |
|------|-----------|-----|-----|-------|
| Network + TLS | Client → API Gateway | ~5ms | ~15ms | CDN proximity helps |
| Auth & Rate Limit | API Gateway | ~2ms | ~5ms | JWT verification |
| User Feature Fetch | Feature Store (Redis) | ~2ms | ~5ms | Single key lookup |
| Candidate Generation | Milvus ANN + ES Geo | ~10ms | ~25ms | Parallel retrieval |
| Restaurant Feature Fetch | Feature Store (Redis) | ~3ms | ~8ms | Batch pipeline key lookup |
| Scoring & Ranking | ML Inference (Triton) | ~12ms | ~35ms | Batched inference |
| Re-ranking | Rule engine | ~3ms | ~8ms | In-memory computation |
| Serialization + Response | Rec Service | ~2ms | ~5ms | JSON serialization |
| **Total (cache miss)** | **End-to-end** | **~39ms** | **~106ms** | Within budget |
| **Total (cache hit)** | **Redis cache** | **~5ms** | **~15ms** | Dominant path |

> **Cache hit rate target**: ≥80% for homepage endpoint (30min TTL in Redis).

---

## Deployment Topology

The system runs as containerized microservices on Kubernetes.

```mermaid
graph TB
    subgraph Zone_A["Availability Zone A"]
        APIPOD_A["API Pod (3 replicas)"]
        RecPOD_A["Rec Service Pod (3 replicas)"]
        FlinkPOD_A["Flink TaskManager"]
    end

    subgraph Zone_B["Availability Zone B"]
        APIPOD_B["API Pod (3 replicas)"]
        RecPOD_B["Rec Service Pod (3 replicas)"]
        FlinkPOD_B["Flink TaskManager"]
    end

    subgraph DataTier["Data Tier (Multi-AZ)"]
        RedisPrimary[("Redis Primary")]
        RedisReplica[("Redis Replica")]
        PGPrimary[("PostgreSQL Primary")]
        PGReplica[("PostgreSQL Read Replica")]
        KafkaCluster[("Kafka Cluster\n(3 brokers)")]
    end

    subgraph MLTier["ML Tier (GPU nodes)"]
        TritonA["Triton Server\n(GPU Node A)"]
        TritonB["Triton Server\n(GPU Node B)"]
    end

    LB["Load Balancer"] --> Zone_A
    LB --> Zone_B
    Zone_A --> DataTier
    Zone_B --> DataTier
    Zone_A --> MLTier
    Zone_B --> MLTier
    RedisPrimary <--> RedisReplica
    PGPrimary <--> PGReplica
```

### Kubernetes Namespaces

| Namespace | Services |
|-----------|----------|
| `rr-serving` | API Gateway, Recommendation Service, Search Service, Catalog Service |
| `rr-ml` | Model serving (Triton), Feature Store workers |
| `rr-streaming` | Kafka brokers, Flink Job/TaskManagers |
| `rr-pipeline` | Airflow webserver, scheduler, workers |
| `rr-observability` | Prometheus, Grafana, Loki, Evidently |
| `rr-data` | PostgreSQL, Redis, Elasticsearch, Milvus |
