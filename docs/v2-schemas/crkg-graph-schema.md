# CRKG Graph Schema

## Table of Contents
1. [Overview](#overview)
2. [Node Definitions](#node-definitions)
3. [Edge Definitions](#edge-definitions)
4. [Entity-Relationship Diagram](#entity-relationship-diagram)
5. [Example Cypher Queries](#example-cypher-queries)

---

## Overview

The **Culinary Recipe Knowledge Graph (CRKG)** is stored in FalkorDB and serves as the single source of truth for semantic knowledge about users, recipes, ingredients, nutrition, and restaurants.

All schemas below are enforced at the data pipeline (CocoIndex) level. FalkorDB itself is schema-optional, so the pipeline is responsible for validation before writing.

---

## Node Definitions

### User

```yaml
label: User
properties:
  user_id:              { type: String, required: true, unique: true, indexed: true }
  name:                 { type: String, required: true }
  age:                  { type: Integer, min: 1, max: 120 }
  gender:               { type: String, enum: [male, female, non_binary, prefer_not_to_say] }
  health_conditions:    { type: List<String>, default: [] }
  dietary_restrictions: { type: List<String>, default: [] }
  favourite_cuisines:   { type: List<String>, default: [] }
  spice_tolerance:      { type: Integer, min: 1, max: 5, default: 3 }
  preference_embedding: { type: List<Float>, length: 128, nullable: true }
  segment:              { type: String, nullable: true }
  last_active:          { type: DateTime }
  created_at:           { type: DateTime }
```

### Recipe

```yaml
label: Recipe
properties:
  recipe_id:          { type: String, required: true, unique: true, indexed: true }
  name:               { type: String, required: true, fulltext_indexed: true }
  description:        { type: String, fulltext_indexed: true }
  preparation_time:   { type: Integer }
  cuisine_type:       { type: String, indexed: true }
  price:              { type: Float }
  image_url:          { type: String }
  recipe_embedding:   { type: List<Float>, length: 128, nullable: true }
  nds_score:          { type: Float, min: 0, max: 100, indexed: true }
  popularity_score:   { type: Float, min: 0, max: 1, indexed: true }
  created_at:         { type: DateTime }
  updated_at:         { type: DateTime }
```

### Ingredient

```yaml
label: Ingredient
properties:
  ingredient_id:     { type: String, required: true, unique: true, indexed: true }
  name:              { type: String, required: true, unique: true, indexed: true }
  category:          { type: String, enum: [protein, vegetable, fruit, grain, dairy, spice, fat, other] }
  allergen_flags:    { type: List<String>, default: [] }
  calories_per_100g: { type: Float, min: 0 }
  created_at:        { type: DateTime }
```

### NutritionTag

```yaml
label: NutritionTag
properties:
  tag_id:      { type: String, required: true, unique: true, indexed: true }
  name:        { type: String, required: true, unique: true, indexed: true }
  description: { type: String }
  category:    { type: String, enum: [health, dietary, fitness] }
```

### Restaurant

```yaml
label: Restaurant
properties:
  restaurant_id:   { type: String, required: true, unique: true, indexed: true }
  name:            { type: String, required: true }
  address:         { type: String }
  lat:             { type: Float, min: -90, max: 90 }
  lng:             { type: Float, min: -180, max: 180 }
  operating_hours: { type: Map }
  price_tier:      { type: Integer, min: 1, max: 4 }
  created_at:      { type: DateTime }
```

### Cuisine

```yaml
label: Cuisine
properties:
  cuisine_id: { type: String, required: true, unique: true, indexed: true }
  name:       { type: String, required: true, unique: true, indexed: true }
```

### DietaryRestriction

```yaml
label: DietaryRestriction
properties:
  restriction_id: { type: String, required: true, unique: true, indexed: true }
  name:           { type: String, required: true, unique: true, indexed: true }
  description:    { type: String }
```

---

## Edge Definitions

### ORDERED (User → Recipe)

```yaml
type: ORDERED
from: User
to: Recipe
properties:
  timestamp:   { type: DateTime, required: true, indexed: true }
  rating:      { type: Integer, min: 1, max: 5, nullable: true }
  review_text: { type: String, nullable: true }
```

### LIKES (User → Recipe)

```yaml
type: LIKES
from: User
to: Recipe
properties:
  source:     { type: String, enum: [explicit, implicit], required: true }
  created_at: { type: DateTime, required: true }
```

### CONTAINS (Recipe → Ingredient)

```yaml
type: CONTAINS
from: Recipe
to: Ingredient
properties:
  quantity: { type: Float, required: true }
  unit:     { type: String, required: true }
```

### HAS_TAG (Recipe → NutritionTag)

```yaml
type: HAS_TAG
from: Recipe
to: NutritionTag
properties:
  confidence_score: { type: Float, min: 0, max: 1, required: true }
  assigned_at:      { type: DateTime, required: true }
```

### SERVED_AT (Recipe → Restaurant)

```yaml
type: SERVED_AT
from: Recipe
to: Restaurant
properties:
  price:        { type: Float }
  availability: { type: Boolean, default: true }
```

### BELONGS_TO (Recipe → Cuisine)

```yaml
type: BELONGS_TO
from: Recipe
to: Cuisine
properties: {}
```

### ALLERGIC_TO (User → Ingredient)

```yaml
type: ALLERGIC_TO
from: User
to: Ingredient
properties:
  severity:     { type: String, enum: [mild, moderate, severe], required: true }
  confirmed_at: { type: DateTime }
```

### RECOMMENDED_FOR (Recipe → User)

```yaml
type: RECOMMENDED_FOR
from: Recipe
to: User
properties:
  preference_score: { type: Float, min: 0, max: 1, required: true }
  health_score:     { type: Float, min: 0, max: 1, required: true }
  combined_score:   { type: Float, min: 0, max: 1, required: true, indexed: true }
  model_version:    { type: String, required: true }
  generated_at:     { type: DateTime, required: true }
```

### SUITABLE_FOR (Recipe → DietaryRestriction)

```yaml
type: SUITABLE_FOR
from: Recipe
to: DietaryRestriction
properties:
  confidence_score: { type: Float, min: 0, max: 1, required: true }
```

---

## Entity-Relationship Diagram

```mermaid
erDiagram
    USER {
        string user_id PK
        string name
        int age
        string[] health_conditions
        string[] dietary_restrictions
        float[] preference_embedding
        string segment
    }
    RECIPE {
        string recipe_id PK
        string name
        string description
        string cuisine_type
        float nds_score
        float popularity_score
        float[] recipe_embedding
    }
    INGREDIENT {
        string ingredient_id PK
        string name
        string category
        string[] allergen_flags
        float calories_per_100g
    }
    NUTRITION_TAG {
        string tag_id PK
        string name
        string category
        string description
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

    USER }o--o{ RECIPE : "ORDERED (timestamp, rating)"
    USER }o--o{ RECIPE : "LIKES (source)"
    USER }o--o{ INGREDIENT : "ALLERGIC_TO (severity)"
    RECIPE }o--o{ USER : "RECOMMENDED_FOR (scores, model_version)"
    RECIPE }o--o{ INGREDIENT : "CONTAINS (quantity, unit)"
    RECIPE }o--o{ NUTRITION_TAG : "HAS_TAG (confidence_score)"
    RECIPE }o--o{ RESTAURANT : "SERVED_AT (price, availability)"
    RECIPE }o--o{ CUISINE : "BELONGS_TO"
    RECIPE }o--o{ DIETARY_RESTRICTION : "SUITABLE_FOR (confidence_score)"
```

---

## Example Cypher Queries

### Create a User Node

```cypher
MERGE (u:User {user_id: $user_id})
SET u.name                 = $name,
    u.age                  = $age,
    u.health_conditions    = $health_conditions,
    u.dietary_restrictions = $dietary_restrictions,
    u.created_at           = $created_at
```

### Create a Recipe with Tags

```cypher
MERGE (r:Recipe {recipe_id: $recipe_id})
SET r.name             = $name,
    r.cuisine_type     = $cuisine_type,
    r.nds_score        = $nds_score,
    r.popularity_score = 0.0,
    r.updated_at       = $updated_at

WITH r
UNWIND $tags AS tag
MERGE (t:NutritionTag {name: tag.name})
SET t.category = tag.category
MERGE (r)-[ht:HAS_TAG]->(t)
SET ht.confidence_score = tag.confidence,
    ht.assigned_at      = $updated_at
```

### Find Top-K Healthy Recipes for a User

```cypher
MATCH (u:User {user_id: $user_id})
MATCH (r:Recipe)-[rec:RECOMMENDED_FOR]->(u)
WHERE NOT EXISTS {
    MATCH (u)-[:ALLERGIC_TO]->(i:Ingredient)<-[:CONTAINS]-(r)
}
MATCH (r)-[ht:HAS_TAG]->(t:NutritionTag)
WHERE ht.confidence_score >= 0.8
RETURN r.recipe_id, r.name, r.nds_score,
       rec.combined_score,
       collect(t.name) AS tags
ORDER BY rec.combined_score DESC
LIMIT $k
```

### Find Recipes Suitable for Multiple Dietary Restrictions

```cypher
MATCH (r:Recipe)
WHERE ALL(restriction IN $restrictions WHERE
    EXISTS {
        MATCH (r)-[:SUITABLE_FOR]->(d:DietaryRestriction)
        WHERE d.name = restriction
    }
)
RETURN r.recipe_id, r.name
ORDER BY r.popularity_score DESC
LIMIT 20
```

### Get Full Recipe Subgraph (2-hop)

```cypher
MATCH (r:Recipe {recipe_id: $recipe_id})
OPTIONAL MATCH (r)-[:CONTAINS]->(i:Ingredient)
OPTIONAL MATCH (r)-[ht:HAS_TAG]->(t:NutritionTag)
OPTIONAL MATCH (r)-[:SERVED_AT]->(rs:Restaurant)
OPTIONAL MATCH (r)-[:BELONGS_TO]->(c:Cuisine)
RETURN r,
       collect(DISTINCT { ingredient: i, quantity: r_i.quantity }) AS ingredients,
       collect(DISTINCT { tag: t, confidence: ht.confidence_score }) AS tags,
       collect(DISTINCT rs) AS restaurants,
       c AS cuisine
```
