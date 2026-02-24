# Recipe Catalog Schema

## Table of Contents
1. [Overview](#overview)
2. [Recipe JSON Schema](#recipe-json-schema)
3. [Full Example](#full-example)
4. [Nutrition Facts Schema](#nutrition-facts-schema)
5. [NDS Calculation Formula](#nds-calculation-formula)
6. [Field Reference](#field-reference)

---

## Overview

The recipe catalog defines the canonical data structure for recipes stored in PostgreSQL and represented as nodes in the CRKG. Every field in this schema corresponds directly to either a property on the `Recipe` node in FalkorDB or a connected edge.

---

## Recipe JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "Recipe",
  "type": "object",
  "required": ["recipe_id", "name", "cuisine", "ingredients", "nutrition"],
  "properties": {
    "recipe_id":    { "type": "string", "format": "uuid" },
    "name":         { "type": "string", "minLength": 3, "maxLength": 255 },
    "description":  { "type": "string", "maxLength": 1000 },
    "cuisine":      { "type": "string" },
    "price":        { "type": "number", "minimum": 0 },
    "image_url":    { "type": "string", "format": "uri" },
    "video_url":    { "type": ["string", "null"], "format": "uri" },
    "preparation": {
      "type": "object",
      "properties": {
        "time_minutes": { "type": "integer", "minimum": 1 },
        "difficulty":   { "type": "string", "enum": ["easy", "medium", "hard"] },
        "serving_size": { "type": "integer", "minimum": 1 }
      }
    },
    "ingredients": {
      "type": "array",
      "items": {
        "type": "object",
        "required": ["name", "quantity", "unit"],
        "properties": {
          "ingredient_id": { "type": "string", "format": "uuid" },
          "name":          { "type": "string" },
          "quantity":      { "type": "number", "minimum": 0 },
          "unit":          { "type": "string" }
        }
      }
    },
    "nutrition": {
      "type": "object",
      "properties": {
        "serving_size_g":    { "type": "number" },
        "calories":          { "type": "number", "minimum": 0 },
        "protein_g":         { "type": "number", "minimum": 0 },
        "fat_g":             { "type": "number", "minimum": 0 },
        "saturated_fat_g":   { "type": "number", "minimum": 0 },
        "carbohydrates_g":   { "type": "number", "minimum": 0 },
        "sugar_g":           { "type": "number", "minimum": 0 },
        "fiber_g":           { "type": "number", "minimum": 0 },
        "sodium_mg":         { "type": "number", "minimum": 0 },
        "cholesterol_mg":    { "type": "number", "minimum": 0 },
        "vitamin_c_mg":      { "type": ["number", "null"] },
        "calcium_mg":        { "type": ["number", "null"] },
        "iron_mg":           { "type": ["number", "null"] },
        "nds_score":         { "type": "number", "minimum": 0, "maximum": 100 }
      }
    },
    "tags": {
      "type": "object",
      "properties": {
        "dietary": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": ["vegetarian", "vegan", "halal", "kosher", "gluten_free", "dairy_free", "nut_free"]
          }
        },
        "health": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "tag":        { "type": "string" },
              "confidence": { "type": "number", "minimum": 0, "maximum": 1 }
            }
          }
        }
      }
    },
    "availability": {
      "type": "array",
      "items": {
        "type": "object",
        "properties": {
          "restaurant_id":   { "type": "string", "format": "uuid" },
          "restaurant_name": { "type": "string" },
          "price":           { "type": "number" },
          "available":       { "type": "boolean" }
        }
      }
    },
    "created_at": { "type": "string", "format": "date-time" },
    "updated_at": { "type": "string", "format": "date-time" }
  }
}
```

---

## Full Example

```json
{
  "recipe_id": "550e8400-e29b-41d4-a716-446655440042",
  "name": "Canh Chua Ca",
  "description": "Classic Vietnamese sweet and sour fish soup with tomatoes, tamarind, and fresh herbs.",
  "cuisine": "Vietnamese",
  "price": 55000,
  "image_url": "https://cdn.example.com/recipes/canh-chua-ca.jpg",
  "video_url": null,
  "preparation": {
    "time_minutes": 30,
    "difficulty": "easy",
    "serving_size": 2
  },
  "ingredients": [
    { "ingredient_id": "...", "name": "Tomato",    "quantity": 100.0, "unit": "g" },
    { "ingredient_id": "...", "name": "Tamarind",  "quantity":  20.0, "unit": "g" },
    { "ingredient_id": "...", "name": "Catfish",   "quantity": 150.0, "unit": "g" },
    { "ingredient_id": "...", "name": "Pineapple", "quantity":  80.0, "unit": "g" },
    { "ingredient_id": "...", "name": "Beansprout","quantity":  50.0, "unit": "g" },
    { "ingredient_id": "...", "name": "Fish Sauce","quantity":  15.0, "unit": "ml" }
  ],
  "nutrition": {
    "serving_size_g":  350,
    "calories":        120.5,
    "protein_g":         8.2,
    "fat_g":             2.1,
    "saturated_fat_g":   0.5,
    "carbohydrates_g":  15.0,
    "sugar_g":           4.2,
    "fiber_g":           3.5,
    "sodium_mg":       180.0,
    "cholesterol_mg":   35.0,
    "vitamin_c_mg":     18.0,
    "calcium_mg":       42.0,
    "iron_mg":           1.8,
    "nds_score":        82.5
  },
  "tags": {
    "dietary": ["halal", "gluten_free"],
    "health": [
      { "tag": "Low_Sodium",    "confidence": 0.92 },
      { "tag": "Heart_Healthy", "confidence": 0.85 },
      { "tag": "High_Fiber",    "confidence": 0.78 }
    ]
  },
  "availability": [
    {
      "restaurant_id": "rst-001",
      "restaurant_name": "Nhà Hàng Sài Gòn",
      "price": 55000,
      "available": true
    }
  ],
  "created_at": "2024-01-15T08:00:00Z",
  "updated_at": "2024-09-01T10:30:00Z"
}
```

---

## Nutrition Facts Schema

| Field | Type | Unit | Description |
|---|---|---|---|
| `serving_size_g` | Float | grams | Weight of one serving |
| `calories` | Float | kcal | Total energy per serving |
| `protein_g` | Float | g | Protein content |
| `fat_g` | Float | g | Total fat |
| `saturated_fat_g` | Float | g | Saturated fat (subset of fat) |
| `carbohydrates_g` | Float | g | Total carbohydrates |
| `sugar_g` | Float | g | Total sugars (subset of carbs) |
| `fiber_g` | Float | g | Dietary fibre |
| `sodium_mg` | Float | mg | Sodium content |
| `cholesterol_mg` | Float | mg | Cholesterol |
| `vitamin_c_mg` | Float (nullable) | mg | Vitamin C |
| `calcium_mg` | Float (nullable) | mg | Calcium |
| `iron_mg` | Float (nullable) | mg | Iron |
| `nds_score` | Float | 0–100 | Computed Nutrient Density Score |

---

## NDS Calculation Formula

The **Nutrient Density Score (NDS)** measures how nutritionally dense a recipe is, rewarding beneficial nutrients and penalising excessive harmful ones.

```
NDS = 100 × (
    w_protein × normalize(protein_g,      0, 50) +
    w_fiber   × normalize(fiber_g,        0, 10) +
    w_vitC    × normalize(vitamin_c_mg,   0, 90)
  )
  − penalty_sodium × max(0, sodium_mg − 600) / 100
  − penalty_satfat × max(0, saturated_fat_g − 10) / 5

Weights:
  w_protein  = 0.40
  w_fiber    = 0.35
  w_vitC     = 0.25

Penalties:
  penalty_sodium  = 0.05 per 100 mg excess above 600 mg
  penalty_satfat  = 0.10 per g excess above 10 g

normalize(x, min, max) = min(1, max(0, (x − min) / (max − min)))
```

**Interpretation:**

| NDS Range | Label |
|---|---|
| 80–100 | Excellent nutritional density |
| 60–79 | Good |
| 40–59 | Average |
| 20–39 | Below average |
| 0–19 | Poor nutritional density |

---

## Field Reference

| Field | Source | Updated By |
|---|---|---|
| `recipe_id` | PostgreSQL | System (auto-generated) |
| `name`, `description` | PostgreSQL | Operator |
| `ingredients` | PostgreSQL | Operator + CocoIndex (LLM extraction) |
| `nutrition` | CocoIndex pipeline | Nightly LLM extraction |
| `nds_score` | CocoIndex pipeline | Computed after nutrition extraction |
| `tags.health` | CocoIndex pipeline | LLM + NDS calculator |
| `tags.dietary` | PostgreSQL | Operator |
| `recipe_embedding` | GNN training | Nightly GNN batch |
| `popularity_score` | Computed | Computed nightly from order count |
| `availability` | PostgreSQL `recipe_ingredients` join | Operator |
