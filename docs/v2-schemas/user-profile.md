# User Profile Schema

## Table of Contents
1. [Overview](#overview)
2. [User Profile JSON Schema](#user-profile-json-schema)
3. [Full Example](#full-example)
4. [Field Reference](#field-reference)
5. [User Segments](#user-segments)
6. [Health Priority Score](#health-priority-score)

---

## Overview

The user profile captures everything needed to personalise food recommendations: demographics, health conditions, dietary restrictions, taste preferences, and behavioural signals. Profiles are stored in PostgreSQL (as the operational source of truth) and mirrored as `User` nodes in the CRKG.

---

## User Profile JSON Schema

```json
{
  "$schema": "http://json-schema.org/draft-07/schema#",
  "title": "UserProfile",
  "type": "object",
  "required": ["user_id", "created_at"],
  "properties": {
    "user_id":   { "type": "string", "format": "uuid" },
    "name":      { "type": "string", "maxLength": 255 },

    "demographics": {
      "type": "object",
      "properties": {
        "age":      { "type": "integer", "minimum": 1, "maximum": 120 },
        "gender":   { "type": "string", "enum": ["male", "female", "non_binary", "prefer_not_to_say"] },
        "location": {
          "type": "object",
          "properties": {
            "city":    { "type": "string" },
            "country": { "type": "string" },
            "lat":     { "type": "number" },
            "lng":     { "type": "number" }
          }
        }
      }
    },

    "health": {
      "type": "object",
      "properties": {
        "conditions": {
          "type": "array",
          "items": {
            "type": "string",
            "enum": ["hypertension", "diabetes", "heart_disease", "kidney_disease",
                     "celiac_disease", "ibs", "gerd", "obesity", "none"]
          }
        },
        "allergies": {
          "type": "array",
          "items": {
            "type": "object",
            "required": ["ingredient_name", "severity"],
            "properties": {
              "ingredient_id":   { "type": "string" },
              "ingredient_name": { "type": "string" },
              "severity":        { "type": "string", "enum": ["mild", "moderate", "severe"] }
            }
          }
        }
      }
    },

    "dietary_restrictions": {
      "type": "array",
      "items": {
        "type": "string",
        "enum": ["vegetarian", "vegan", "halal", "kosher", "gluten_free",
                 "dairy_free", "nut_free", "pescatarian", "none"]
      }
    },

    "taste_preferences": {
      "type": "object",
      "properties": {
        "favourite_cuisines":  { "type": "array", "items": { "type": "string" } },
        "spice_tolerance":     { "type": "integer", "minimum": 1, "maximum": 5 },
        "sweet_preference":    { "type": "integer", "minimum": 1, "maximum": 5 },
        "texture_preferences": { "type": "array", "items": { "type": "string" } }
      }
    },

    "behavioral": {
      "type": "object",
      "properties": {
        "order_history_count":   { "type": "integer", "minimum": 0 },
        "avg_rating_given":      { "type": ["number", "null"], "minimum": 1, "maximum": 5 },
        "last_active":           { "type": "string", "format": "date-time" },
        "preferred_price_tier":  { "type": "integer", "minimum": 1, "maximum": 4 }
      }
    },

    "computed": {
      "type": "object",
      "description": "Fields populated by the GNN training pipeline and analytics jobs",
      "properties": {
        "preference_embedding":  { "type": "array", "items": { "type": "number" }, "minItems": 128, "maxItems": 128 },
        "user_segment":          { "type": "string" },
        "health_priority_score": { "type": "number", "minimum": 0, "maximum": 1 }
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
  "user_id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "name": "Nguyen Van An",

  "demographics": {
    "age": 45,
    "gender": "male",
    "location": {
      "city": "Ho Chi Minh City",
      "country": "VN",
      "lat": 10.8231,
      "lng": 106.6297
    }
  },

  "health": {
    "conditions": ["hypertension", "diabetes"],
    "allergies": [
      {
        "ingredient_id": "ing-shellfish-001",
        "ingredient_name": "Shellfish",
        "severity": "severe"
      }
    ]
  },

  "dietary_restrictions": ["halal"],

  "taste_preferences": {
    "favourite_cuisines":  ["Vietnamese", "Japanese"],
    "spice_tolerance":      2,
    "sweet_preference":     3,
    "texture_preferences": ["tender", "crispy"]
  },

  "behavioral": {
    "order_history_count":  127,
    "avg_rating_given":       4.2,
    "last_active":          "2024-09-14T20:00:00Z",
    "preferred_price_tier":   2
  },

  "computed": {
    "preference_embedding":  [0.12, -0.45, 0.78, 0.33, -0.21, 0.67, -0.09, 0.55, 0.41, -0.38,
                              0.14, -0.62, 0.29, 0.81, -0.17, 0.53, 0.08, -0.44, 0.73, -0.26],
    "user_segment":          "health_conscious",
    "health_priority_score":  0.85
  },

  "created_at": "2022-03-01T00:00:00Z",
  "updated_at": "2024-09-14T20:00:00Z"
}
```

---

## Field Reference

| Field | Type | Source | Updated By |
|---|---|---|---|
| `user_id` | UUID | System | Auto-generated at registration |
| `name` | String | User | User self-service |
| `demographics.*` | Mixed | User | Onboarding + user self-service |
| `health.conditions` | String[] | User | Onboarding quiz + user settings |
| `health.allergies` | Object[] | User | Onboarding quiz + user settings |
| `dietary_restrictions` | String[] | User | Onboarding quiz + user settings |
| `taste_preferences.*` | Mixed | User | Onboarding quiz + implicit behaviour |
| `behavioral.order_history_count` | Integer | System | Incremented on each order |
| `behavioral.avg_rating_given` | Float | System | Recomputed after each rating |
| `behavioral.last_active` | DateTime | System | Updated on each API call |
| `computed.preference_embedding` | Float[128] | GNN pipeline | Nightly GNN training run |
| `computed.user_segment` | String | Analytics | Nightly clustering job |
| `computed.health_priority_score` | Float | Analytics | Computed from health conditions |

---

## User Segments

The `user_segment` field is assigned by a nightly clustering job based on order history and preferences:

| Segment | Description | Typical Characteristics |
|---|---|---|
| `health_conscious` | Prioritises nutritional quality | High NDS preferences, health conditions listed |
| `foodie_explorer` | Variety seeker, tries many cuisines | High order count, diverse cuisine history |
| `comfort_food_lover` | Prefers familiar, indulgent dishes | Repeats favourite orders, lower NDS preference |
| `budget_conscious` | Price-sensitive | Preferred price tier 1–2 |
| `casual_diner` | No strong patterns | Balanced behaviour, no dominant trait |
| `new_user` | Insufficient order history (< 5 orders) | Cold-start; uses onboarding preferences |

Segments are used by the API to adjust recommendation diversity (health_conscious → stronger health tag filter; foodie_explorer → more cuisine variety).

---

## Health Priority Score

The `health_priority_score` (0–1) measures how important health considerations are for recommendation ranking:

```
health_priority_score = base_score + condition_bonus + allergy_bonus

base_score      = 0.3   (everyone gets a baseline)
condition_bonus = 0.15 × count(health_conditions)     (max 0.45)
allergy_bonus   = 0.10 × count(severe_allergies)      (max 0.20)

Clipped to [0, 1]
```

**Example** (user with `hypertension` + `diabetes` + 1 severe allergy):

```
score = 0.3 + (0.15 × 2) + (0.10 × 1) = 0.3 + 0.30 + 0.10 = 0.70
```

This score is used to adjust the **α** parameter in the GNN combined scoring formula:

```
α = 1 − health_priority_score
combined_score = α × preference_score + (1−α) × health_score
```

For a user with `health_priority_score = 0.70`, α = 0.30, meaning 70 % of the recommendation weight comes from health compatibility.
