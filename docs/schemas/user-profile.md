# User Profile Schema

## Table of Contents

- [Overview](#overview)
- [Schema Definition](#schema-definition)
- [Field Reference](#field-reference)
- [User Segments](#user-segments)
- [JSON Examples](#json-examples)

---

## Overview

The user profile aggregates demographic information, behavioral signals, and ML-derived preference representations for each user. It is the primary input to the recommendation engine's personalization logic.

- **Primary storage**: PostgreSQL (source of truth) + S3 Parquet (offline feature store)
- **Online serving**: Redis (feature store cache, TTL 6h)
- **Update frequency**: Daily batch rebuild (2:00 AM UTC) + event-driven updates for significant actions
- **Privacy**: Profile contains only aggregated/derived signals; raw interaction history is not stored in the profile

---

## Schema Definition

```yaml
UserProfile:
  type: object
  required:
    - user_id
    - segment
    - metadata
  properties:

    user_id:
      type: string
      description: Anonymized user identifier
      example: "usr_9f3a8b2c1d4e5f6a"

    # --- Demographic ---
    demographic:
      type: object
      description: Self-reported demographic information (from registration/onboarding)
      properties:
        age_range:
          type: string
          enum: ["18-24", "25-34", "35-44", "45-54", "55-64", "65+"]
          nullable: true
          description: Age bucket (not exact age; privacy-preserving)
        gender:
          type: string
          enum: ["male", "female", "non-binary", "prefer_not_to_say"]
          nullable: true
        location:
          type: object
          description: User's primary location (home or frequently visited area)
          properties:
            city:
              type: string
              example: "Ho Chi Minh City"
            district:
              type: string
              example: "District 2"
            country:
              type: string
              format: iso-3166-1-alpha-2
              example: "VN"
            lat:
              type: number
              description: Approximate centroid of user's activity area
              example: 10.7880
            lng:
              type: number
              example: 106.7320

    # --- Behavioral Aggregates ---
    behavioral:
      type: object
      description: Derived from interaction history (last 90 days)
      properties:
        total_interactions:
          type: integer
          description: Total weighted interactions (views + clicks + orders) all-time
          example: 247
        favorite_cuisines:
          type: array
          maxItems: 5
          items:
            type: object
            properties:
              cuisine:
                type: string
                example: "japanese"
              affinity_score:
                type: number
                minimum: 0
                maximum: 1
                description: Normalized affinity score (0=no preference, 1=strong preference)
                example: 0.87
          description: Top-5 cuisine preferences with affinity scores
        avg_session_duration_min:
          type: number
          description: Average session duration in minutes (last 30 days)
          example: 8.4
        order_frequency_per_month:
          type: number
          description: Average orders per month (last 90 days)
          example: 6.2
        last_active_at:
          type: string
          format: date-time
          description: Timestamp of most recent interaction
          example: "2024-03-15T13:45:00Z"
        visited_restaurant_ids:
          type: array
          items:
            type: string
          description: IDs of restaurants visited in the last 90 days (for exclusion logic)
          maxItems: 200

    # --- Dietary Preferences ---
    dietary_preferences:
      type: object
      description: Dietary requirements and restrictions
      properties:
        vegetarian:
          type: boolean
          default: false
        vegan:
          type: boolean
          default: false
        halal:
          type: boolean
          default: false
        kosher:
          type: boolean
          default: false
        allergies:
          type: array
          items:
            type: string
          description: Food allergens to avoid
          example: ["shellfish", "peanuts"]

    # --- Price Preference ---
    price_preference:
      type: object
      properties:
        preferred_price_tier:
          type: string
          enum: ["$", "$$", "$$$", "$$$$"]
          nullable: true
          description: Preferred price tier (from onboarding or inferred from order history)
          example: "$$"
        avg_spend_per_meal_usd:
          type: number
          description: Average spend per meal order in USD (last 90 days)
          example: 18.00

    # --- ML Representations ---
    preference_vector:
      type: array
      items:
        type: number
      minItems: 128
      maxItems: 128
      description: Learned 128-dimensional preference embedding from Two-Tower CF model

    # --- Segment ---
    segment:
      type: string
      enum:
        - cold_start
        - warm
        - active
        - power_user
        - churning
        - dormant
      description: User lifecycle segment; determines recommendation strategy

    # --- Metadata ---
    metadata:
      type: object
      properties:
        profile_completeness_pct:
          type: integer
          minimum: 0
          maximum: 100
          description: Percentage of optional profile fields filled in
        onboarding_completed:
          type: boolean
          description: Whether user completed onboarding quiz
        created_at:
          type: string
          format: date-time
        updated_at:
          type: string
          format: date-time
```

---

## Field Reference

| Field | Type | Required | Update Frequency | Privacy |
|-------|------|----------|-----------------|---------|
| `user_id` | string | ✅ | Immutable | Anonymized (hashed) |
| `demographic.age_range` | enum | — | On profile update | Bucketed (not exact age) |
| `demographic.gender` | enum | — | On profile update | Optional, nullable |
| `demographic.location` | object | — | Daily (from activity centroid) | Approx. centroid, not GPS |
| `behavioral.total_interactions` | int | — | Daily | Aggregated count |
| `behavioral.favorite_cuisines` | array[5] | — | Daily | Derived signal |
| `behavioral.order_frequency_per_month` | float | — | Daily | Derived |
| `behavioral.last_active_at` | datetime | — | Event-driven | — |
| `behavioral.visited_restaurant_ids` | string[] | — | Daily | Last 90 days only |
| `dietary_preferences.*` | bool | — | On settings update + inference | User-controlled |
| `dietary_preferences.allergies` | string[] | — | On settings update | User-controlled |
| `price_preference.preferred_price_tier` | enum | — | Daily (inferred) | Derived |
| `preference_vector` | float[128] | — | Weekly (model retrain) | Internal; not in API |
| `segment` | enum | ✅ | Daily | — |

---

## User Segments

| Segment | Criteria | Recommendation Strategy | Feature Store TTL |
|---------|----------|------------------------|------------------|
| `cold_start` | <10 total interactions | Popularity by geo + demographic matching | 1h |
| `warm` | 10–30 interactions | Blended: CF (ramping) + content-based | 3h |
| `active` | >30 interactions, active <30 days | Full personalization (CF + ranking) | 6h |
| `power_user` | >100 interactions/month | Deep personalization + early access features | 6h |
| `churning` | Active 30–90 days ago | Re-engagement: trending, high-rated nearby | 6h |
| `dormant` | No activity >90 days | Default to geo-based popularity | 12h |

---

## JSON Examples

### Active User (Full Profile)

```json
{
  "user_id": "usr_9f3a8b2c1d4e5f6a",
  "demographic": {
    "age_range": "25-34",
    "gender": "female",
    "location": {
      "city": "Ho Chi Minh City",
      "district": "District 2",
      "country": "VN",
      "lat": 10.7880,
      "lng": 106.7320
    }
  },
  "behavioral": {
    "total_interactions": 247,
    "favorite_cuisines": [
      { "cuisine": "japanese", "affinity_score": 0.87 },
      { "cuisine": "vietnamese", "affinity_score": 0.76 },
      { "cuisine": "korean", "affinity_score": 0.65 },
      { "cuisine": "italian", "affinity_score": 0.42 },
      { "cuisine": "chinese", "affinity_score": 0.38 }
    ],
    "avg_session_duration_min": 8.4,
    "order_frequency_per_month": 6.2,
    "last_active_at": "2024-03-15T13:45:00Z",
    "visited_restaurant_ids": [
      "rst_3b7c9e1a2f4d5e6b",
      "rst_4c8d0f2b3e5f6a7c"
    ]
  },
  "dietary_preferences": {
    "vegetarian": false,
    "vegan": false,
    "halal": false,
    "kosher": false,
    "allergies": ["shellfish"]
  },
  "price_preference": {
    "preferred_price_tier": "$$",
    "avg_spend_per_meal_usd": 18.00
  },
  "preference_vector": [0.12, -0.34, 0.87, "... (128 dimensions total)"],
  "segment": "active",
  "metadata": {
    "profile_completeness_pct": 85,
    "onboarding_completed": true,
    "created_at": "2022-09-14T10:00:00Z",
    "updated_at": "2024-03-15T02:00:00Z"
  }
}
```

### Cold Start User (New Registration)

```json
{
  "user_id": "usr_1a2b3c4d5e6f7a8b",
  "demographic": {
    "age_range": "18-24",
    "gender": "prefer_not_to_say",
    "location": {
      "city": "Hanoi",
      "district": "Hoan Kiem",
      "country": "VN",
      "lat": 21.0285,
      "lng": 105.8542
    }
  },
  "behavioral": {
    "total_interactions": 3,
    "favorite_cuisines": [
      { "cuisine": "vietnamese", "affinity_score": 0.60 },
      { "cuisine": "japanese", "affinity_score": 0.40 }
    ],
    "avg_session_duration_min": 3.2,
    "order_frequency_per_month": 0,
    "last_active_at": "2024-03-15T11:10:00Z",
    "visited_restaurant_ids": []
  },
  "dietary_preferences": {
    "vegetarian": true,
    "vegan": false,
    "halal": false,
    "kosher": false,
    "allergies": []
  },
  "price_preference": {
    "preferred_price_tier": "$",
    "avg_spend_per_meal_usd": null
  },
  "preference_vector": null,
  "segment": "cold_start",
  "metadata": {
    "profile_completeness_pct": 40,
    "onboarding_completed": true,
    "created_at": "2024-03-15T10:55:00Z",
    "updated_at": "2024-03-15T11:10:00Z"
  }
}
```
