# Deployment

## Table of Contents

- [Overview](#overview)
- [Deployment Architecture Diagram](#deployment-architecture-diagram)
- [Container Strategy](#container-strategy)
- [Kubernetes Configuration](#kubernetes-configuration)
- [CI/CD Pipeline](#cicd-pipeline)
- [Environments](#environments)
- [Scaling Strategy](#scaling-strategy)

---

## Overview

The Restaurant Recommendation system is deployed as containerized microservices on Kubernetes. The deployment targets AWS EKS (or GKE) with multi-availability-zone redundancy and GPU node pools for ML inference.

---

## Deployment Architecture Diagram

```mermaid
graph TB
    subgraph Internet["Internet"]
        Users["👤 Users\n(Mobile / Web)"]
        Partners["🔗 Partners\n(API clients)"]
    end

    subgraph AWS["AWS / GCP Cloud"]
        subgraph CDN["CDN Layer"]
            CloudFront["CloudFront / Cloud CDN\n(Edge caching 5-15min TTL)"]
        end

        subgraph Ingress["Ingress Layer"]
            ALB["Application Load Balancer\n(L7, SSL termination)"]
            NGINX["NGINX Ingress Controller\n(Kubernetes)"]
        end

        subgraph K8s["Kubernetes Cluster (EKS / GKE)"]
            subgraph NS_Serving["namespace: rr-serving"]
                APIGW["API Gateway Pods\n(3+ replicas)"]
                RecSvc["Recommendation Service\n(3+ replicas, FastAPI)"]
                SearchSvc["Search Re-rank Service\n(2+ replicas)"]
                CatalogSvc["Catalog Service\n(2+ replicas, Go)"]
            end

            subgraph NS_ML["namespace: rr-ml"]
                Triton["Triton Inference Server\n(2+ GPU replicas)"]
                FeatureWorker["Feature Store Workers\n(2+ replicas)"]
            end

            subgraph NS_Streaming["namespace: rr-streaming"]
                KafkaBrokers["Kafka Brokers\n(3 replicas)"]
                FlinkJM["Flink JobManager\n(1 replica, HA)"]
                FlinkTM["Flink TaskManagers\n(3+ replicas)"]
            end

            subgraph NS_Pipeline["namespace: rr-pipeline"]
                AirflowWeb["Airflow Webserver\n(1 replica)"]
                AirflowSched["Airflow Scheduler\n(1 replica)"]
                AirflowWorkers["Airflow Workers\n(2+ replicas)"]
            end

            subgraph NS_Observability["namespace: rr-observability"]
                Prometheus["Prometheus"]
                Grafana["Grafana"]
                Loki["Loki"]
                Jaeger["Jaeger"]
            end
        end

        subgraph DataTier["Managed Data Services"]
            RDSPostgres[("RDS PostgreSQL\n(Multi-AZ)")]
            ElastiCache[("ElastiCache Redis\n(Cluster mode, 6 shards)")]
            MilvusCluster[("Milvus Cluster\n(3 replicas)")]
            ES[("Amazon OpenSearch\n(3 nodes)")]
            S3[("S3 / GCS\n(Feature store, artifacts)")]
            BigQuery[("BigQuery\n(Analytics)")]
        end
    end

    Users --> CloudFront
    Partners --> ALB
    CloudFront --> ALB
    ALB --> NGINX
    NGINX --> NS_Serving
    NS_Serving --> NS_ML
    NS_Serving --> DataTier
    NS_ML --> DataTier
    NS_Streaming --> DataTier
    NS_Pipeline --> DataTier
    NS_Serving --> NS_Streaming
```

---

## Container Strategy

### Docker Multi-Stage Build Pattern

All services use multi-stage Docker builds to minimize image size and attack surface:

```dockerfile
# Stage 1: Builder
FROM python:3.11-slim AS builder
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir --user -r requirements.txt

# Stage 2: Runtime
FROM python:3.11-slim AS runtime
WORKDIR /app

# Copy only installed packages from builder
COPY --from=builder /root/.local /root/.local

# Copy application code
COPY src/ ./src/
COPY config/ ./config/

ENV PATH=/root/.local/bin:$PATH
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

# Non-root user for security
RUN groupadd -r appuser && useradd -r -g appuser appuser
USER appuser

EXPOSE 8000
CMD ["uvicorn", "src.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

### Image Registry

| Service | Registry | Image Tag Strategy |
|---------|----------|-------------------|
| All services | AWS ECR / GCR | `{service}:{git-sha}` for traceability |
| ML models | ECR | `{service}:{model-version}` |
| Base images | ECR (mirrored) | Pinned SHA for reproducibility |

### Image Security

- All images scanned with **Trivy** in CI before push
- Base images updated weekly (automated PR)
- No `latest` tag in production — all images pinned to SHA or semantic version

---

## Kubernetes Configuration

### Namespace Strategy

| Namespace | Services | Network Policy |
|-----------|----------|---------------|
| `rr-serving` | API Gateway, Recommendation, Search, Catalog | Ingress from load balancer only |
| `rr-ml` | Triton, Feature Workers | Ingress from `rr-serving` only |
| `rr-streaming` | Kafka, Flink | Ingress from `rr-serving`, `rr-pipeline` |
| `rr-pipeline` | Airflow | No ingress from external |
| `rr-observability` | Prometheus, Grafana, Loki, Jaeger | Ingress from admin network only |
| `rr-data` | Redis, PostgreSQL (if self-hosted) | Ingress from `rr-serving`, `rr-ml`, `rr-pipeline` |

### Resource Requests & Limits

| Service | CPU Request | CPU Limit | Memory Request | Memory Limit |
|---------|-------------|-----------|----------------|-------------|
| Recommendation Service | 500m | 2000m | 512Mi | 2Gi |
| API Gateway | 250m | 1000m | 256Mi | 512Mi |
| Search Service | 500m | 1500m | 512Mi | 1Gi |
| Catalog Service (Go) | 100m | 500m | 128Mi | 256Mi |
| Triton (GPU) | 2000m | 4000m | 4Gi | 8Gi |
| Flink TaskManager | 1000m | 2000m | 2Gi | 4Gi |
| Airflow Worker | 500m | 2000m | 1Gi | 4Gi |

### Horizontal Pod Autoscaler (HPA)

```yaml
# Recommendation Service HPA
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: recommendation-service-hpa
  namespace: rr-serving
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: recommendation-service
  minReplicas: 3
  maxReplicas: 20
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
    - type: Pods
      pods:
        metric:
          name: http_requests_per_second
        target:
          type: AverageValue
          averageValue: "500"
```

### Pod Disruption Budgets

All production services have PDBs to ensure availability during rolling updates:

```yaml
apiVersion: policy/v1
kind: PodDisruptionBudget
metadata:
  name: recommendation-service-pdb
  namespace: rr-serving
spec:
  minAvailable: 2
  selector:
    matchLabels:
      app: recommendation-service
```

---

## CI/CD Pipeline

### GitHub Actions Workflow

```mermaid
flowchart LR
    PR["Pull Request"] --> Lint["Lint & Type Check\n(ruff, mypy)"]
    Lint --> Test["Unit & Integration Tests\n(pytest)"]
    Test --> Security["Security Scan\n(Trivy image scan\nCodeQL SAST)"]
    Security --> Build["Docker Build\n(multi-stage)"]
    Build --> Push["Push to ECR\n(tagged with git SHA)"]
    Push --> DeployDev["Deploy to Dev\n(auto on merge to main)"]
    DeployDev --> SmokeTest["Smoke Tests\n(API health checks)"]
    SmokeTest --> DeployStaging["Deploy to Staging\n(auto after smoke pass)"]
    DeployStaging --> IntegrationTest["Integration Tests\n(E2E test suite)"]
    IntegrationTest --> ManualApproval["Manual Approval\n(required for production)"]
    ManualApproval --> DeployProd["Deploy to Production\n(canary → blue-green)"]
    DeployProd --> ProdVerify["Production Verification\n(automated health checks)"]
```

### Workflow File Structure

```
.github/workflows/
├── ci.yml              # Lint, test, security scan (on PR)
├── build-push.yml      # Docker build & push (on merge to main)
├── deploy-dev.yml      # Auto-deploy to dev (on merge to main)
├── deploy-staging.yml  # Auto-deploy to staging (after dev smoke tests)
├── deploy-production.yml # Manual-approval production deploy
└── model-deploy.yml    # ML model canary deployment workflow
```

### CI Pipeline (`ci.yml`) Steps

| Step | Tool | Failure Mode |
|------|------|-------------|
| Lint (Python) | `ruff check` | Block merge |
| Type check | `mypy` | Block merge |
| Unit tests | `pytest` (>90% coverage required) | Block merge |
| Integration tests | `pytest -m integration` | Block merge |
| Image security scan | Trivy | Block merge (CRITICAL/HIGH CVEs) |
| SAST | CodeQL | Advisory (non-blocking for now) |
| Dependency check | `pip-audit` | Block merge |

### Deployment Strategy in CI/CD

```yaml
# deploy-production.yml (excerpt)
steps:
  - name: Deploy Canary (5%)
    run: |
      kubectl set image deployment/recommendation-service \
        recommendation-service=$IMAGE_TAG \
        --namespace rr-serving
      kubectl patch service recommendation-service \
        -p '{"spec":{"selector":{"version":"canary"}}}' \
        --namespace rr-serving
      # Route 5% traffic to canary via Istio VirtualService

  - name: Monitor Canary (2h)
    run: ./scripts/monitor-canary.sh --duration 2h --error-threshold 0.01

  - name: Promote to 100% (Blue-Green)
    if: success()
    run: |
      kubectl patch virtualservice recommendation-service \
        -p '{"spec":{"http":[{"route":[{"destination":{"host":"recommendation-service","subset":"new"},"weight":100}]}]}}' \
        --namespace rr-serving
```

---

## Environments

| Environment | Purpose | Cluster Size | Data | Auto-Deploy |
|-------------|---------|-------------|------|-------------|
| **Development** (`dev`) | Feature development, unit testing | Small (1 replica per service) | Synthetic data | Yes (on merge to `main`) |
| **Staging** (`staging`) | Integration testing, QA, load testing | Medium (2 replicas per service) | Anonymized production copy | Yes (after dev smoke tests) |
| **Production** (`prod`) | Live traffic | Full HA (3+ replicas, multi-AZ) | Real data | Manual approval required |

### Environment-Specific Configuration

| Configuration | Dev | Staging | Production |
|--------------|-----|---------|-----------|
| Redis | Single node | 3-shard cluster | 6-shard cluster |
| PostgreSQL | RDS t3.medium | RDS r6g.large | RDS r6g.2xlarge (Multi-AZ) |
| Kafka | 1 broker | 3 brokers | 3 brokers (Multi-AZ) |
| GPU nodes | None (CPU-only inference) | 1× GPU node | 2+ GPU nodes per AZ |
| Log retention | 7 days | 30 days | 90 days hot / 1yr cold |
| Monitoring | Basic | Full | Full + PagerDuty alerting |

---

## Scaling Strategy

### API Service (CPU-Based HPA)

- **Min replicas**: 3 (across 3 AZs)
- **Max replicas**: 20
- **Scale-up trigger**: CPU utilization >70% for 60s
- **Scale-down trigger**: CPU utilization <40% for 300s
- **Scale-down stabilization**: 5 minutes (prevent flapping)

### ML Inference (GPU-Based HPA)

- **Technology**: KEDA (Kubernetes Event-Driven Autoscaling) with Prometheus metrics
- **Min replicas**: 2 (1 per AZ)
- **Max replicas**: 8
- **Scale-up trigger**: Triton queue depth >50 requests
- **Scale-down trigger**: Queue depth <5 for 5 minutes
- **Node provisioner**: Karpenter (AWS) / Cluster Autoscaler for GPU node pool

### Redis (Cluster Mode)

- **Sharding**: 6 shards, consistent hash slots
- **Replicas**: 1 replica per shard (total 12 nodes)
- **Scaling**: Manual shard addition (requires data rebalancing, planned maintenance)
- **Memory target**: <70% utilization before scaling

### Kafka (Partition-Based)

- **Partitions**: `user-events-raw` — 24 partitions (for 24 Flink parallelism)
- **Retention**: 7 days (raw events), 24h (processed events)
- **Scaling trigger**: Consumer lag >50,000 messages for >10 minutes
- **Broker scaling**: Add broker + rebalance partitions (handled via Confluent Operator)

### Flink (TaskManager Scaling)

- **Min TaskManagers**: 3
- **Max TaskManagers**: 12
- **Scaling**: Based on Kafka consumer lag via KEDA
- **Checkpoint interval**: 30 seconds (ensures <30s recovery time)
