# Module 05 — ML Platform

## Table of Contents

- [Overview](#overview)
- [Training Pipeline](#training-pipeline)
- [Evaluation Metrics](#evaluation-metrics)
- [Model Registry](#model-registry)
- [Model Serving](#model-serving)
- [Deployment Strategy](#deployment-strategy)

---

## Overview

The ML Platform manages the complete lifecycle of recommendation models — from data preparation and training, through evaluation and registration, to production serving and monitoring. It supports both scheduled retraining and ad-hoc experimentation.

```mermaid
graph TB
    subgraph Training["Training Pipeline (Airflow + Spark)"]
        DataExtract["Data Extraction\n(S3 + BigQuery)"]
        FeatEng["Feature Engineering\n(Spark)"]
        ModelTrain["Model Training\n(PyTorch / LightGBM)"]
        Evaluate["Evaluation\n(Offline metrics)"]
    end

    subgraph Registry["Model Registry (MLflow)"]
        MLflowReg["MLflow Registry\n· Versioning\n· Artifacts\n· Lineage"]
    end

    subgraph Serving["Model Serving"]
        BatchInference["Batch Inference\n(every 6h, Spark)"]
        RealtimeServing["Real-time Inference\n(Triton / TF Serving)"]
        NearRealtime["Near-real-time\n(Kafka → Flink → Re-score, <5s)"]
    end

    subgraph Deployment["Deployment"]
        Canary["Canary (5% traffic, 2h)"]
        Shadow["Shadow Testing"]
        BlueGreen["Blue-Green Switch"]
    end

    Training --> Registry
    Registry --> Serving
    Serving --> Deployment
    Deployment --> Monitoring["Production Monitoring\n(Evidently + Grafana)"]
    Monitoring --> Training
```

---

## Training Pipeline

### Pipeline Steps

```mermaid
flowchart LR
    A["Data Extraction\n(S3 Parquet + BigQuery)"] --> B["Data Validation\n(Great Expectations\nschema + null checks)"]
    B --> C["Feature Engineering\n(Spark)\n· Interaction aggregates\n· Negative sampling\n· Cross feature construction"]
    C --> D["Training\n(PyTorch / LightGBM)\nDistributed on Spark/GPU cluster"]
    D --> E["Evaluation\n(Holdout + temporal split)"]
    E --> F{Metrics\npass thresholds?}
    F -- Yes --> G["Register to MLflow\n(version, artifacts, metrics, tags)"]
    F -- No --> H["Alert & Investigate\n(Slack + PagerDuty)"]
    G --> I["Candidate for Deployment\n(human or auto-approval)"]
```

### Training Data Construction

| Component | Description |
|-----------|-------------|
| **Positive samples** | User interactions: clicks (weight 0.3), orders (weight 1.0), favorites (weight 0.7), reviews (weight 0.5) |
| **Negative samples** | Shown but not interacted with (weight -0.1); random unshown restaurants (weight -0.5) |
| **Temporal split** | Train: last 28 days, Validation: day 29–30, Test: last 2 days before retrain |
| **Sample ratio** | ~1:10 positive:negative |
| **Data volume** | ~50M samples per weekly retrain |
| **Debiasing** | Inverse propensity scoring (IPS) to correct for position bias in training labels |

### Model Training Schedule

| Model | Frequency | Compute | Duration | Trigger |
|-------|-----------|---------|---------|---------|
| Two-Tower (CF) | Weekly (Sunday 3AM) | 8× A100 GPU | ~3h | Scheduled |
| LightGBM Ranker | Weekly (Sunday 3AM) | 32-core CPU | ~1h | Scheduled |
| DeepFM Ranker | Weekly (Sunday 3AM) | 4× A100 GPU | ~2h | Scheduled |
| Embedding index rebuild | Weekly (Sunday 6AM) | 16-core CPU | ~2h | Post-training |
| Cold start model | Monthly | 4-core CPU | ~30min | Scheduled |
| Knowledge Graph (GNN) | Bi-weekly | 8× A100 GPU | ~4h | Scheduled |

---

## Evaluation Metrics

### Offline Metrics

| Metric | Description | Target | Threshold (Regression) |
|--------|-------------|--------|------------------------|
| **AUC-ROC** | Area under ROC curve for click prediction | ≥0.82 | Drop >2% triggers alert |
| **NDCG@10** | Normalized Discounted Cumulative Gain at 10 | ≥0.45 | Drop >5% blocks deploy |
| **NDCG@20** | NDCG at 20 | ≥0.42 | Drop >5% blocks deploy |
| **MAP@10** | Mean Average Precision at 10 | ≥0.38 | Drop >5% blocks deploy |
| **Coverage** | % of catalog appearing in recommendations | ≥30% | Drop >10% triggers alert |
| **Diversity** | Avg intra-list cuisine diversity (ILD) | ≥0.60 | Drop >10% triggers alert |
| **Location Relevance** | % recommendations within user's historical visit radius | ≥70% | Drop >10% triggers alert |

### Online Metrics (A/B Test Acceptance)

| Metric | Baseline | Minimum Improvement |
|--------|----------|---------------------|
| Click-through Rate (CTR) | ~8% | +0.5% absolute |
| Conversion Rate (order) | ~3.5% | +0.2% absolute |
| Revenue per User | $X | +1% relative |
| Session Duration | X min | No significant regression |

---

## Model Registry

### MLflow Registry Structure

Each model version in MLflow contains:

| Artifact | Description |
|---------|-------------|
| **Model binary** | Trained model weights (PyTorch `.pt`, LightGBM `.txt`, TF SavedModel) |
| **Feature schema** | Exact feature names, types, and preprocessing steps used |
| **Evaluation report** | All offline metrics on validation and test sets |
| **Training config** | Hyperparameters, data split dates, sample counts |
| **Data lineage** | Source datasets (S3 paths + versions) used for training |
| **Dependency manifest** | Python packages + versions |

### Model States

```
Registered → Staging → Production → Archived
```

| State | Description | Who Can Promote |
|-------|-------------|----------------|
| `Registered` | Just trained; awaiting evaluation | Automated pipeline |
| `Staging` | Passed offline eval; ready for shadow/canary | ML Engineer (manual review) |
| `Production` | Serving live traffic | Senior ML Engineer / auto-promotion after canary |
| `Archived` | No longer serving; retained for lineage | Auto-archival after 90d |

### Model Tagging Convention

```python
mlflow.set_tags({
    "model_type": "ranking",
    "framework": "lightgbm",
    "training_date": "2024-03-15",
    "train_data_start": "2024-02-15",
    "train_data_end": "2024-03-13",
    "ndcg_10": 0.463,
    "auc_roc": 0.831,
    "approved_by": "ml-platform-team",
    "experiment_id": "exp_ranking_v2"
})
```

---

## Model Serving

### Serving Modes

#### Batch Inference (every 6 hours)

- Pre-computes recommendation scores for active users (segment: active, power_user)
- Results stored in Redis with 6h TTL
- Triggered by Airflow DAG; uses Spark for distributed scoring
- Covers ~80% of traffic (high-cache-hit endpoint)

#### Real-time Inference

- Handles cold-path requests not covered by batch inference
- Model loaded in NVIDIA Triton Inference Server
- Supports dynamic batching (batch_size up to 512)
- GPU nodes: minimum 2× A10G per environment
- Latency target: <20ms p99 for ranking model inference

#### Near-real-time Re-scoring (<5s)

- Kafka → Flink → Recommendation re-score
- Triggered by significant events: ORDER_PLACED, FAVORITE_ADDED
- Uses lightweight session-aware ranking (LightGBM only)
- Updates Redis cache with fresh scores

### Triton Model Configuration

```yaml
name: "lightgbm_ranker"
platform: "ensemble"
max_batch_size: 512
dynamic_batching:
  preferred_batch_size: [64, 128, 256]
  max_queue_delay_microseconds: 5000
instance_group:
  - kind: KIND_GPU
    count: 1
    gpus: [0]
```

---

## Deployment Strategy

### Canary Deployment Flow

```mermaid
flowchart LR
    NewModel["New Model Version\n(Staging)"] --> ShadowTest["Shadow Testing\n(0% live traffic\nlog predictions only)"]
    ShadowTest --> CanaryDeploy["Canary Deploy\n5% traffic\n2h window"]
    CanaryDeploy --> MetricCheck{Guardrail\nMetrics OK?}
    MetricCheck -- Yes --> Expand["Expand to 25% → 50% → 100%\nBlue-Green final switch"]
    MetricCheck -- No --> Rollback["Automatic Rollback\nto previous version"]
    Expand --> Archived["Archive Previous Version\n(retain 90 days)"]
```

### Rollback Triggers

Automatic rollback is triggered if any of the following conditions are met during canary:

| Trigger | Threshold | Window |
|---------|-----------|--------|
| API latency p99 | >300ms | 5-minute rolling window |
| API error rate | >1% | 5-minute rolling window |
| NDCG@10 (online proxy) | Drop >5% vs. baseline | 1-hour window |
| Model inference latency | >50ms p99 | 5-minute rolling window |
| Feature fetch errors | >0.5% | 5-minute rolling window |

### Blue-Green Switch

Once canary passes guardrails:
1. New version promoted to `production` state in MLflow
2. Kubernetes traffic split updated: new version receives 100% traffic
3. Old version demoted to `archived` state
4. Redis model prediction cache invalidated
5. Alert sent to ML team: deployment complete
