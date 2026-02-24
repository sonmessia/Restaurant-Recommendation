# Module 02 — Recommendation Engine

## Table of Contents

- [Overview](#overview)
- [Stage 1: Candidate Generation](#stage-1-candidate-generation)
- [Stage 2: Scoring & Ranking](#stage-2-scoring--ranking)
- [Stage 3: Re-ranking & Business Logic](#stage-3-re-ranking--business-logic)
- [Cold Start Handling](#cold-start-handling)
- [Pipeline Architecture](#pipeline-architecture)

---

## Overview

The Recommendation Engine operates as a three-stage funnel:

```
All Restaurants (~100k+)
        ↓
[Stage 1: Candidate Generation]  → 500–2000 candidates
        ↓
[Stage 2: Scoring & Ranking]     → top 50–200
        ↓
[Stage 3: Re-ranking & Business Logic] → final top 10–50
```

Each stage narrows the candidate set while adding more expensive (but more precise) signals.

---

## Stage 1: Candidate Generation

**Goal**: Retrieve 500–2000 relevant restaurant candidates with latency <15ms using multiple lightweight retrieval strategies in parallel.

### Retrieval Strategies

#### 1.1 Collaborative Filtering

| Model | Description | Output |
|-------|-------------|--------|
| **Two-Tower** | Dual encoder: user tower (demographics + behavior) and item tower (restaurant attributes). ANN search in Milvus using HNSW index. | Top-N by cosine similarity |
| **Neural CF** | Dot-product interaction between learned user and item embeddings | Top-N from pre-computed index |
| **ALS** (offline) | Matrix factorization; pre-computed user–item scores stored in Redis | Lookup by user_id |
| **BPR** | Bayesian Personalized Ranking; optimizes for pairwise ranking | Offline scoring |

#### 1.2 Content-Based Filtering

- **Text similarity**: Sentence-BERT embeddings for restaurant description + cuisine tags; ANN search via Milvus HNSW index (768d)
- **Image similarity**: ResNet-50 image embeddings; HNSW ANN search (512d)
- **Query**: User's cuisine preference vector used as query embedding

#### 1.3 Popularity & Trending

- **Global popularity**: Pre-computed `popularity_score` ∈ [0, 1] (order count × recency-weighted)
- **Time-decay**: `score(t) = base_score × e^(-λt)`, λ = 0.1/day, stored in Redis Sorted Set
- **Local trending**: Top restaurants in the user's current geohash cluster (precision 6, ~1.2km × 0.6km)

#### 1.4 Location-Aware Filtering

- **Geofencing**: Elasticsearch `geo_distance` query within user-configured radius
- **Configurable radius**: 1–50km (default 5km for mobile, 10km for web)
- **Geohash pre-filter**: Reduce Elasticsearch scan using geohash bounding cells
- **Distance score**: `distance_score = 1 / (1 + distance_km)` used as a ranking signal later

#### 1.5 Cuisine Matching

- User's top 5 cuisine preferences (from profile) are used to directly query restaurants matching those cuisines via PostgreSQL index on `primary_cuisine`
- Ensures strong cuisine relevance even when collaborative signals are weak

#### 1.6 Knowledge Graph (GNN)

- Graph Neural Network captures entity relationships: User → visited → Restaurant → serves → Cuisine → similar → Cuisine
- GraphSAGE model generates neighborhood-aggregated embeddings
- Provides candidates based on multi-hop entity relationships (e.g., "users who liked X also liked Y in same cuisine family")

### Candidate Merging

After parallel retrieval, candidates are:
1. **Deduplicated** by `restaurant_id`
2. **Geo-filtered**: restaurants outside configured radius are dropped
3. **Status-filtered**: `status != active` and `is_open_now == false` (soft filter; applied here for efficiency) are optionally excluded
4. **Capped** at 2000 candidates (top-N by retrieval score per source, then merged)

---

## Stage 2: Scoring & Ranking

**Goal**: Score and rank 500–2000 candidates using a rich feature set and ML ranking models, producing a top 50–200 ranked list in ~15ms.

### Feature Engineering

#### User Features

| Feature | Description | Dimensionality |
|---------|-------------|---------------|
| `user_embedding` | Two-Tower user tower output | 128d |
| `user_segment` | cold_start / warm / active / power_user / churning | 1 (categorical) |
| `top_cuisines` | Top-3 cuisine preferences with affinity scores | 6 floats |
| `price_preference` | Preferred price tier (1–4) | 1 |
| `recency` | Days since last interaction | 1 |
| `frequency` | Orders per month (last 90d) | 1 |
| `monetary` | Avg spend per meal (USD) | 1 |
| `dietary_flags` | vegetarian, vegan, halal, gluten_free | 4 booleans |
| `session_clicks` | Number of restaurants clicked in current session | 1 |
| `time_of_day` | Hour of day (0–23) | 1 |

#### Restaurant Features

| Feature | Description | Dimensionality |
|---------|-------------|---------------|
| `restaurant_embedding` | Two-Tower item tower output | 128d |
| `cuisine_embedding` | Cuisine taxonomy embedding | 32d |
| `price_tier` | $ to $$$$ (1–4) | 1 |
| `avg_rating` | Overall avg rating (0–5) | 1 |
| `rating_breakdown` | food, service, ambiance, value ratings | 4 floats |
| `review_count` | Total review count (log-scaled) | 1 |
| `distance_km` | Distance from user's location | 1 |
| `popularity_score` | Time-decayed popularity score | 1 |
| `is_new` | Restaurant created <30 days ago | 1 boolean |
| `has_outdoor_seating` | Outdoor seating availability | 1 boolean |

#### Context Features

| Feature | Description |
|---------|-------------|
| `time_of_day` | Hour bucket: breakfast (6–10), lunch (11–14), afternoon (14–17), dinner (17–22), late (22–6) |
| `day_of_week` | Weekday vs. weekend |
| `device_type` | mobile / tablet / desktop |
| `meal_occasion` | Inferred from time + user history: solo / business / date / family |

#### Cross Features

| Feature | Description |
|---------|-------------|
| `user_cuisine_affinity` | User cuisine preference score × restaurant primary cuisine match |
| `user_price_match` | Abs difference between user preferred_price_tier and restaurant price_tier |
| `user_restaurant_embedding_similarity` | Dot product of user_embedding and restaurant_embedding |
| `user_distance_affinity` | Historical median distance user visits × current restaurant distance |

### Ranking Models

| Model | Type | Use Case |
|-------|------|---------|
| **LightGBM** | Gradient Boosting (LambdaRank) | Primary ranker; tabular features; fast inference |
| **XGBoost** | Gradient Boosting | Ensemble fallback; better on sparse feature sets |
| **DeepFM** | Deep learning (FM + DNN) | Captures high-order feature interactions |
| **Wide & Deep** | Deep learning | Wide: memorization; Deep: generalization |
| **DIN** | Attention-based deep learning | Dynamic interest network using user's click history sequence |

**Production ranker**: LightGBM (primary) + DeepFM (secondary, async reranking for high-traffic users)

### Multi-Objective Scoring

The final ranking score combines multiple objectives:

```
final_score = w_relevance × relevance_score
            + w_distance  × distance_score
            + w_price     × price_match_score
            + w_rating    × rating_score
```

Default weights: `w_relevance=0.55, w_distance=0.20, w_price=0.10, w_rating=0.15`
Weights are tuned per user segment and updated quarterly via A/B experiments.

---

## Stage 3: Re-ranking & Business Logic

**Goal**: Apply diversity, freshness, and business rules to the top 50–200 ranked candidates to produce the final top 10–50 shown to users.

### Diversity Injection (MMR)

Maximal Marginal Relevance (MMR) balances relevance and diversity:

```
MMR_score(r) = λ × relevance(r) - (1-λ) × max_{s ∈ S} sim(r, s)
```

Where `S` is the set of already-selected restaurants and `sim` is cuisine/embedding similarity.

- **λ** = 0.7 (tunable; higher = more relevance-focused)
- **category_max_ratio** = 0.4 (max 40% of results can share the same primary cuisine)
- Prevents showing 10 Vietnamese restaurants when diverse options exist

### Freshness Boost

- New restaurants (created <30 days): `+0.05` score boost
- New restaurants (30–90 days): `+0.02` score boost
- Ensures new restaurant discovery and catalog health

### Business Rules

| Rule | Description | Priority |
|------|-------------|----------|
| **Exclude closed** | Remove restaurants currently closed (is_open_now = false) for dinner/lunch requests | High |
| **Exclude already visited** | Optionally hide restaurants the user visited in the past 7 days (configurable per user setting) | Medium |
| **Sponsored boost** | Verified sponsored restaurants receive a `+0.10` score lift, capped at max 2 per page | Medium |
| **High-margin boost** | Internal signal; `+0.03` for partners on premium tier | Low |
| **Geo availability** | Respect delivery zone boundaries if applicable | High |
| **Operating hours filter** | Hard filter: closed restaurants excluded from results | High |
| **Allergen safety filter** | Hard filter: restaurants with user's allergens are excluded | High |

### Fairness Constraints

- **Minimum exposure**: Small restaurants (review_count < 50) are guaranteed ≥1 slot per 10 results page
- **Exploration slots**: 5–10% of result slots are reserved for exploration (non-greedy picks to combat popularity bias)
- **Position bias calibration**: Model scores are calibrated to account for position bias in training labels

---

## Cold Start Handling

### New User Cold Start

| Stage | Interactions | Strategy |
|-------|-------------|---------|
| Anonymous | 0 | Popularity by geo (city/district) + top-rated restaurants |
| Registered (no interactions) | 0 | Demographic matching + onboarding quiz (top 3 cuisines, price preference, dietary) |
| Early interactions | 1–10 | Content-based using stated cuisine prefs + onboarding signals |
| Blending period | 10–30 | Linear blend: CF weight ramps 0→1 as interactions increase |
| Full personalization | >30 | Full CF + ranking model |

**Transition threshold**: cold → warm at **10 interactions**, full personalization at **30 interactions**

### New Restaurant Cold Start

| Approach | Description |
|----------|-------------|
| **Content similarity** | Use text/image embeddings to find similar restaurants and proxy their interaction scores |
| **Category injection** | Inject new restaurant into results for users with matching cuisine preferences |
| **Exploration slots** | 5–10% of result slots reserved for new restaurant exploration |
| **Metadata priors** | Use rating_prior = 3.5 until ≥10 reviews accumulated |

---

## Pipeline Architecture

```mermaid
flowchart LR
    Request["User Request"] --> ParallelRetrieval

    subgraph ParallelRetrieval["Stage 1: Candidate Generation (parallel)"]
        CF["Collaborative Filtering\n(Two-Tower ANN, ALS)"]
        CB["Content-Based\n(Text/Image ANN)"]
        Geo["Geo/Location\n(Elasticsearch)"]
        Pop["Popularity/Trending\n(Redis)"]
        Cuisine["Cuisine Match\n(PostgreSQL)"]
        KG["Knowledge Graph\n(GNN)"]
    end

    ParallelRetrieval --> Merge["Merge & Deduplicate\n500-2000 candidates"]
    Merge --> FeatureFetch["Batch Feature Fetch\n(Redis Feature Store)"]

    subgraph Ranking["Stage 2: Scoring & Ranking"]
        FeatureFetch --> FeatureEng["Feature Engineering\n(user × restaurant × context × cross)"]
        FeatureEng --> Models["LightGBM / DeepFM / DIN\nMulti-objective scoring"]
        Models --> TopN["Top 50-200"]
    end

    subgraph Reranking["Stage 3: Re-ranking & Business Logic"]
        TopN --> MMR["MMR Diversity"]
        MMR --> Rules["Business Rules\n(filters, boosts, fairness)"]
        Rules --> Final["Final Top 10-50"]
    end

    Final --> Response["API Response"]
```
