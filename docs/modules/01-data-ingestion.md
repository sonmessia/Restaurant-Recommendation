# Module 01 — Data Ingestion

## Table of Contents

- [Overview](#overview)
- [User Behavior Tracking](#user-behavior-tracking)
- [Restaurant Catalog Management](#restaurant-catalog-management)
- [User Profile Aggregation](#user-profile-aggregation)
- [Review & Rating Ingestion](#review--rating-ingestion)
- [Data Schemas](#data-schemas)

---

## Overview

The Data Ingestion module is responsible for collecting, validating, enriching, and storing all data that feeds the recommendation system. It covers four primary data domains:

1. **User Behavior** — clickstream events, sessions, and interaction history
2. **Restaurant Catalog** — structured restaurant data with domain-specific attributes
3. **User Profiles** — aggregated behavioral and demographic profiles
4. **Reviews & Ratings** — user-generated content with sentiment enrichment

---

## User Behavior Tracking

### Event Types

| Event Type | Trigger | Key Signals |
|-----------|---------|-------------|
| `RESTAURANT_VIEW` | Restaurant detail page opened | dwell_time_ms, scroll_depth_pct |
| `RESTAURANT_CLICK` | Restaurant card clicked in listing | position, source_page, rank |
| `MENU_VIEW` | Menu page viewed | menu_section, dwell_time_ms |
| `ORDER_PLACED` | Order successfully submitted | order_value, items_count, payment_method |
| `REVIEW_SUBMITTED` | User submits review | rating_value, review_length |
| `SEARCH` | User performs search | query_text, results_count, selected_position |
| `FILTER_APPLIED` | User applies a search/listing filter | filter_type, filter_value |
| `FAVORITE_ADDED` | User adds restaurant to favorites | source_page |

### Session Management

- A **session** begins with the first event after a 30-minute idle gap
- Sessions are tracked by `session_id` (UUID), assigned server-side
- Session features computed in real-time via Flink: total events, unique restaurants viewed, cuisine diversity, avg dwell time, click-through items
- Maximum session duration: 4 hours (forced close)

### Clickstream Pipeline

```
Mobile/Web SDK → Kafka (user-events-raw) → Flink Validation & Enrichment
    → Kafka (user-events-enriched) → Session Aggregation → Redis (session features)
    → BigQuery (analytics) + S3 (cold archive)
```

---

## Restaurant Catalog Management

### Data Sources

| Source | Sync Method | Frequency |
|--------|-------------|-----------|
| Partner POS systems | Webhook / REST push | Near-real-time (<1 min) |
| Google Places API | Batch pull | Daily |
| Internal manual entries | Admin API | On-demand |
| Review platforms | Batch scraping (licensed) | Daily |

### Catalog Enrichment Pipeline

After ingestion, each restaurant record is enriched:

1. **NLP Tag Generation** — BERT-based model extracts cuisine tags, ambiance descriptors, and menu highlights from description text
2. **Text Embedding** — Sentence-BERT generates 768d text embedding from name + description + cuisine tags
3. **Image Embedding** — ResNet-50 generates 512d image embedding from the primary restaurant photo
4. **Geohash Encoding** — Latitude/longitude encoded to geohash precision 7 (~150m × 150m cell)
5. **Operating Hours Normalization** — Hours stored in UTC, `is_open_now` computed at query time
6. **Price Tier Standardization** — Mapped to 4 tiers: `$` (<$15), `$$` ($15–$30), `$$$` ($30–$60), `$$$$` (>$60) per person

### Restaurant Domain Attributes

The restaurant domain requires specialized fields beyond generic catalog items:

| Category | Fields | Notes |
|----------|--------|-------|
| **Location** | lat, lng, geohash, address, city, district, country | Geohash used for fast proximity lookups |
| **Cuisine** | cuisine_types (array), primary_cuisine | Taxonomy of 120+ cuisine types |
| **Operations** | operating_hours (per weekday), is_open_now, reservation_required | is_open_now is a computed field |
| **Pricing** | price_tier ($–$$$$), avg_meal_price | Tier updated quarterly from order data |
| **Dietary** | vegetarian_options, vegan_options, halal, gluten_free, allergen_info | Boolean flags + allergen list |
| **Ambiance** | tags (romantic, family-friendly, business, casual, fine-dining) | Multi-value, ML-tagged |
| **Capacity** | total_seats, private_rooms, outdoor_seating, parking | Operational capacity data |
| **Ratings** | avg_rating, total_reviews, rating_breakdown (food/service/ambiance/value) | Updated daily from review ingestion |
| **Media** | photos[], menu_url | Photos stored in S3/CDN |

---

## User Profile Aggregation

### Profile Components

| Component | Source | Update Frequency |
|-----------|--------|-----------------|
| Demographic | Registration, onboarding quiz | On registration / user update |
| Behavioral aggregates | Event log (Spark batch) | Daily (2:00 AM pipeline) |
| Preference vectors | CF model output | Weekly (model retrain) |
| Dietary preferences | Explicit (settings) + implicit (order history) | Real-time (explicit) / Daily (implicit) |
| User segment | Segmentation model | Daily |

### User Segments

| Segment | Criteria | Recommendation Strategy |
|---------|----------|------------------------|
| `cold_start` | <10 interactions | Popularity by geo + demographic |
| `warm` | 10–30 interactions | Blended CF + content-based |
| `active` | >30 interactions, active <30 days | Full personalization |
| `power_user` | >100 interactions/month | Deep personalization, early access |
| `churning` | No activity 30–90 days | Re-engagement recommendations |
| `dormant` | No activity >90 days | Fallback to popularity |

---

## Review & Rating Ingestion

### Ingestion Pipeline

```
Review submitted (API/webhook) → Kafka (reviews-raw)
    → Flink: Basic validation, dedup
    → Sentiment Analysis service (async, <5s)
    → PostgreSQL (review stored)
    → Kafka (reviews-enriched)
    → Daily batch: Update restaurant avg_rating, rating_breakdown
```

### Sentiment Analysis

- Model: Fine-tuned DistilBERT on restaurant review corpus
- Output: `sentiment_score` ∈ [0.0, 1.0] (0 = very negative, 1 = very positive)
- Aspect-level sentiment: food, service, ambiance, value
- Processing latency: <3s per review (async, not blocking review submission)

---

## Data Schemas

### User Event Schema

```json
{
  "event_id": "evt_01HXYZ123ABC456DEF",
  "event_type": "RESTAURANT_CLICK",
  "timestamp": "2024-03-15T14:32:07.123Z",
  "user_id": "usr_9f3a8b2c1d4e5f6a",
  "session_id": "sess_7e2f1a3b4c5d6e7f",
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "context": {
    "device": "ios",
    "platform": "mobile_app",
    "app_version": "4.2.1",
    "os_version": "17.2",
    "location": {
      "lat": 10.7769,
      "lng": 106.7009,
      "accuracy_meters": 15,
      "geohash": "w3gv2c"
    },
    "referrer": "homepage_recommendations",
    "page_position": 3
  },
  "metadata": {
    "dwell_time_ms": 4200,
    "scroll_depth_pct": 75,
    "rank_in_list": 3,
    "rec_model_version": "ranking_v2.4.1",
    "experiment_variants": {
      "homepage_layout": "control",
      "ranking_model": "treatment_a"
    }
  }
}
```

### Restaurant Catalog Schema

```json
{
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "name": "Pho Saigon House",
  "description": "Authentic Vietnamese pho and street food in a casual setting.",
  "phone": "+84-28-3812-3456",
  "website": "https://phosaigonhouse.vn",
  "location": {
    "address": "123 Nguyen Hue Boulevard",
    "district": "District 1",
    "city": "Ho Chi Minh City",
    "country": "VN",
    "lat": 10.7769,
    "lng": 106.7009,
    "geohash": "w3gv2c"
  },
  "cuisine": {
    "cuisine_types": ["vietnamese", "asian", "noodles", "soup"],
    "primary_cuisine": "vietnamese"
  },
  "operations": {
    "operating_hours": {
      "monday":    { "open": "07:00", "close": "22:00" },
      "tuesday":   { "open": "07:00", "close": "22:00" },
      "wednesday": { "open": "07:00", "close": "22:00" },
      "thursday":  { "open": "07:00", "close": "22:00" },
      "friday":    { "open": "07:00", "close": "23:00" },
      "saturday":  { "open": "08:00", "close": "23:00" },
      "sunday":    { "open": "08:00", "close": "21:00" }
    },
    "is_open_now": true,
    "reservation_required": false
  },
  "pricing": {
    "price_tier": "$$",
    "avg_meal_price_usd": 12.50
  },
  "ratings": {
    "avg_rating": 4.3,
    "total_reviews": 1842,
    "rating_breakdown": {
      "food": 4.5,
      "service": 4.1,
      "ambiance": 4.0,
      "value": 4.6
    }
  },
  "dietary": {
    "vegetarian_options": true,
    "vegan_options": false,
    "halal": true,
    "gluten_free": false,
    "allergen_info": ["peanuts", "shellfish"]
  },
  "ambiance": {
    "tags": ["casual", "family-friendly", "quick-bite"]
  },
  "capacity": {
    "total_seats": 80,
    "private_rooms": 0,
    "outdoor_seating": true,
    "parking": false
  },
  "media": {
    "photos": [
      "https://cdn.example.com/restaurants/rst_3b7c9e/photo_1.jpg",
      "https://cdn.example.com/restaurants/rst_3b7c9e/photo_2.jpg"
    ],
    "menu_url": "https://cdn.example.com/restaurants/rst_3b7c9e/menu.pdf"
  },
  "embeddings": {
    "text_embedding": [0.023, -0.187, 0.412, "... (768 dimensions total)"],
    "image_embedding": [0.051, 0.334, -0.112, "... (512 dimensions total)"]
  },
  "metadata": {
    "popularity_score": 0.82,
    "status": "active",
    "created_at": "2022-06-01T08:00:00Z",
    "updated_at": "2024-03-15T02:30:00Z"
  }
}
```

### User Profile Schema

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
      { "cuisine": "korean", "affinity_score": 0.65 }
    ],
    "avg_session_duration_min": 8.4,
    "order_frequency_per_month": 6.2,
    "last_active_at": "2024-03-15T13:45:00Z"
  },
  "dietary_preferences": {
    "vegetarian": false,
    "vegan": false,
    "halal": false,
    "allergies": ["shellfish"]
  },
  "price_preference": {
    "preferred_price_tier": "$$",
    "avg_spend_per_meal_usd": 18.00
  },
  "preference_vector": [0.12, -0.34, 0.87, "... (128 dimensions total)"],
  "segment": "active",
  "metadata": {
    "created_at": "2022-09-14T10:00:00Z",
    "updated_at": "2024-03-15T02:00:00Z"
  }
}
```

### Review Schema

```json
{
  "review_id": "rev_01HXZ789GHI012JKL",
  "user_id": "usr_9f3a8b2c1d4e5f6a",
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "overall_rating": 4,
  "dimension_ratings": {
    "food": 5,
    "service": 4,
    "ambiance": 4,
    "value": 5
  },
  "review_text": "Amazing pho! The broth is rich and the service was friendly. A bit noisy during lunch rush but great value for money.",
  "sentiment_score": 0.84,
  "aspect_sentiments": {
    "food": 0.95,
    "service": 0.78,
    "ambiance": 0.62,
    "value": 0.91
  },
  "helpful_votes": 23,
  "photos": [
    "https://cdn.example.com/reviews/rev_01HXZ789/photo_1.jpg"
  ],
  "visit_date": "2024-03-10",
  "created_at": "2024-03-11T09:22:00Z"
}
```
