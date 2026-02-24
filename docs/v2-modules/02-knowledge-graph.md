# Module 02 — Knowledge Graph (CRKG)

## Table of Contents
1. [CRKG Design](#crkg-design)
2. [Node Types](#node-types)
3. [Edge Types](#edge-types)
4. [CRKG Structure Diagram](#crkg-structure-diagram)
5. [FalkorDB Configuration](#falkordb-configuration)
6. [Common Cypher Query Patterns](#common-cypher-query-patterns)
7. [Graph Evolution](#graph-evolution)

---

## CRKG Design

The **Culinary Recipe Knowledge Graph (CRKG)** is the central knowledge representation of the system. It encodes rich semantic relationships between users, dishes, ingredients, nutritional properties, and restaurants, enabling both offline GNN training and real-time Graph-RAG retrieval.

### Design Principles

- **Schema-first**: Node labels and relationship types are predefined and enforced by the data pipeline.
- **Property-rich edges**: Edges carry metadata (timestamp, score, confidence) to support temporal and probabilistic reasoning.
- **Embedding co-location**: User and recipe embedding vectors (128d) are stored directly on their respective nodes, enabling fast ANN lookups without a separate vector store.
- **Idempotent writes**: All pipeline writes use `MERGE`; no duplicates can enter the graph.

---

## Node Types

### User

| Property | Type | Description |
|---|---|---|
| `user_id` | String (UUID) | Unique identifier |
| `name` | String | Display name |
| `age` | Integer | Age in years |
| `gender` | String | Gender identity |
| `health_conditions` | String[] | e.g. `["hypertension", "diabetes"]` |
| `dietary_restrictions` | String[] | e.g. `["vegetarian", "halal"]` |
| `preference_embedding` | Float[128] | GNN-computed user embedding |
| `segment` | String | Behavioural segment (e.g. `health_conscious`) |
| `last_active` | DateTime | Last interaction timestamp |

### Recipe

| Property | Type | Description |
|---|---|---|
| `recipe_id` | String (UUID) | Unique identifier |
| `name` | String | Recipe name |
| `description` | String | Short description |
| `preparation_time` | Integer | Minutes |
| `cuisine_type` | String | e.g. `Vietnamese` |
| `price` | Float | Price in local currency |
| `image_url` | String | URL to photo |
| `recipe_embedding` | Float[128] | GNN-computed recipe embedding |
| `nds_score` | Float | Nutrient Density Score (0–100) |
| `popularity_score` | Float | Normalised order frequency (0–1) |

### Ingredient

| Property | Type | Description |
|---|---|---|
| `ingredient_id` | String (UUID) | Unique identifier |
| `name` | String | Ingredient name |
| `category` | String | e.g. `protein`, `vegetable`, `spice` |
| `allergen_flags` | String[] | e.g. `["gluten", "shellfish"]` |
| `calories_per_100g` | Float | Caloric content |

### NutritionTag

| Property | Type | Description |
|---|---|---|
| `tag_id` | String | Unique identifier |
| `name` | String | e.g. `Low_Sodium`, `Heart_Healthy` |
| `description` | String | Human-readable tag definition |
| `category` | String | `health`, `dietary`, `fitness` |

### Restaurant

| Property | Type | Description |
|---|---|---|
| `restaurant_id` | String (UUID) | Unique identifier |
| `name` | String | Restaurant name |
| `address` | String | Full address |
| `lat` | Float | Latitude |
| `lng` | Float | Longitude |
| `operating_hours` | Map | `{ "mon": "08:00-22:00", … }` |
| `price_tier` | Integer | 1 (budget) – 4 (fine dining) |

### Cuisine

| Property | Type | Description |
|---|---|---|
| `cuisine_id` | String | Unique identifier |
| `name` | String | e.g. `Vietnamese`, `Japanese`, `Italian` |

### DietaryRestriction

| Property | Type | Description |
|---|---|---|
| `restriction_id` | String | Unique identifier |
| `name` | String | e.g. `Vegan`, `Kosher`, `Gluten_Free` |
| `description` | String | Clinical or cultural definition |

---

## Edge Types

### ORDERED (User → Recipe)

| Property | Type | Description |
|---|---|---|
| `timestamp` | DateTime | When the order was placed |
| `rating` | Integer | 1–5 star rating |
| `review_text` | String | Optional text review |

### LIKES (User → Recipe)

| Property | Type | Description |
|---|---|---|
| `source` | String | `explicit` (rating ≥ 4) or `implicit` (behaviour) |
| `created_at` | DateTime | When the edge was created |

### CONTAINS (Recipe → Ingredient)

| Property | Type | Description |
|---|---|---|
| `quantity` | Float | Amount used |
| `unit` | String | e.g. `g`, `ml`, `piece` |

### HAS_TAG (Recipe → NutritionTag)

| Property | Type | Description |
|---|---|---|
| `confidence_score` | Float | LLM extraction confidence (0–1) |
| `assigned_at` | DateTime | When the tag was assigned |

### SERVED_AT (Recipe → Restaurant)

| Property | Type | Description |
|---|---|---|
| `price` | Float | Menu price at this restaurant |
| `availability` | Boolean | Currently on menu |

### BELONGS_TO (Recipe → Cuisine)

No additional properties.

### ALLERGIC_TO (User → Ingredient)

| Property | Type | Description |
|---|---|---|
| `severity` | String | `mild`, `moderate`, `severe` |
| `confirmed_at` | DateTime | When allergy was recorded |

### RECOMMENDED_FOR (Recipe → User)

Written by the GNN training pipeline.

| Property | Type | Description |
|---|---|---|
| `preference_score` | Float | GNN preference prediction (0–1) |
| `health_score` | Float | NDS-based health compatibility (0–1) |
| `combined_score` | Float | α × preference + (1-α) × health |
| `model_version` | String | GNN checkpoint that generated this |
| `generated_at` | DateTime | Timestamp of GNN batch run |

### SUITABLE_FOR (Recipe → DietaryRestriction)

| Property | Type | Description |
|---|---|---|
| `confidence_score` | Float | LLM confidence |

---

## CRKG Structure Diagram

```mermaid
erDiagram
    USER {
        string user_id PK
        string name
        int age
        string[] health_conditions
        string[] dietary_restrictions
        float[] preference_embedding
    }

    RECIPE {
        string recipe_id PK
        string name
        float nds_score
        float popularity_score
        float[] recipe_embedding
    }

    INGREDIENT {
        string ingredient_id PK
        string name
        string[] allergen_flags
        float calories_per_100g
    }

    NUTRITION_TAG {
        string tag_id PK
        string name
        string category
    }

    RESTAURANT {
        string restaurant_id PK
        string name
        float lat
        float lng
        int price_tier
    }

    CUISINE {
        string cuisine_id PK
        string name
    }

    DIETARY_RESTRICTION {
        string restriction_id PK
        string name
    }

    USER ||--o{ RECIPE : "ORDERED"
    USER ||--o{ RECIPE : "LIKES"
    USER ||--o{ INGREDIENT : "ALLERGIC_TO"
    RECIPE ||--o{ INGREDIENT : "CONTAINS"
    RECIPE ||--o{ NUTRITION_TAG : "HAS_TAG"
    RECIPE ||--o{ RESTAURANT : "SERVED_AT"
    RECIPE ||--o{ CUISINE : "BELONGS_TO"
    RECIPE ||--o{ DIETARY_RESTRICTION : "SUITABLE_FOR"
    RECIPE ||--o{ USER : "RECOMMENDED_FOR"
```

---

## FalkorDB Configuration

### Memory Planning & Sizing

| Entity | Estimated Count | Avg Node Size | Total |
|---|---|---|---|
| Users | 100 000 | 1 KB (incl. 128d embedding) | ~100 MB |
| Recipes | 50 000 | 1.2 KB (incl. 128d embedding) | ~60 MB |
| Ingredients | 5 000 | 300 B | ~1.5 MB |
| NutritionTags | 50 | 200 B | ~10 KB |
| Restaurants | 2 000 | 400 B | ~800 KB |
| Edges (all types) | 10 000 000 | 100 B | ~1 GB |
| **Total** | | | **~1.2 GB** |

**Recommended**: 4 GB RAM for FalkorDB container (2× headroom for query working sets).

### Docker Configuration

```yaml
services:
  falkordb:
    image: falkordb/falkordb:latest
    command: >
      redis-server
      --save 3600 1
      --appendonly yes
      --appendfsync everysec
      --maxmemory 3gb
      --maxmemory-policy noeviction
    ports:
      - "6379:6379"
    volumes:
      - falkordb_data:/data
    restart: unless-stopped
```

### Index Strategy

```cypher
-- Node label indexes
CREATE INDEX FOR (u:User) ON (u.user_id);
CREATE INDEX FOR (r:Recipe) ON (r.recipe_id);
CREATE INDEX FOR (r:Recipe) ON (r.cuisine_type);
CREATE INDEX FOR (r:Recipe) ON (r.nds_score);
CREATE INDEX FOR (i:Ingredient) ON (i.name);
CREATE INDEX FOR (t:NutritionTag) ON (t.name);
CREATE INDEX FOR (rs:Restaurant) ON (rs.restaurant_id);

-- Full-text index for recipe search
CALL db.idx.fulltext.createNodeIndex("RecipeSearch", "Recipe", "name", "description");
```

---

## Common Cypher Query Patterns

### 1. Find Recipes Suitable for a Health Condition

```cypher
// Find Low_Sodium recipes for a user with hypertension
MATCH (t:NutritionTag)
WHERE t.name IN ["Low_Sodium", "Heart_Healthy"]
MATCH (r:Recipe)-[ht:HAS_TAG]->(t)
WHERE ht.confidence_score >= 0.8
  AND NOT EXISTS {
    MATCH (u:User {user_id: $user_id})-[:ALLERGIC_TO]->(i:Ingredient)
          <-[:CONTAINS]-(r)
  }
RETURN r.recipe_id, r.name, r.nds_score,
       collect(t.name) AS health_tags
ORDER BY r.nds_score DESC
LIMIT 10
```

### 2. Find Similar Recipes by Ingredient Overlap

```cypher
// Find recipes sharing at least 3 ingredients with a target recipe
MATCH (ref:Recipe {recipe_id: $recipe_id})-[:CONTAINS]->(i:Ingredient)
WITH ref, collect(i) AS ref_ingredients

MATCH (candidate:Recipe)-[:CONTAINS]->(i:Ingredient)
WHERE candidate.recipe_id <> $recipe_id
  AND i IN ref_ingredients
WITH candidate, count(i) AS overlap_count
WHERE overlap_count >= 3
RETURN candidate.recipe_id, candidate.name, overlap_count
ORDER BY overlap_count DESC
LIMIT 10
```

### 3. Find User Taste Profile from Order History

```cypher
// Aggregate a user's top cuisines and favourite tags from order history
MATCH (u:User {user_id: $user_id})-[:ORDERED]->(r:Recipe)
OPTIONAL MATCH (r)-[:BELONGS_TO]->(c:Cuisine)
OPTIONAL MATCH (r)-[ht:HAS_TAG]->(t:NutritionTag)
WHERE ht.confidence_score >= 0.7
RETURN
  collect(DISTINCT c.name)  AS top_cuisines,
  collect(DISTINCT t.name)  AS preferred_tags,
  count(r)                  AS total_orders,
  avg(r.nds_score)          AS avg_health_score
```

### 4. Find Top-K Candidates for a User (GNN Results)

```cypher
// Retrieve pre-computed GNN recommendations
MATCH (r:Recipe)-[rec:RECOMMENDED_FOR]->(u:User {user_id: $user_id})
WHERE NOT EXISTS {
  MATCH (u)-[:ALLERGIC_TO]->(i:Ingredient)<-[:CONTAINS]-(r)
}
RETURN r.recipe_id, r.name, r.nds_score,
       rec.preference_score, rec.health_score, rec.combined_score
ORDER BY rec.combined_score DESC
LIMIT $k
```

---

## Performance Tuning

| Optimisation | Setting |
|---|---|
| Eager result materialisation | Use `WITH` clauses to limit cardinality mid-query |
| Avoid Cartesian products | Always anchor queries on indexed properties |
| Profile slow queries | `PROFILE MATCH …` to inspect execution plan |
| Use parameters | Never interpolate user input directly into Cypher |
| Limit subgraph depth | Use `MATCH path = (n)-[*1..2]->(m)` with explicit depth bounds |

---

## Backup & Persistence Strategy

FalkorDB inherits Redis persistence mechanisms:

| Mode | Configuration | Recovery Point |
|---|---|---|
| **RDB snapshot** | `save 3600 1` (hourly) | Up to 1 hour of data loss |
| **AOF (Append-Only File)** | `appendonly yes`, `appendfsync everysec` | ≤ 1 second of data loss |
| **Recommended** | Both RDB + AOF | < 1 second loss, fast restart via RDB |

Snapshots are copied to an S3-compatible object store every hour via a sidecar container.

---

## Graph Evolution

### How New Data Gets Added

All new data enters FalkorDB exclusively through the **CocoIndex data pipeline** (Flow 1). Direct writes to FalkorDB bypassing the pipeline are prohibited in production to maintain data integrity.

### Graph Versioning Strategy

Each `RECOMMENDED_FOR` edge carries a `model_version` property (e.g. `"gcn-v3.2-20240901"`). When a new GNN model is deployed, old edges are **not deleted immediately** — a grace period of 24 h allows rollback before the old edges are pruned.

### Schema Migration Approach

Since FalkorDB is schema-optional, "migrations" are additive:
1. New properties are added to nodes/edges by the pipeline without breaking existing queries.
2. Renamed labels require a migration script that duplicates data under the new label and updates all queries.
3. Breaking schema changes are coordinated via a feature flag: the pipeline writes to both old and new labels during the transition window.
