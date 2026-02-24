# Tech Stack

## Table of Contents

- [Overview](#overview)
- [API & Serving Layer](#api--serving-layer)
- [ML & Recommendation Layer](#ml--recommendation-layer)
- [Data Storage Layer](#data-storage-layer)
- [Streaming & Batch Processing](#streaming--batch-processing)
- [ML Operations](#ml-operations)
- [Observability](#observability)
- [Infrastructure & CI/CD](#infrastructure--cicd)
- [Alternatives Considered](#alternatives-considered)

---

## Overview

The technology choices for the Restaurant Recommendation System prioritize:
1. **Low latency** — p50 <60ms, p99 <150ms for recommendation serving
2. **Scalability** — horizontally scalable stateless services
3. **ML Flexibility** — support rapid model iteration and A/B testing
4. **Operational Maturity** — proven technologies with strong community and tooling

---

## API & Serving Layer

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Primary API | **FastAPI** (Python) | ≥0.100 | Async I/O, native Pydantic validation, auto OpenAPI docs, extensive ML ecosystem integration |
| High-throughput endpoints | **Go** (net/http) | ≥1.21 | Sub-millisecond overhead for catalog lookups and health checks; lower memory footprint per connection |
| API Gateway | **NGINX** / AWS API Gateway | — | Battle-tested reverse proxy; supports JWT validation, rate limiting, TLS termination |
| Load Balancer | **AWS ALB** / NGINX | — | L7 routing, health checks, sticky sessions for stateful A/B buckets |
| Service Mesh | **Istio** | — | mTLS between services, fine-grained traffic management, distributed tracing |

### Justification: FastAPI vs. Flask/Django
FastAPI was chosen over Flask because:
- Native `async`/`await` support eliminates blocking I/O bottlenecks during feature-store and database calls
- Pydantic models enforce schema validation with zero extra code
- Auto-generated OpenAPI documentation reduces maintenance burden
- ~3× higher throughput than synchronous Flask for I/O-bound workloads

---

## ML & Recommendation Layer

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Deep Learning Framework | **PyTorch** | ≥2.0 | Dynamic computation graphs accelerate research; TorchScript for production export |
| Gradient Boosting | **LightGBM** | ≥4.0 | Fastest training on tabular ranking features; native ranking loss (LambdaRank) |
| Gradient Boosting (alt) | **XGBoost** | ≥2.0 | Complementary to LightGBM; better on sparse features |
| Deep Ranking Models | **TensorFlow** | ≥2.13 | Wide&Deep, DIN models production-deployed via TF Serving |
| ANN / Vector Search | **Milvus** | ≥2.3 | Purpose-built for billion-scale ANN; HNSW + IVF indexes; cloud-native |
| Full-text & Geo Search | **Elasticsearch** | ≥8.x | Geo-distance queries, BM25 text ranking, real-time index updates |
| Recommendation Frameworks | **RecBole** / custom | — | Rapid prototyping of CF, BPR, Two-Tower baselines |

### Justification: PyTorch vs. TensorFlow
- PyTorch used for **research and Two-Tower / Neural CF** training due to flexible architecture design
- TensorFlow used for **production serving** (Wide&Deep, DIN) due to mature TF Serving ecosystem
- Both frameworks are maintained in the same ML platform; model conversion via ONNX where needed

---

## Data Storage Layer

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Primary OLTP | **PostgreSQL** | ≥15 | ACID transactions for user accounts, restaurant catalog, orders; PostGIS extension for geo queries |
| Cache / Online Feature Store | **Redis Cluster** | ≥7.0 | Sub-millisecond key lookups; native data structures (Sorted Sets for rankings, Hashes for feature vectors) |
| Vector Database | **Milvus** | ≥2.3 | Persistent ANN search; supports 128–768d embeddings; horizontal sharding |
| Search Engine | **Elasticsearch** | ≥8.x | Restaurant geo search, full-text menu/description search, aggregations |
| Offline Feature Store | **S3 / GCS** (Parquet) | — | Cost-effective columnar storage for historical features; Spark-compatible |
| Analytics / BI | **BigQuery** | — | Serverless analytics on offline feature data; direct connector for Metabase |
| Object Storage | **S3 / GCS** | — | Model artifacts, restaurant photos, log archives |

### Justification: Redis vs. Memcached
Redis was chosen because:
- Rich data structures (Sorted Sets, Hashes) map naturally to recommendation scores and feature vectors
- Persistence (AOF/RDB) provides warm-restart capability
- Cluster mode supports horizontal sharding for terabyte-scale feature data
- Pub/Sub used for real-time feature invalidation

### Justification: Milvus vs. Pinecone / Weaviate
- Milvus is fully open-source and self-hosted (no vendor lock-in)
- Supports multiple index types (HNSW, IVF_PQ) allowing latency/recall trade-off tuning
- Native Kubernetes operator for deployment
- At 100M+ restaurant embeddings, self-hosted is significantly more cost-effective

---

## Streaming & Batch Processing

| Component | Technology | Version | Justification |
|-----------|-----------|---------|---------------|
| Message Broker | **Apache Kafka** | ≥3.5 | High-throughput, durable event log; partitioned for parallelism; compacted topics for CDC |
| Stream Processing | **Apache Flink** | ≥1.17 | Exactly-once semantics; stateful stream processing for session aggregation; native Kafka connector |
| Batch Processing | **Apache Spark** | ≥3.4 | Distributed large-scale feature engineering; PySpark for ML pipelines |
| Workflow Orchestration | **Apache Airflow** | ≥2.7 | DAG-based pipelines; extensive operator ecosystem; native Kubernetes executor |

### Justification: Flink vs. Spark Streaming
- Flink provides **true streaming** (per-event) with low latency (~100ms), critical for <5s session feature updates
- Spark Streaming (micro-batch) introduces 1–5s batch delays, insufficient for real-time personalization
- Flink's stateful operators simplify session window aggregations
- Spark Structured Streaming used for batch-heavy ETL jobs where Flink is unnecessary overhead

---

## ML Operations

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Model Registry | **MLflow** | Experiment tracking, model versioning, artifact store; integrates with Spark and PyTorch/TF |
| Model Serving | **NVIDIA Triton Inference Server** | GPU-optimized; supports TensorFlow, PyTorch, ONNX; dynamic batching; concurrent model execution |
| TF Model Serving | **TensorFlow Serving** | Native TF SavedModel serving; optimized for Wide&Deep / DIN models |
| ML Monitoring | **Evidently AI** | Open-source; data/prediction drift reports; integrates with Grafana dashboards |
| Feature Engineering | **Feast** (partial) / custom | Online/offline feature consistency; restaurant-domain custom features handled by bespoke pipelines |

---

## Observability

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Metrics | **Prometheus** | De-facto standard; pull-based scraping; rich ecosystem of exporters |
| Dashboards | **Grafana** | Native Prometheus datasource; Loki log integration; alerting rules |
| Log Aggregation | **ELK Stack** (Elasticsearch + Logstash + Kibana) / **Grafana Loki** | ELK for complex log search; Loki for cost-effective label-indexed log storage |
| Distributed Tracing | **Jaeger** | OpenTelemetry-compatible; end-to-end request trace for latency debugging |
| Business Metrics | **Metabase** | Self-hosted BI; connects to BigQuery/PostgreSQL; used by product/business teams |
| Alerting | **PagerDuty** + Grafana Alerts | On-call routing with escalation policies; Grafana alert rules for thresholds |

---

## Infrastructure & CI/CD

| Component | Technology | Justification |
|-----------|-----------|---------------|
| Containerization | **Docker** (multi-stage builds) | Reproducible builds; minimized image sizes via multi-stage patterns |
| Orchestration | **Kubernetes** (EKS / GKE) | Industry standard; supports GPU nodes for ML inference; auto-scaling |
| Service Mesh | **Istio** | mTLS, traffic policies, circuit breaking |
| CI/CD | **GitHub Actions** | Native GitHub integration; matrix builds; OIDC-based cloud auth; cost-effective |
| Infrastructure as Code | **Terraform** | Declarative cloud resource management; state management with remote backends |
| Secret Management | **AWS Secrets Manager** / **HashiCorp Vault** | Centralized secret rotation; Kubernetes external-secrets operator |
| Container Registry | **AWS ECR** / **GCR** | Private registry with vulnerability scanning; integrated with EKS/GKE |

---

## Alternatives Considered

| Decision | Chosen | Alternative | Reason Not Chosen |
|----------|--------|-------------|------------------|
| API Framework | FastAPI | Flask, Django REST | Flask lacks native async; Django too heavyweight for microservice |
| ML Serving | Triton | BentoML, Seldon | Triton has superior GPU utilization and dynamic batching |
| Vector DB | Milvus | Pinecone, Weaviate | Pinecone: vendor lock-in, cost at scale; Weaviate: less mature HNSW performance |
| Stream Processing | Flink | Spark Streaming, Kinesis | Spark Streaming micro-batch too slow; Kinesis: AWS vendor lock-in |
| Workflow Orchestration | Airflow | Prefect, Dagster | Airflow: largest community, most operators; Prefect/Dagster less mature at enterprise scale |
| Message Broker | Kafka | RabbitMQ, AWS SQS | RabbitMQ not designed for high-throughput log streaming; SQS: vendor lock-in |
| Monitoring | Prometheus + Grafana | Datadog, New Relic | Datadog/New Relic: high cost at scale; Prometheus open-source with equivalent capability |
| Model Registry | MLflow | W&B, Neptune | W&B/Neptune: SaaS cost; MLflow self-hosted, fully open-source |
| Relational DB | PostgreSQL | MySQL, CockroachDB | PostgreSQL: PostGIS extension critical for geo queries; CockroachDB adds distributed overhead |
