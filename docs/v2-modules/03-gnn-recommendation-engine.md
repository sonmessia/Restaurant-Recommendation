# Module 03 — GNN Recommendation Engine

## Table of Contents
1. [GNN Architecture Design](#gnn-architecture-design)
2. [Multi-task Learning](#multi-task-learning)
3. [Training Pipeline](#training-pipeline)
4. [Inference & Top-K Generation](#inference--top-k-generation)
5. [Cold Start Handling](#cold-start-handling)

---

## GNN Architecture Design

### Overview

The GNN Recommendation Engine uses a **Graph Convolutional Network (GCN)** applied to the heterogeneous CRKG exported from FalkorDB. It produces dense 128-dimensional embedding vectors for both users and recipes.

### Input Graph

The model operates on a **heterogeneous graph** (`torch_geometric.data.HeteroData`) with:

| Node Type | Count (est.) | Features |
|---|---|---|
| User | 100 000 | age, health_conditions (one-hot), dietary_restrictions (one-hot) |
| Recipe | 50 000 | cuisine_type (one-hot), preparation_time, price, nds_score |
| Ingredient | 5 000 | category (one-hot), calories_per_100g |
| NutritionTag | 50 | name embedding (from tag description) |

| Edge Type | Direction | Used In |
|---|---|---|
| ORDERED | User → Recipe | Positive interaction signal |
| LIKES | User → Recipe | Positive interaction signal |
| CONTAINS | Recipe → Ingredient | Content features |
| HAS_TAG | Recipe → NutritionTag | Health features |
| ALLERGIC_TO | User → Ingredient | Negative constraint |

### GCN Architecture

```
Input Features (per node type)
        │
        ▼
  [Linear Projection Layer]   →  hidden_dim = 256
        │
        ▼
  [HeteroConv Layer 1]        →  GCNConv per edge type, hidden_dim = 256
        │ ReLU + Dropout(0.3)
        ▼
  [HeteroConv Layer 2]        →  GCNConv per edge type, hidden_dim = 128
        │ ReLU + Dropout(0.2)
        ▼
  [Output Embeddings]         →  user_emb[128], recipe_emb[128]
```

**Hyperparameters (defaults):**

| Hyperparameter | Default Value |
|---|---|
| Embedding dimension | 128 |
| Hidden dimension | 256 |
| Number of GCN layers | 2 |
| Dropout rate | 0.3 (layer 1), 0.2 (layer 2) |
| Activation | ReLU |
| Optimiser | Adam |
| Learning rate | 0.001 |
| Weight decay | 1e-5 |
| Batch size | 2 048 negative samples per positive |

### Message Passing Mechanism

Each GCN layer aggregates information from neighbouring nodes:

```
h_v^(l+1) = σ( W^(l) · MEAN( { h_u^(l) : u ∈ N(v) } ∪ { h_v^(l) } ) )
```

For a heterogeneous graph, each edge type `(src_type, rel, dst_type)` has its own weight matrix `W_rel^(l)`. Aggregations from different edge types are summed at the destination node.

**Example — Recipe embedding update:**

```
h_recipe^(l+1) = σ(
  W_ingredient · MEAN( h_ingredient : CONTAINS edges ) +
  W_tag        · MEAN( h_tag        : HAS_TAG edges )  +
  W_self       · h_recipe^(l)
)
```

---

## Multi-task Learning

### Task 1 — Preference Prediction

Predict the probability that a user will like (interact positively with) a recipe.

**Method**: Bayesian Personalised Ranking (BPR) loss.

```
L_preference = -∑ log σ(score(u, r_pos) − score(u, r_neg))
```

Where `score(u, r) = h_u · h_r` (dot product of embeddings).

**Negative sampling**: For each positive `(user, recipe)` pair, sample 5 random recipes the user has not interacted with as negatives.

### Task 2 — Health Score (NDS Compatibility)

Predict how well a recipe aligns with a user's health goals, using the **Nutrient Density Score (NDS)**.

**Method**: Mean Squared Error on normalised NDS.

```
L_health = MSE( f_health(h_u, h_r), NDS_compatibility(u, r) )
```

`NDS_compatibility(u, r)` is a precomputed label combining:
- Recipe's `nds_score`
- Overlap between recipe's `HAS_TAG` tags and user's known health conditions
- Penalty for recipes containing allergens

### Combined Loss

```
L_total = α × L_preference + (1 − α) × L_health
```

| Hyperparameter | Default | Range | Notes |
|---|---|---|---|
| α (alpha) | 0.6 | 0.3–0.8 | Higher α = more preference-focused |

### Training Strategy

**Joint optimisation** (both tasks trained simultaneously per batch) is the default, as it produces better health-aware embeddings than alternating optimisation.

---

## Training Pipeline

### Step-by-Step

```mermaid
flowchart TD
    A[FalkorDB: export CRKG] --> B[Build HeteroData]
    B --> C[Temporal train/val/test split]
    C --> D[Training loop 50 epochs]
    D --> E{Val NDCG@10 improves?}
    E -- Yes --> F[Save checkpoint]
    F --> D
    E -- No after 5 epochs --> G[Early stopping]
    G --> H[Load best checkpoint]
    H --> I[Inference: compute all embeddings]
    I --> J[Score all user-recipe pairs]
    J --> K[Select Top-K per user]
    K --> L[Write RECOMMENDED_FOR edges to FalkorDB]
```

### Data Extraction from FalkorDB

```cypher
-- Export interaction edges for training
MATCH (u:User)-[r:ORDERED|LIKES]->(rec:Recipe)
RETURN u.user_id AS user_id,
       rec.recipe_id AS recipe_id,
       r.rating AS rating,
       r.timestamp AS timestamp
ORDER BY timestamp ASC
```

```cypher
-- Export recipe content edges
MATCH (rec:Recipe)-[:CONTAINS]->(i:Ingredient)
RETURN rec.recipe_id, i.ingredient_id

MATCH (rec:Recipe)-[ht:HAS_TAG]->(t:NutritionTag)
WHERE ht.confidence_score >= 0.7
RETURN rec.recipe_id, t.tag_id, ht.confidence_score
```

### Train / Val / Test Split

**Temporal split** (recommended over random split to prevent data leakage):

- Sort all interaction edges by `timestamp`
- **Train**: oldest 80 % of interactions
- **Validation**: next 10 %
- **Test**: most recent 10 %

This ensures the model is evaluated on its ability to predict future interactions, not past ones.

### Evaluation Metrics

| Metric | Definition | Target |
|---|---|---|
| **NDCG@10** | Normalised Discounted Cumulative Gain at K=10 | ≥ 0.35 |
| **Hit Rate@10** | % of users where true item appears in top-10 | ≥ 0.45 |
| **Precision@10** | Avg fraction of top-10 that are relevant | ≥ 0.15 |
| **Health Coverage Score** | % of top-10 with ≥ 1 health tag matching user conditions | ≥ 0.60 |

### Hyperparameter Tuning

Use **Optuna** or manual grid search over:

| Hyperparameter | Search Range |
|---|---|
| Learning rate | {1e-4, 5e-4, 1e-3, 5e-3} |
| Embedding dim | {64, 128, 256} |
| Hidden dim | {128, 256, 512} |
| Num GCN layers | {1, 2, 3} |
| Alpha (α) | {0.3, 0.5, 0.6, 0.7, 0.8} |
| Dropout | {0.1, 0.2, 0.3, 0.5} |

### Training Schedule

| Step | Duration |
|---|---|
| Graph export from FalkorDB | ~5–10 min |
| HeteroData build + split | ~5 min |
| Training (50 epochs) | ~60–120 min |
| Inference + scoring | ~10–20 min |
| FalkorDB write-back | ~5–10 min |
| **Total nightly job** | **~90–165 min** |

Scheduled at **02:00 UTC** daily; must complete before 06:00 UTC to be ready for morning traffic.

---

## Inference & Top-K Generation

### Scoring Formula

After training, every user–recipe pair receives a combined score:

```
combined_score(u, r) = α × preference_score(u, r) + (1 − α) × health_score(u, r)

preference_score(u, r) = sigmoid( h_u · h_r )

health_score(u, r) = sigmoid( NDS_compatibility(u, r) )
```

### Top-K Selection

For efficiency (100 000 users × 50 000 recipes = 5 B pairs), use **Approximate Nearest Neighbour (ANN)**:

1. Index all recipe embeddings with `faiss.IndexFlatIP` (inner product).
2. For each user embedding, retrieve top-500 candidates via ANN.
3. Re-rank with the full combined score (preference + health).
4. Select top-K = 50 per user.
5. Filter out allergen violations.

### Write-Back to FalkorDB

```cypher
// Upsert RECOMMENDED_FOR edge
MERGE (r:Recipe {recipe_id: $recipe_id})
MERGE (u:User {user_id: $user_id})
MERGE (r)-[rec:RECOMMENDED_FOR]->(u)
SET rec.preference_score = $preference_score,
    rec.health_score      = $health_score,
    rec.combined_score    = $combined_score,
    rec.model_version     = $model_version,
    rec.generated_at      = $generated_at
```

---

## Cold Start Handling

### New Users (No Order History)

| Step | Strategy |
|---|---|
| 1 | **Onboarding quiz**: collect health conditions, dietary restrictions, favourite cuisines |
| 2 | **Profile-based filtering**: return recipes matching their declared health tags |
| 3 | **Popularity fallback**: top-50 globally popular recipes (by `popularity_score`) |
| 4 | **Gradual personalisation**: after 5+ orders, GNN embeddings become meaningful |

### New Recipes (No Interactions)

| Step | Strategy |
|---|---|
| 1 | **Content-based similarity**: use ingredient + nutrition tag overlap to find the nearest existing recipe |
| 2 | **Inherit embeddings**: initialise the new recipe's embedding as the mean of its top-3 ingredient embeddings |
| 3 | **Natural integration**: after 24 h of orders, the next nightly GNN run incorporates the new recipe |
