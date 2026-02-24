# Review & Rating Schema

## Table of Contents

- [Overview](#overview)
- [Schema Definition](#schema-definition)
- [Field Reference](#field-reference)
- [Sentiment Analysis](#sentiment-analysis)
- [JSON Examples](#json-examples)

---

## Overview

Reviews and ratings are a critical signal for the recommendation system. They provide:
1. **Explicit quality signals** (star ratings, dimension ratings)
2. **Textual sentiment** (DistilBERT-based aspect-level sentiment analysis)
3. **Social signals** (helpful votes, recency)

- **Ingestion**: Via app API + partner webhooks → Kafka (`reviews-raw`) → PostgreSQL
- **Sentiment enrichment**: Asynchronous DistilBERT inference (<3s), written back to review record
- **Update to catalog**: Daily batch job updates `restaurant.ratings.avg_rating` and `rating_breakdown`
- **Retention**: Reviews retained indefinitely in PostgreSQL; sentiment scores recomputed on model update

---

## Schema Definition

```yaml
Review:
  type: object
  required:
    - review_id
    - user_id
    - restaurant_id
    - overall_rating
    - created_at
  properties:

    review_id:
      type: string
      description: Globally unique review identifier
      example: "rev_01HXZ789GHI012JKL"

    user_id:
      type: string
      description: Anonymized user identifier
      example: "usr_9f3a8b2c1d4e5f6a"

    restaurant_id:
      type: string
      description: Restaurant being reviewed
      example: "rst_3b7c9e1a2f4d5e6b"

    overall_rating:
      type: integer
      minimum: 1
      maximum: 5
      description: Overall star rating (1–5)
      example: 4

    dimension_ratings:
      type: object
      description: Aspect-level ratings (optional; shown on detailed review UI)
      properties:
        food:
          type: integer
          minimum: 1
          maximum: 5
          nullable: true
        service:
          type: integer
          minimum: 1
          maximum: 5
          nullable: true
        ambiance:
          type: integer
          minimum: 1
          maximum: 5
          nullable: true
        value:
          type: integer
          minimum: 1
          maximum: 5
          nullable: true

    review_text:
      type: string
      maxLength: 5000
      nullable: true
      description: Free-text review content (optional)
      example: "Amazing pho! The broth is rich and the service was friendly."

    # --- ML-Enriched Fields ---
    sentiment_score:
      type: number
      minimum: 0.0
      maximum: 1.0
      nullable: true
      description: >
        Overall sentiment score computed by DistilBERT model.
        0.0 = very negative, 1.0 = very positive.
        Null until async enrichment completes (<5s).
      example: 0.84

    aspect_sentiments:
      type: object
      nullable: true
      description: Aspect-level sentiment scores computed from review_text
      properties:
        food:
          type: number
          minimum: 0.0
          maximum: 1.0
          nullable: true
        service:
          type: number
          minimum: 0.0
          maximum: 1.0
          nullable: true
        ambiance:
          type: number
          minimum: 0.0
          maximum: 1.0
          nullable: true
        value:
          type: number
          minimum: 0.0
          maximum: 1.0
          nullable: true

    # --- Social Signals ---
    helpful_votes:
      type: integer
      minimum: 0
      default: 0
      description: Number of users who marked this review as helpful
      example: 23

    reported_count:
      type: integer
      minimum: 0
      default: 0
      description: Number of times this review was reported as inappropriate

    # --- Media ---
    photos:
      type: array
      items:
        type: string
        format: uri
      description: CDN URLs for photos attached to the review
      maxItems: 10

    # --- Context ---
    visit_date:
      type: string
      format: date
      nullable: true
      description: Date of the dining visit (user-reported)
      example: "2024-03-10"

    visit_type:
      type: string
      enum: [dine_in, takeaway, delivery]
      nullable: true
      description: How the user experienced the restaurant

    party_size:
      type: integer
      minimum: 1
      nullable: true
      description: Number of people in the dining party

    # --- Metadata ---
    language:
      type: string
      description: Detected language of review_text (ISO 639-1)
      example: "en"

    is_verified_order:
      type: boolean
      description: Whether the reviewer placed a verified order via the platform
      default: false

    moderation_status:
      type: string
      enum: [pending, approved, rejected, flagged]
      default: pending
      description: Content moderation status

    created_at:
      type: string
      format: date-time
      description: Timestamp when review was submitted
      example: "2024-03-11T09:22:00Z"

    updated_at:
      type: string
      format: date-time
      description: Last update timestamp (e.g., after sentiment enrichment)
```

---

## Field Reference

| Field | Type | Required | Notes |
|-------|------|----------|-------|
| `review_id` | string | ✅ | Server-generated UUID |
| `user_id` | string | ✅ | Anonymized user identifier |
| `restaurant_id` | string | ✅ | Target restaurant |
| `overall_rating` | int (1–5) | ✅ | Star rating |
| `dimension_ratings.food` | int (1–5) | — | Optional aspect rating |
| `dimension_ratings.service` | int (1–5) | — | Optional aspect rating |
| `dimension_ratings.ambiance` | int (1–5) | — | Optional aspect rating |
| `dimension_ratings.value` | int (1–5) | — | Optional aspect rating |
| `review_text` | string | — | Max 5000 chars |
| `sentiment_score` | float [0,1] | Computed | Async enrichment, <5s |
| `aspect_sentiments.*` | float [0,1] | Computed | Async enrichment, only if review_text present |
| `helpful_votes` | int | — | Incremented by user votes |
| `photos` | string[] | — | Max 10 photos |
| `visit_date` | date | — | User-reported visit date |
| `is_verified_order` | bool | — | True if user ordered via platform |
| `moderation_status` | enum | — | Default: pending; auto-moderation applied |

---

## Sentiment Analysis

Reviews are enriched with sentiment scores using a fine-tuned DistilBERT model.

### Model Details

| Property | Value |
|----------|-------|
| **Base model** | DistilBERT (distilbert-base-uncased) |
| **Fine-tuning dataset** | ~500K restaurant reviews (Yelp + internal) |
| **Output** | Overall score + 4 aspect scores (food, service, ambiance, value) |
| **Inference latency** | <2s per review |
| **Model update frequency** | Quarterly |

### Sentiment Score Interpretation

| Range | Label | Description |
|-------|-------|-------------|
| 0.0 – 0.3 | Negative | Strongly negative sentiment |
| 0.3 – 0.5 | Mixed-negative | More negative than positive |
| 0.5 – 0.7 | Neutral | Balanced or unclear |
| 0.7 – 0.9 | Positive | Generally positive |
| 0.9 – 1.0 | Very positive | Highly enthusiastic |

### Usage in Recommendations

- `sentiment_score` contributes to `restaurant_dynamic.sentiment_score` (daily aggregate)
- Aspect sentiments (`food_sentiment`, `service_sentiment`) are features in the ranking model
- Reviews with `sentiment_score < 0.3` and `helpful_votes > 5` are flagged for quality review

---

## JSON Examples

### Complete Review (with Sentiment Enrichment)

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
  "reported_count": 0,
  "photos": [
    "https://cdn.example.com/reviews/rev_01HXZ789/photo_1.jpg"
  ],
  "visit_date": "2024-03-10",
  "visit_type": "dine_in",
  "party_size": 2,
  "language": "en",
  "is_verified_order": true,
  "moderation_status": "approved",
  "created_at": "2024-03-11T09:22:00Z",
  "updated_at": "2024-03-11T09:22:04Z"
}
```

### Rating-Only Review (No Text)

```json
{
  "review_id": "rev_02HXZ890HIJ123KLM",
  "user_id": "usr_2c3d4e5f6a7b8c9d",
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "overall_rating": 5,
  "dimension_ratings": {
    "food": 5,
    "service": 5,
    "ambiance": null,
    "value": 4
  },
  "review_text": null,
  "sentiment_score": null,
  "aspect_sentiments": null,
  "helpful_votes": 0,
  "reported_count": 0,
  "photos": [],
  "visit_date": "2024-03-12",
  "visit_type": "delivery",
  "party_size": null,
  "language": null,
  "is_verified_order": true,
  "moderation_status": "approved",
  "created_at": "2024-03-12T20:15:00Z",
  "updated_at": "2024-03-12T20:15:00Z"
}
```

### Negative Review

```json
{
  "review_id": "rev_03HXZ901IJK234LMN",
  "user_id": "usr_3d4e5f6a7b8c9d0e",
  "restaurant_id": "rst_5d9f1b3c4e6g7h8i",
  "overall_rating": 2,
  "dimension_ratings": {
    "food": 2,
    "service": 1,
    "ambiance": 3,
    "value": 2
  },
  "review_text": "Very disappointing experience. The food was cold when it arrived and the waiter was rude. The place looks nice but the quality doesn't match the price.",
  "sentiment_score": 0.18,
  "aspect_sentiments": {
    "food": 0.12,
    "service": 0.08,
    "ambiance": 0.65,
    "value": 0.22
  },
  "helpful_votes": 8,
  "reported_count": 0,
  "photos": [],
  "visit_date": "2024-03-13",
  "visit_type": "dine_in",
  "party_size": 3,
  "language": "en",
  "is_verified_order": false,
  "moderation_status": "approved",
  "created_at": "2024-03-14T18:45:00Z",
  "updated_at": "2024-03-14T18:45:02Z"
}
```
