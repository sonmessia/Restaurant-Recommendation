# API Specification

## Table of Contents

- [Overview](#overview)
- [Authentication](#authentication)
- [Rate Limiting](#rate-limiting)
- [Common Request Headers](#common-request-headers)
- [Common Response Format](#common-response-format)
- [Error Handling](#error-handling)
- [Endpoints](#endpoints)
  - [GET /api/v1/recommendations/homepage](#get-apiv1recommendationshomepage)
  - [GET /api/v1/recommendations/nearby](#get-apiv1recommendationsnearby)
  - [GET /api/v1/recommendations/similar/{restaurant_id}](#get-apiv1recommendationssimilarrestaurant_id)
  - [GET /api/v1/recommendations/complementary/{restaurant_id}](#get-apiv1recommendationscomplementaryrestaurant_id)
  - [POST /api/v1/recommendations/search-rerank](#post-apiv1recommendationssearch-rerank)
  - [POST /api/v1/recommendations/group](#post-apiv1recommendationsgroup)
- [SLA Summary](#sla-summary)

---

## Overview

| Property | Value |
|----------|-------|
| **Base URL** | `https://api.restaurantrec.example.com` |
| **API Version** | `v1` |
| **Protocol** | HTTPS only |
| **Format** | JSON (application/json) |
| **Encoding** | UTF-8 |
| **API Style** | RESTful |

---

## Authentication

All endpoints require a valid Bearer JWT token in the `Authorization` header.

```
Authorization: Bearer <jwt_token>
```

JWT tokens are issued by the authentication service with:
- **Expiry**: 1 hour (access token), 30 days (refresh token)
- **Claims**: `user_id`, `exp`, `iat`, `scope`
- **Algorithm**: RS256

Server-to-server integrations use API keys with the `X-API-Key` header (rate limit: 1,000 req/min).

---

## Rate Limiting

| Client Type | Limit | Window | Header Returned |
|-------------|-------|--------|----------------|
| Authenticated user (JWT) | 100 requests | 1 minute | `X-RateLimit-Remaining` |
| Server API key | 1,000 requests | 1 minute | `X-RateLimit-Remaining` |
| Unauthenticated IP | 20 requests | 1 minute | `X-RateLimit-Remaining` |
| Group endpoint (per user) | 10 requests | 1 minute | `X-RateLimit-Remaining` |

When rate limit is exceeded, the API returns `HTTP 429` with a `Retry-After` header.

---

## Common Request Headers

| Header | Required | Description |
|--------|----------|-------------|
| `Authorization` | ✅ | `Bearer <jwt_token>` |
| `Content-Type` | For POST | `application/json` |
| `Accept` | — | `application/json` (default) |
| `X-Request-ID` | Recommended | Client-generated UUID for request tracing |
| `X-API-Key` | For server auth | Alternative to Bearer token for server-to-server |

---

## Common Response Format

### Success Response

```json
{
  "request_id": "req_01HXZ789ABC",
  "data": { ... },
  "meta": {
    "total": 20,
    "model_version": "ranking_v2.4.1",
    "latency_ms": 42,
    "cache_hit": false,
    "experiment_variants": {
      "ranking_model": "treatment_a"
    }
  }
}
```

### Recommendation Item

All recommendation endpoints return an array of `RecommendationItem`:

```json
{
  "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
  "name": "Pho Saigon House",
  "score": 0.92,
  "rank": 1,
  "distance_km": 1.2,
  "primary_cuisine": "vietnamese",
  "cuisine_types": ["vietnamese", "asian", "noodles"],
  "price_tier": "$$",
  "avg_rating": 4.3,
  "total_reviews": 1842,
  "is_open_now": true,
  "photo_url": "https://cdn.example.com/restaurants/rst_3b7c9e/photo_1.jpg",
  "address": "123 Nguyen Hue Boulevard, District 1",
  "lat": 10.7769,
  "lng": 106.7009,
  "ambiance_tags": ["casual", "family-friendly"],
  "dietary_highlights": ["halal", "vegetarian_options"],
  "reason": "Based on your love of Vietnamese cuisine"
}
```

---

## Error Handling

### Error Response Format

```json
{
  "error": {
    "code": "INVALID_PARAMETERS",
    "message": "Query parameter 'radius_km' must be between 1 and 50.",
    "details": {
      "field": "radius_km",
      "provided_value": 100,
      "valid_range": [1, 50]
    }
  },
  "request_id": "req_01HXZ789ABC",
  "timestamp": "2024-03-15T14:32:07.123Z"
}
```

### HTTP Status Codes

| HTTP Status | Error Code | Description |
|-------------|-----------|-------------|
| `400 Bad Request` | `INVALID_PARAMETERS` | Missing required param or out-of-range value |
| `401 Unauthorized` | `UNAUTHORIZED` | Missing, invalid, or expired JWT token |
| `403 Forbidden` | `FORBIDDEN` | Valid token but insufficient permissions |
| `404 Not Found` | `RESTAURANT_NOT_FOUND` | Specified `restaurant_id` does not exist |
| `429 Too Many Requests` | `RATE_LIMIT_EXCEEDED` | Rate limit exceeded |
| `500 Internal Server Error` | `INTERNAL_ERROR` | Unexpected server error (with fallback) |
| `503 Service Unavailable` | `RECOMMENDATION_ENGINE_TIMEOUT` | Engine exceeded latency budget; fallback returned |
| `503 Service Unavailable` | `FEATURE_STORE_UNAVAILABLE` | Feature store unreachable; fallback returned |

---

## Endpoints

### GET /api/v1/recommendations/homepage

Returns personalized recommendations for the user's home feed.

**SLA**: p50: 50ms, p99: 200ms

#### Request

```
GET /api/v1/recommendations/homepage?limit=20&lat=10.7769&lng=106.7009&radius_km=5
Authorization: Bearer <token>
```

#### Query Parameters

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `limit` | integer | 20 | — | Number of recommendations (1–50) |
| `offset` | integer | 0 | — | Pagination offset |
| `lat` | float | — | — | User latitude; falls back to profile location |
| `lng` | float | — | — | User longitude |
| `radius_km` | float | 5.0 | — | Search radius in km (1–50) |
| `open_now` | boolean | false | — | Filter to only open restaurants |
| `exclude_visited` | boolean | false | — | Exclude recently visited restaurants |

#### Response (200 OK)

```json
{
  "request_id": "req_01HXZ789ABC",
  "data": {
    "recommendations": [
      {
        "restaurant_id": "rst_3b7c9e1a2f4d5e6b",
        "name": "Pho Saigon House",
        "score": 0.92,
        "rank": 1,
        "distance_km": 1.2,
        "primary_cuisine": "vietnamese",
        "cuisine_types": ["vietnamese", "asian", "noodles"],
        "price_tier": "$$",
        "avg_rating": 4.3,
        "total_reviews": 1842,
        "is_open_now": true,
        "photo_url": "https://cdn.example.com/restaurants/rst_3b7c9e/photo_1.jpg",
        "address": "123 Nguyen Hue Boulevard, District 1",
        "lat": 10.7769,
        "lng": 106.7009,
        "ambiance_tags": ["casual", "family-friendly"],
        "dietary_highlights": ["halal", "vegetarian_options"],
        "reason": "Based on your love of Vietnamese cuisine"
      }
    ]
  },
  "meta": {
    "total": 20,
    "model_version": "ranking_v2.4.1",
    "latency_ms": 42,
    "cache_hit": false,
    "experiment_variants": {
      "ranking_model": "treatment_a"
    }
  }
}
```

---

### GET /api/v1/recommendations/nearby

Returns top-rated and personalized nearby restaurants based on the user's current location.

**SLA**: p50: 40ms, p99: 150ms

#### Request

```
GET /api/v1/recommendations/nearby?lat=10.7769&lng=106.7009&radius_km=3&open_now=true
Authorization: Bearer <token>
```

#### Query Parameters

| Parameter | Type | Default | Required | Description |
|-----------|------|---------|----------|-------------|
| `lat` | float | — | ✅ | User latitude |
| `lng` | float | — | ✅ | User longitude |
| `radius_km` | float | 3.0 | — | Search radius in km (1–50) |
| `limit` | integer | 20 | — | Max results (1–50) |
| `cuisine` | string | — | — | Filter by cuisine type |
| `price_tier` | string | — | — | Filter: `$`, `$$`, `$$$`, `$$$$` |
| `open_now` | boolean | false | — | Only return currently open restaurants |
| `dietary` | string | — | — | Comma-separated: `vegetarian`, `vegan`, `halal`, `gluten_free` |

#### Response (200 OK)

Same structure as homepage endpoint with `"reason": "Near your location"`.

---

### GET /api/v1/recommendations/similar/{restaurant_id}

Returns restaurants similar to a given restaurant.

**SLA**: p50: 30ms, p99: 100ms

#### Request

```
GET /api/v1/recommendations/similar/rst_3b7c9e1a2f4d5e6b?limit=10&lat=10.7769&lng=106.7009
Authorization: Bearer <token>
```

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `restaurant_id` | string | ✅ | Source restaurant ID |

#### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | 10 | Number of similar restaurants (1–20) |
| `lat` | float | — | User location for geo-scoring |
| `lng` | float | — | User location for geo-scoring |

#### Response (200 OK)

```json
{
  "request_id": "req_02HXZ890BCD",
  "data": {
    "source_restaurant_id": "rst_3b7c9e1a2f4d5e6b",
    "recommendations": [
      {
        "restaurant_id": "rst_4c8d0f2b3e5f6a7c",
        "name": "Bun Bo Nam Bo",
        "score": 0.88,
        "rank": 1,
        "similarity_score": 0.91,
        "primary_cuisine": "vietnamese",
        "price_tier": "$$",
        "avg_rating": 4.4,
        "is_open_now": true,
        "distance_km": 0.8,
        "reason": "Similar Vietnamese cuisine"
      }
    ]
  },
  "meta": {
    "total": 10,
    "model_version": "similarity_v1.2.0",
    "latency_ms": 28,
    "cache_hit": true
  }
}
```

---

### GET /api/v1/recommendations/complementary/{restaurant_id}

Returns "People also liked" recommendations for users who interacted with a given restaurant.

**SLA**: p50: 30ms, p99: 100ms

#### Request

```
GET /api/v1/recommendations/complementary/rst_3b7c9e1a2f4d5e6b?limit=10
Authorization: Bearer <token>
```

#### Path Parameters

| Parameter | Type | Required | Description |
|-----------|------|----------|-------------|
| `restaurant_id` | string | ✅ | Source restaurant ID |

#### Query Parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `limit` | integer | 10 | Number of results (1–20) |
| `lat` | float | — | User location for geo-scoring |
| `lng` | float | — | User location for geo-scoring |

---

### POST /api/v1/recommendations/search-rerank

Re-ranks a set of search results using personalization signals.

**SLA**: p50: 60ms, p99: 200ms

#### Request

```
POST /api/v1/recommendations/search-rerank
Authorization: Bearer <token>
Content-Type: application/json
```

#### Request Body

```json
{
  "query": "sushi downtown",
  "candidate_ids": [
    "rst_abc123",
    "rst_def456",
    "rst_ghi789",
    "rst_jkl012"
  ],
  "context": {
    "lat": 10.7769,
    "lng": 106.7009,
    "session_id": "sess_7e2f1a3b4c5d6e7f"
  },
  "limit": 10
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `query` | string | ✅ | Original search query |
| `candidate_ids` | string[] | ✅ | Restaurant IDs to re-rank (max 200) |
| `context.lat` | float | — | User location |
| `context.lng` | float | — | User location |
| `context.session_id` | string | — | Session ID for personalization context |
| `limit` | integer | — | Max results to return (default: all) |

#### Response (200 OK)

```json
{
  "request_id": "req_03HXZ901CDE",
  "data": {
    "query": "sushi downtown",
    "recommendations": [
      {
        "restaurant_id": "rst_def456",
        "name": "Sakura Sushi Bar",
        "score": 0.89,
        "rank": 1,
        "original_rank": 2,
        "primary_cuisine": "japanese",
        "avg_rating": 4.6,
        "price_tier": "$$$",
        "is_open_now": true,
        "distance_km": 0.5
      }
    ]
  },
  "meta": {
    "total": 4,
    "model_version": "rerank_v1.1.0",
    "latency_ms": 55,
    "cache_hit": false
  }
}
```

---

### POST /api/v1/recommendations/group

Generates recommendations for group dining by aggregating preferences of multiple users.

**SLA**: p50: 80ms, p99: 250ms

#### Request

```
POST /api/v1/recommendations/group
Authorization: Bearer <token>
Content-Type: application/json
```

#### Request Body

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
    "radius_km": 5.0,
    "open_now": true
  },
  "limit": 10
}
```

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `user_ids` | string[] | ✅ | User IDs in the group (max 10) |
| `context.lat` | float | — | Meeting location |
| `context.lng` | float | — | Meeting location |
| `context.occasion` | string | — | `business`, `casual`, `celebration`, `date` |
| `context.party_size` | integer | — | Number of people (overrides user_ids count) |
| `constraints.dietary` | string[] | — | Dietary requirements for the whole group |
| `constraints.price_tier_max` | string | — | Maximum price tier |
| `constraints.radius_km` | float | — | Search radius |
| `constraints.open_now` | boolean | — | Filter to open restaurants |
| `limit` | integer | — | Max results (default 10) |

#### Response (200 OK)

```json
{
  "request_id": "req_04HXZ012DEF",
  "data": {
    "group_size": 3,
    "recommendations": [
      {
        "restaurant_id": "rst_xyz789",
        "name": "The Meeting Room Restaurant",
        "score": 0.85,
        "rank": 1,
        "group_compatibility_score": 0.92,
        "primary_cuisine": "international",
        "price_tier": "$$$",
        "avg_rating": 4.5,
        "is_open_now": true,
        "distance_km": 1.1,
        "capacity": { "private_rooms": 2, "total_seats": 120 },
        "reason": "Matches cuisine preferences for all 3 members"
      }
    ]
  },
  "meta": {
    "total": 10,
    "model_version": "group_v1.0.0",
    "latency_ms": 76,
    "cache_hit": false
  }
}
```

---

## SLA Summary

| Endpoint | Method | p50 | p99 | Cache TTL | Notes |
|----------|--------|-----|-----|-----------|-------|
| `/recommendations/homepage` | GET | 50ms | 200ms | Redis: 30min, CDN: 10min | High cache hit rate |
| `/recommendations/nearby` | GET | 40ms | 150ms | Redis: 15min, CDN: 5min | Location-sensitive |
| `/recommendations/similar/{id}` | GET | 30ms | 100ms | Redis: 2h, CDN: 30min | Pre-computable |
| `/recommendations/complementary/{id}` | GET | 30ms | 100ms | Redis: 2h, CDN: 30min | Pre-computable |
| `/recommendations/search-rerank` | POST | 60ms | 200ms | Not cached | Query-specific |
| `/recommendations/group` | POST | 80ms | 250ms | Redis: 15min | Multi-user aggregation |

All SLAs measured at the API Gateway (excluding client network time). Monitored via Prometheus with Grafana alerting on p99 breaches.
