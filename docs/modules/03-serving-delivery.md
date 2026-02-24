# Module 03 — Serving & Delivery

## Table of Contents

- [Overview](#overview)
- [API Endpoints](#api-endpoints)
- [Caching Strategy](#caching-strategy)
- [Real-time Personalization Stream](#real-time-personalization-stream)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)

---

## Overview

The Serving & Delivery module exposes the recommendation system through a REST API, manages multi-layer caching to minimize latency, and maintains real-time personalization via the event streaming pipeline.

---

## API Endpoints

### GET `/api/v1/recommendations/homepage`

Returns personalized recommendations for the user's home feed.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 50ms, p99: 200ms |
| **Cache TTL** | Redis: 30min, CDN: 10min |
| **Auth** | Bearer token required |

**Query Parameters**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | 20 | Number of recommendations (max 50) |
| `offset` | int | 0 | Pagination offset |
| `lat` | float | — | User latitude (optional; uses profile location if absent) |
| `lng` | float | — | User longitude (optional) |
| `radius_km` | float | 5.0 | Search radius in km (1–50) |

**Response**

```json
{
  "request_id": "req_01HXZ789ABC",
  "user_id": "usr_9f3a8b2c1d4e5f6a",
  "recommendations": [
    {
      "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
      "name": "Pho Saigon House",
      "score": 0.92,
      "distance_km": 1.2,
      "primary_cuisine": "vietnamese",
      "price_tier": "$$",
      "avg_rating": 4.3,
      "is_open_now": true,
      "photo_url": "https://cdn.example.com/restaurants/rst_3b7c9e/photo_1.jpg",
      "tags": ["casual", "family-friendly"],
      "reason": "Based on your love of Vietnamese cuisine"
    }
  ],
  "total": 20,
  "model_version": "ranking_v2.4.1",
  "latency_ms": 42
}
```

---

### GET `/api/v1/recommendations/nearby`

Returns top-rated and personalized nearby restaurants based on the user's current location.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 40ms, p99: 150ms |
| **Cache TTL** | Redis: 15min (location-sensitive), CDN: 5min |
| **Auth** | Bearer token required |

**Query Parameters**

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `lat` | float | ✅ | User latitude |
| `lng` | float | ✅ | User longitude |
| `radius_km` | float | — | Search radius (default 3km, max 50km) |
| `limit` | int | — | Max results (default 20, max 50) |
| `cuisine` | string | — | Filter by cuisine type |
| `price_tier` | string | — | Filter: $, $$, $$$, $$$$ |
| `open_now` | bool | — | Only return currently open restaurants |

---

### GET `/api/v1/recommendations/similar/{restaurant_id}`

Returns restaurants similar to a given restaurant based on content and collaborative signals.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 30ms, p99: 100ms |
| **Cache TTL** | Redis: 2h, CDN: 30min |
| **Auth** | Bearer token required |

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `restaurant_id` | string | Target restaurant ID |

**Query Parameters**

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | int | 10 | Number of similar restaurants (max 20) |
| `lat` | float | — | User location for geo-scoring |
| `lng` | float | — | User location for geo-scoring |

---

### GET `/api/v1/recommendations/complementary/{restaurant_id}`

Returns "People also liked" recommendations for users who interacted with a given restaurant.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 30ms, p99: 100ms |
| **Cache TTL** | Redis: 2h, CDN: 30min |
| **Auth** | Bearer token required |

**Path Parameters**

| Parameter | Type | Description |
|-----------|------|-------------|
| `restaurant_id` | string | Source restaurant ID |

---

### POST `/api/v1/recommendations/search-rerank`

Re-ranks a set of search results using personalization signals.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 60ms, p99: 200ms |
| **Cache TTL** | Not cached (query-specific) |
| **Auth** | Bearer token required |

**Request Body**

```json
{
  "query": "sushi downtown",
  "candidate_ids": [
    "rst_abc123",
    "rst_def456",
    "rst_ghi789"
  ],
  "context": {
    "lat": 10.7769,
    "lng": 106.7009,
    "session_id": "sess_7e2f1a3b4c5d6e7f"
  },
  "limit": 10
}
```

---

### POST `/api/v1/recommendations/group`

Generates recommendations for group dining by aggregating preferences of multiple users.

| Property | Value |
|----------|-------|
| **Latency SLA** | p50: 80ms, p99: 250ms |
| **Cache TTL** | Redis: 15min |
| **Auth** | Bearer token required |

**Request Body**

```json
{
  "user_ids": [
    "usr_9f3a8b2c1d4e5f6a",
    "usr_1a2b3c4d5e6f7a8b",
    "usr_2b3c4d5e6f7a8b9c"
  ],
  "context": {
    "lat": 10.7769,
    "lng": 106.7009,
    "occasion": "business",
    "party_size": 3
  },
  "constraints": {
    "dietary": ["halal"],
    "price_tier_max": "$$$",
    "radius_km": 5.0
  },
  "limit": 10
}
```

---

## Caching Strategy

The system uses a **4-layer caching architecture** to achieve high cache hit rates and minimize backend load.

```mermaid
flowchart TD
    Request["User Request"] --> L1

    L1["Layer 1: CDN / Edge Cache\n(CloudFront)\nTTL: 5-15 min\nHit rate target: ~40%"]
    L1 -- MISS --> L2

    L2["Layer 2: Redis Application Cache\n(per user_id + context hash)\nTTL: 30 min - 2h\nHit rate target: ~80%"]
    L2 -- MISS --> L3

    L3["Layer 3: Feature Store Cache\n(per user_id, per restaurant_id)\nTTL: 1-6h\nPre-warmed daily"]
    L3 -- MISS --> L4

    L4["Layer 4: Model Prediction Cache\n(pre-computed batch scores)\nTTL: 15-30 min\nFor power users + popular restaurants"]
    L4 -- MISS --> Engine["Full Recommendation Pipeline\n~40-60ms"]

    Engine --> L2
    Engine --> L4
```

### Cache Configuration

| Layer | Technology | TTL | Cache Key | Invalidation |
|-------|-----------|-----|-----------|-------------|
| **CDN/Edge** | CloudFront | 5–15 min | URL + user geo-bucket | Manual purge on major catalog updates |
| **Redis App** | Redis Cluster | 30min (nearby) – 2h (similar) | `rec:{endpoint}:{user_id}:{context_hash}` | Event-driven: ORDER_PLACED, profile update |
| **Feature Store** | Redis Cluster | 1–6h | `feat:user:{user_id}`, `feat:rst:{restaurant_id}` | Daily batch refresh |
| **Model Prediction** | Redis | 15–30 min | `pred:{model_version}:{user_segment}:{geo_bucket}` | Model deployment |

### Cache Invalidation Events

| Trigger Event | Cache Invalidated | Reason |
|---------------|-------------------|--------|
| `ORDER_PLACED` | Redis App (user) | Immediate preference signal |
| `FAVORITE_ADDED` | Redis App (user) | Explicit preference update |
| User profile update | Redis App + Feature Store | Profile change |
| Restaurant catalog update | Feature Store (restaurant) | Data freshness |
| Model deployment | Model Prediction Cache | New model scores |

---

## Real-time Personalization Stream

After a significant user interaction, session features are updated in near-real-time (<5s) to improve subsequent requests within the same session.

```mermaid
sequenceDiagram
    participant User
    participant API as Recommendation API
    participant Kafka
    participant Flink
    participant Redis as Redis Cache

    User->>API: Performs action (click, order, review)
    API->>Kafka: Publish event to user-events-raw
    API-->>User: Event ACK (async, non-blocking)

    Kafka->>Flink: Event consumed (<1s)
    Flink->>Flink: Validate + Enrich + Aggregate session
    Flink->>Redis: Update session features (<3s total)

    Note over Redis: Session features updated<br/>within <5s of user action

    User->>API: Next recommendation request
    API->>Redis: Fetch updated session features
    API-->>User: Personalized recommendations<br/>(reflecting recent behavior)
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "RECOMMENDATION_ENGINE_TIMEOUT",
    "message": "Recommendation service timed out. Fallback response provided.",
    "details": {
      "timeout_ms": 200,
      "fallback_strategy": "popularity_based"
    },
    "request_id": "req_01HXZ789ABC",
    "timestamp": "2024-03-15T14:32:07.123Z"
  }
}
```

### Error Codes & HTTP Status

| HTTP Status | Error Code | Description | Fallback Strategy |
|-------------|-----------|-------------|------------------|
| 400 | `INVALID_PARAMETERS` | Missing required params or out-of-range values | None (client error) |
| 401 | `UNAUTHORIZED` | Invalid or expired JWT token | None |
| 404 | `RESTAURANT_NOT_FOUND` | `restaurant_id` does not exist | None |
| 429 | `RATE_LIMIT_EXCEEDED` | Request rate limit exceeded | None |
| 503 | `RECOMMENDATION_ENGINE_TIMEOUT` | Engine exceeded latency budget | Popularity-based fallback |
| 503 | `FEATURE_STORE_UNAVAILABLE` | Redis feature store unreachable | Default feature fallback |
| 500 | `INTERNAL_ERROR` | Unexpected internal error | Popularity-based fallback |

### Fallback Strategy

When the recommendation engine fails or times out, the service falls back to a **popularity-based response**:
- Returns top-N restaurants in the user's geo-bucket sorted by `popularity_score`
- Fallback response is cached for 5 minutes
- Logged with `fallback=true` flag for monitoring

---

## Rate Limiting

| Scope | Limit | Window |
|-------|-------|--------|
| Per user (authenticated) | 100 requests | 1 minute |
| Per API key (server-to-server) | 1,000 requests | 1 minute |
| Per IP (unauthenticated) | 20 requests | 1 minute |
| Group recommendations endpoint | 10 requests | 1 minute per user |

Rate limiting is enforced at the API Gateway layer using a sliding window algorithm. Exceeded limits return HTTP 429 with `Retry-After` header.

```json
{
  "error": {
    "code": "RATE_LIMIT_EXCEEDED",
    "message": "Rate limit of 100 requests per minute exceeded.",
    "details": {
      "limit": 100,
      "window": "1m",
      "retry_after_seconds": 23
    }
  }
}
```
