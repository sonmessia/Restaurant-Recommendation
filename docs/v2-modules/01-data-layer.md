# Module 01 — Data Layer

## Table of Contents
1. [PostgreSQL — Raw Data Store](#postgresql--raw-data-store)
2. [CocoIndex Data Pipeline](#cocoindex-data-pipeline)
3. [Data Quality](#data-quality)

---

## PostgreSQL — Raw Data Store

PostgreSQL serves as the **operational source of truth** for all raw data before it is transformed into the Culinary Recipe Knowledge Graph (CRKG).

### Table Schemas

```sql
-- Restaurants
CREATE TABLE restaurants (
    restaurant_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name            VARCHAR(255) NOT NULL,
    address         TEXT,
    lat             DECIMAL(10, 7),
    lng             DECIMAL(10, 7),
    operating_hours JSONB,           -- {"mon": "08:00-22:00", ...}
    price_tier      SMALLINT CHECK (price_tier BETWEEN 1 AND 4),
    created_at      TIMESTAMPTZ DEFAULT now(),
    updated_at      TIMESTAMPTZ DEFAULT now()
);

-- Ingredients
CREATE TABLE ingredients (
    ingredient_id     UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name              VARCHAR(255) NOT NULL UNIQUE,
    category          VARCHAR(100),  -- e.g. "vegetable", "protein", "spice"
    allergen_flags    TEXT[],        -- e.g. {"gluten", "nuts", "shellfish"}
    calories_per_100g DECIMAL(7, 2),
    created_at        TIMESTAMPTZ DEFAULT now()
);

-- Recipes
CREATE TABLE recipes (
    recipe_id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    restaurant_id      UUID REFERENCES restaurants(restaurant_id),
    name               VARCHAR(255) NOT NULL,
    description        TEXT,
    preparation_time   SMALLINT,       -- minutes
    cuisine_type       VARCHAR(100),
    price              DECIMAL(10, 2),
    image_url          TEXT,
    raw_ingredient_text TEXT,          -- unstructured text for LLM extraction
    nds_score          DECIMAL(5, 2),  -- populated by CocoIndex pipeline
    popularity_score   DECIMAL(5, 4),  -- computed from order frequency
    created_at         TIMESTAMPTZ DEFAULT now(),
    updated_at         TIMESTAMPTZ DEFAULT now()
);

-- Recipe–Ingredient join
CREATE TABLE recipe_ingredients (
    recipe_id     UUID REFERENCES recipes(recipe_id),
    ingredient_id UUID REFERENCES ingredients(ingredient_id),
    quantity      DECIMAL(8, 2),
    unit          VARCHAR(50),
    PRIMARY KEY (recipe_id, ingredient_id)
);

-- Users
CREATE TABLE users (
    user_id               UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    name                  VARCHAR(255),
    age                   SMALLINT,
    gender                VARCHAR(20),
    health_conditions     TEXT[],  -- e.g. {"hypertension", "diabetes"}
    dietary_restrictions  TEXT[],  -- e.g. {"vegetarian", "halal"}
    favourite_cuisines    TEXT[],
    spice_tolerance       SMALLINT CHECK (spice_tolerance BETWEEN 1 AND 5),
    created_at            TIMESTAMPTZ DEFAULT now(),
    updated_at            TIMESTAMPTZ DEFAULT now()
);

-- Orders
CREATE TABLE orders (
    order_id    UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id     UUID REFERENCES users(user_id),
    recipe_id   UUID REFERENCES recipes(recipe_id),
    ordered_at  TIMESTAMPTZ DEFAULT now(),
    rating      SMALLINT CHECK (rating BETWEEN 1 AND 5),
    review_text TEXT
);

-- Reviews (detailed)
CREATE TABLE reviews (
    review_id   UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID REFERENCES orders(order_id),
    user_id     UUID REFERENCES users(user_id),
    recipe_id   UUID REFERENCES recipes(recipe_id),
    rating      SMALLINT CHECK (rating BETWEEN 1 AND 5),
    review_text TEXT,
    reviewed_at TIMESTAMPTZ DEFAULT now()
);
```

### CDC (Change Data Capture) Setup

CocoIndex integrates with PostgreSQL via **Debezium** and logical replication.

**Step 1 — Enable logical replication in `postgresql.conf`:**

```ini
wal_level = logical
max_replication_slots = 5
max_wal_senders = 5
```

**Step 2 — Create replication slot:**

```sql
SELECT pg_create_logical_replication_slot('cocoindex_slot', 'pgoutput');
```

**Step 3 — Debezium connector configuration:**

```json
{
  "name": "restaurant-postgres-connector",
  "config": {
    "connector.class": "io.debezium.connector.postgresql.PostgresConnector",
    "database.hostname": "postgres",
    "database.port": "5432",
    "database.user": "replicator",
    "database.password": "${PG_REPLICATOR_PASSWORD}",
    "database.dbname": "restaurant_db",
    "slot.name": "cocoindex_slot",
    "publication.name": "cocoindex_publication",
    "table.include.list": "public.recipes,public.users,public.orders,public.ingredients,public.reviews",
    "topic.prefix": "restaurant",
    "transforms": "unwrap",
    "transforms.unwrap.type": "io.debezium.transforms.ExtractNewRecordState"
  }
}
```

---

## CocoIndex Data Pipeline

### Pipeline Overview

```
PostgreSQL CDC events
        │
        ▼
  [Source Connector]  ─── reads change stream
        │
        ▼
  [Event Classifier]  ─── recipe | user | ingredient | order
        │
        ├─── recipe/ingredient ──▶ [LLM Extractor] ──▶ [NDS Calculator]
        │                                │
        │                                ▼
        │                          [Triplet Generator]
        │
        └─── user/order ──────────▶ [Triplet Generator]
                                         │
                                         ▼
                                  [FalkorDB Writer]
                                  (MERGE nodes + edges)
```

### Pipeline Configuration (YAML)

```yaml
pipeline:
  name: restaurant-data-pipeline
  version: "1.0"

source:
  type: debezium_kafka
  bootstrap_servers: kafka:9092
  topics:
    - restaurant.public.recipes
    - restaurant.public.users
    - restaurant.public.orders
    - restaurant.public.ingredients
  consumer_group: cocoindex-pipeline

steps:
  - name: classify_event
    type: router
    routes:
      - match: "topic ENDS_WITH '.recipes' OR topic ENDS_WITH '.ingredients'"
        next: llm_extractor
      - match: "topic ENDS_WITH '.users'"
        next: user_triplet_generator
      - match: "topic ENDS_WITH '.orders'"
        next: order_triplet_generator

  - name: llm_extractor
    type: llm_transform
    model: gpt-4o-mini          # cheaper model sufficient for extraction
    prompt_template: prompts/nutrition_extraction.jinja2
    output_schema: NutritionExtractionResult
    retry:
      max_attempts: 3
      backoff_seconds: [2, 5, 10]
    fallback: rule_based_extractor

  - name: nds_calculator
    type: python_transform
    module: pipeline.nds
    function: compute_nds_score

  - name: recipe_triplet_generator
    type: python_transform
    module: pipeline.triplets
    function: recipe_to_triplets

  - name: user_triplet_generator
    type: python_transform
    module: pipeline.triplets
    function: user_to_triplets

  - name: order_triplet_generator
    type: python_transform
    module: pipeline.triplets
    function: order_to_triplets

  - name: falkordb_writer
    type: graph_sink
    database: falkordb
    host: falkordb
    port: 6379
    graph_name: crkg
    write_mode: merge          # MERGE, not CREATE, to prevent duplicates

sink:
  dead_letter_queue:
    type: redis_stream
    key: dlq:pipeline
    max_retry: 5

scheduling:
  incremental: true            # process only changed records
  batch_size: 500
  flush_interval_seconds: 30
```

### Transformation Steps

#### Step 1 — LLM Nutrition Extraction

**Input:** Raw recipe text from `recipes.raw_ingredient_text`

**Prompt template (`prompts/nutrition_extraction.jinja2`):**

```
Extract structured nutrition information from this recipe text.
Return ONLY valid JSON matching the schema below. Do not add any explanation.

Recipe: {{ raw_ingredient_text }}

JSON Schema:
{
  "ingredients": [{"name": str, "quantity": float, "unit": str}],
  "estimated_nutrition_per_serving": {
    "calories": float, "protein_g": float, "fat_g": float,
    "carbohydrates_g": float, "sodium_mg": float, "fiber_g": float
  },
  "health_tags": [{"tag": str, "confidence": float}]
}
```

**Output:**

```json
{
  "ingredients": [
    {"name": "Tomato", "quantity": 100.0, "unit": "g"},
    {"name": "Tamarind", "quantity": 20.0, "unit": "g"}
  ],
  "estimated_nutrition_per_serving": {
    "calories": 120.5, "protein_g": 8.2, "fat_g": 2.1,
    "carbohydrates_g": 15.0, "sodium_mg": 180.0, "fiber_g": 3.5
  },
  "health_tags": [
    {"tag": "Low_Sodium", "confidence": 0.92},
    {"tag": "Heart_Healthy", "confidence": 0.85}
  ]
}
```

#### Step 2 — NDS Score Calculation

The Nutrient Density Score (NDS) formula (0–100):

```
NDS = 100 × (
  w_protein × normalize(protein_g, 0, 50) +
  w_fiber   × normalize(fiber_g, 0, 10)  +
  w_vit     × normalize(vitamins_score, 0, 1)
) − penalty_sodium × max(0, sodium_mg − 600) / 100
  − penalty_fat    × max(0, saturated_fat_g − 10) / 5

where weights: w_protein=0.4, w_fiber=0.3, w_vit=0.3
```

#### Step 3 — Triplet Generation

Each processed record is converted to a list of `(subject_node, edge_type, object_node, properties)` tuples that map directly to FalkorDB `MERGE` statements.

### Scheduling & Incremental Sync

| Mode | Trigger | Scope |
|---|---|---|
| **Incremental** (default) | CDC event arrives | Single changed record |
| **Micro-batch** | Every 30 s | Up to 500 events buffered |
| **Full resync** | Manual / weekly maintenance | All records |

### Error Handling & Dead Letter Queue

```mermaid
flowchart LR
    EVT[Incoming Event] --> PROC[Pipeline Processor]
    PROC -->|Success| FDB[(FalkorDB)]
    PROC -->|Error| RETRY[Retry Queue\nmax 3×]
    RETRY -->|Still failing| DLQ[Dead-Letter Queue\nRedis Stream]
    DLQ -->|Inspect| OPS[Operations Team]
    OPS -->|Fix & replay| PROC
```

---

## Data Quality

### Validation Rules

| Field | Rule |
|---|---|
| `recipe.name` | Not null, length 3–255 |
| `nutrition.calories` | Positive float, < 5 000 |
| `nutrition.sodium_mg` | Non-negative, < 10 000 |
| `health_tags[].confidence` | Float 0.0–1.0 |
| `user.age` | Integer 1–120 |
| `order.rating` | Integer 1–5 or null |
| Coordinates | lat ∈ [-90, 90], lng ∈ [-180, 180] |

Any record failing validation is rejected at the pipeline boundary and sent to the dead-letter queue with the validation error attached.

### Deduplication Strategy

- **PostgreSQL level**: natural keys (`restaurant.name + address`, `ingredient.name`) enforced with `UNIQUE` constraints.
- **FalkorDB level**: all writes use `MERGE` (not `CREATE`), so re-processing the same CDC event is idempotent.
- **Order deduplication**: `order_id` UUID is the idempotency key; the same UUID is never written twice.

### Data Freshness SLA

| Data Type | Max Lag from DB Write to CRKG |
|---|---|
| New recipe / ingredient | < 5 minutes |
| User profile update | < 2 minutes |
| New order / rating | < 1 minute |
| GNN Top-K recommendations | Refreshed nightly (≤ 24 h) |
