# API Specification — Restaurant Recommendation v2

## Table of Contents
1. [Overview](#overview)
2. [Authentication](#authentication)
3. [Rate Limiting](#rate-limiting)
4. [Base URL & Versioning](#base-url--versioning)
5. [Endpoints](#endpoints)
   - [POST /api/v1/chat](#post-apiv1chat)
   - [GET /api/v1/recommendations/{user_id}](#get-apiv1recommendationsuser_id)
   - [GET /api/v1/recipes/{recipe_id}](#get-apiv1recipesrecipe_id)
   - [GET /api/v1/recipes/{recipe_id}/nutrition](#get-apiv1recipesrecipe_idnutrition)
   - [POST /api/v1/users/{user_id}/preferences](#post-apiv1usersuser_idpreferences)
   - [GET /api/v1/health/check](#get-apiv1healthcheck)
6. [WebSocket Protocol](#websocket-protocol)
7. [Error Codes](#error-codes)
8. [Changelog](#changelog)

---

## Overview

The Restaurant Recommendation v2 API is a **RESTful + WebSocket** API built with FastAPI. It exposes:
- A **streaming chatbot** endpoint (SSE and WebSocket) for the AI Waiter experience.
- Pre-computed **GNN recommendation** retrieval.
- **Recipe detail** and nutrition endpoints backed by FalkorDB.
- **User preference** management.

All responses are `application/json` unless otherwise noted. The chat endpoint uses `text/event-stream` (SSE) or WebSocket.

---

## Authentication

All endpoints (except `/api/v1/health/check`) require a **JWT Bearer token**.

### Obtaining a Token

```
POST /auth/token
Content-Type: application/x-www-form-urlencoded

grant_type=password&username=<email>&password=<password>
```

**Response:**
```json
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9…",
  "token_type": "bearer",
  "expires_in": 86400
}
```

### Using the Token

```
Authorization: Bearer <access_token>
```

### JWT Payload

```json
{
  "sub": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "iat": 1710000000,
  "exp": 1710086400,
  "roles": ["user"],
  "session_id": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## Rate Limiting

| Scope | Limit | Window |
|---|---|---|
| Per authenticated user (all endpoints) | 60 requests | 1 minute |
| POST /api/v1/chat | 10 requests | 1 minute |
| Per API key (server-to-server) | 600 requests | 1 minute |

**Rate limit headers returned on every response:**

```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 55
X-RateLimit-Reset: 1710000060
```

When the limit is exceeded:

```
HTTP 429 Too Many Requests
Retry-After: 30

{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Retry after 30 seconds.",
    "retry_after_seconds": 30
  }
}
```

---

## Base URL & Versioning

| Environment | Base URL |
|---|---|
| Production | `https://api.restaurant-rec.example.com` |
| Staging | `https://api-staging.restaurant-rec.example.com` |
| Local Dev | `http://localhost:8000` |

All endpoints are versioned under `/api/v1/`.

---

## Endpoints

---

### POST /api/v1/chat

Stream a grounded food recommendation from the AI Waiter chatbot.

**Auth**: Required  
**Rate limit**: 10 req/min per user  
**Content-Type**: `application/json`  
**Response**: `text/event-stream` (when `stream=true`) or `application/json`

#### Request Body

```json
{
  "message":    "Suggest something healthy for high blood pressure",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "stream":     true
}
```

| Field | Type | Required | Description |
|---|---|---|---|
| `message` | String | Yes | User's natural-language query |
| `session_id` | UUID | Yes | Conversation session identifier |
| `stream` | Boolean | No | Default `true`. Set `false` for non-streaming JSON response |

#### SSE Response (stream=true)

```
Content-Type: text/event-stream
Cache-Control: no-cache
Connection: keep-alive

data: {"token": "Here"}

data: {"token": " are"}

data: {"token": " my"}

data: {"token": " recommendations:"}

data: {"done": true, "full_response": {"recommendations": [{"recipe_id": "550e8400-e29b-41d4-a716-446655440042", "name": "Canh Chua Ca", "reason": "Labelled Low_Sodium (92% confidence) and Heart_Healthy (85% confidence), ideal for managing hypertension.", "health_tags": ["Low_Sodium", "Heart_Healthy"], "confidence": 0.92, "allergy_warning": null}], "disclaimer": "This is nutritional guidance, not medical advice.", "follow_up_question": "Would you prefer a soup or a main course?", "latency_ms": 1240}}
```

#### JSON Response (stream=false)

```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "recommendations": [
    {
      "recipe_id":     "550e8400-e29b-41d4-a716-446655440042",
      "name":          "Canh Chua Ca",
      "reason":        "Labelled Low_Sodium (92% confidence) and Heart_Healthy (85% confidence), ideal for managing hypertension.",
      "health_tags":   ["Low_Sodium", "Heart_Healthy"],
      "confidence":     0.92,
      "allergy_warning": null
    },
    {
      "recipe_id":     "660e8400-e29b-41d4-a716-446655440099",
      "name":          "Rau Muong Xao Toi",
      "reason":        "Stir-fried morning glory is High_Fiber (78% confidence) and Low_Sodium (91% confidence).",
      "health_tags":   ["High_Fiber", "Low_Sodium"],
      "confidence":     0.91,
      "allergy_warning": null
    }
  ],
  "disclaimer":          "This is nutritional guidance, not medical advice.",
  "follow_up_question":  "Would you prefer a soup or a main course?",
  "latency_ms":          1240
}
```

---

### GET /api/v1/recommendations/{user_id}

Retrieve pre-computed GNN Top-K recommendations for a user.

**Auth**: Required (user can only access their own recommendations unless admin)  
**Cache**: FalkorDB `RECOMMENDED_FOR` edges (refreshed nightly)

#### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `user_id` | UUID | Target user identifier |

#### Query Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `k` | Integer | `20` | Number of recommendations to return (max 50) |
| `min_health_score` | Float | `0.0` | Minimum health score filter |

#### Request

```
GET /api/v1/recommendations/a1b2c3d4-e5f6-7890-abcd-ef1234567890?k=5
Authorization: Bearer <token>
```

#### Response

```json
{
  "user_id":       "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "generated_at":  "2024-09-01T02:30:00Z",
  "model_version": "gcn-v3.2-20240901",
  "recommendations": [
    {
      "recipe_id":        "550e8400-e29b-41d4-a716-446655440042",
      "name":             "Canh Chua Ca",
      "cuisine":          "Vietnamese",
      "price":            55000,
      "nds_score":        82.5,
      "preference_score":  0.87,
      "health_score":      0.93,
      "combined_score":    0.896,
      "health_tags":      ["Low_Sodium", "Heart_Healthy"],
      "image_url":        "https://cdn.example.com/recipes/canh-chua-ca.jpg"
    }
  ],
  "total": 5
}
```

---

### GET /api/v1/recipes/{recipe_id}

Recipe detail with full graph context.

**Auth**: Required  
**Cache**: Redis, TTL 1 h

#### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `recipe_id` | UUID | Recipe identifier |

#### Response

```json
{
  "recipe_id":          "550e8400-e29b-41d4-a716-446655440042",
  "name":               "Canh Chua Ca",
  "description":        "Classic Vietnamese sweet and sour fish soup with tomatoes, tamarind, and fresh herbs.",
  "cuisine":            "Vietnamese",
  "preparation_time_minutes": 30,
  "price":              55000,
  "nds_score":          82.5,
  "popularity_score":    0.76,
  "image_url":          "https://cdn.example.com/recipes/canh-chua-ca.jpg",
  "health_tags": [
    { "name": "Low_Sodium",    "confidence": 0.92 },
    { "name": "Heart_Healthy", "confidence": 0.85 }
  ],
  "dietary_tags": ["halal", "gluten_free"],
  "ingredients": [
    { "name": "Tomato",    "quantity": 100.0, "unit": "g" },
    { "name": "Tamarind",  "quantity":  20.0, "unit": "g" },
    { "name": "Catfish",   "quantity": 150.0, "unit": "g" }
  ],
  "available_at": [
    {
      "restaurant_id":   "rst-001",
      "restaurant_name": "Nhà Hàng Sài Gòn",
      "price":           55000,
      "available":       true
    }
  ]
}
```

---

### GET /api/v1/recipes/{recipe_id}/nutrition

Detailed nutrition information for a recipe.

**Auth**: Required  
**Cache**: Redis, TTL 1 h

#### Response

```json
{
  "recipe_id":    "550e8400-e29b-41d4-a716-446655440042",
  "name":         "Canh Chua Ca",
  "serving_size_g": 350,
  "nutrition_per_serving": {
    "calories":         120.5,
    "protein_g":          8.2,
    "fat_g":              2.1,
    "saturated_fat_g":    0.5,
    "carbohydrates_g":   15.0,
    "sugar_g":            4.2,
    "fiber_g":            3.5,
    "sodium_mg":        180.0,
    "cholesterol_mg":    35.0,
    "vitamin_c_mg":      18.0,
    "calcium_mg":        42.0,
    "iron_mg":            1.8
  },
  "nds_score": 82.5,
  "nds_breakdown": {
    "protein_contribution":  0.37,
    "fiber_contribution":    0.28,
    "vitamin_contribution":  0.25,
    "sodium_penalty":       -0.08
  },
  "health_tags": ["Low_Sodium", "Heart_Healthy", "High_Fiber"]
}
```

---

### POST /api/v1/users/{user_id}/preferences

Update user dietary preferences and health profile.

**Auth**: Required (users can only update their own profile)

#### Path Parameters

| Parameter | Type | Description |
|---|---|---|
| `user_id` | UUID | Target user identifier |

#### Request Body

```json
{
  "health_conditions":    ["hypertension"],
  "dietary_restrictions": ["halal"],
  "favourite_cuisines":   ["Vietnamese", "Japanese"],
  "known_allergies": [
    { "ingredient_name": "Shellfish", "severity": "severe" }
  ],
  "spice_tolerance":  3,
  "sweet_preference": 3
}
```

#### Response

```json
{
  "user_id":    "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "updated_at": "2024-09-15T10:30:00Z",
  "message":    "Preferences updated. Your recommendations will refresh within 5 minutes."
}
```

---

### GET /api/v1/health/check

System health check. No authentication required.

#### Response (healthy)

```json
{
  "status":    "healthy",
  "timestamp": "2024-09-15T10:30:00Z",
  "components": {
    "falkordb":   { "status": "healthy", "latency_ms": 2 },
    "postgresql": { "status": "healthy", "latency_ms": 5 },
    "redis":      { "status": "healthy", "latency_ms": 1 },
    "openai_api": { "status": "healthy", "latency_ms": 320 },
    "cocoindex":  { "status": "healthy", "latency_ms": 8 }
  }
}
```

#### Response (degraded)

```json
{
  "status":    "degraded",
  "timestamp": "2024-09-15T10:30:00Z",
  "components": {
    "falkordb":   { "status": "healthy",  "latency_ms": 2 },
    "openai_api": { "status": "degraded", "latency_ms": 4500, "note": "High latency detected" }
  }
}
```

---

## WebSocket Protocol

For clients preferring persistent connections over SSE.

**Endpoint:**
```
WS /api/v1/ws/chat?token=<jwt_token>
```

### Connection Lifecycle

1. Client connects with JWT in query string.
2. Server validates JWT, returns `connected` message.
3. Client sends messages; server streams responses.
4. Connection closes on timeout (5 min idle) or JWT expiry.

### Client → Server Messages

```json
{ "type": "message", "content": "What is a good low-carb dinner?", "session_id": "s456" }
```

### Server → Client Messages

**Token stream:**
```json
{ "type": "token", "content": "Here" }
{ "type": "token", "content": " are" }
```

**Completion:**
```json
{
  "type": "done",
  "recommendations": [
    {
      "recipe_id":   "r99",
      "name":        "Bun Bo Nam Bo",
      "reason":      "Low_Carb (80% confidence) with only 18g net carbs per serving.",
      "health_tags": ["Low_Carb", "High_Protein"],
      "confidence":   0.80,
      "allergy_warning": null
    }
  ],
  "latency_ms": 1180
}
```

**System events:**
```json
{ "type": "connected",    "session_id": "s456" }
{ "type": "timeout",      "message": "Session expired due to inactivity." }
{ "type": "auth_expired", "message": "JWT token has expired. Please re-authenticate." }
```

---

## Error Codes

| HTTP Status | Code | Description |
|---|---|---|
| 400 | `INVALID_REQUEST` | Missing or malformed request body |
| 401 | `UNAUTHORIZED` | Missing, invalid, or expired JWT |
| 403 | `FORBIDDEN` | Authenticated but not authorised for this resource |
| 404 | `NOT_FOUND` | Recipe, user, or resource not found |
| 422 | `VALIDATION_ERROR` | Request body failed schema validation |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
| 503 | `SERVICE_UNAVAILABLE` | FalkorDB, CocoIndex, or OpenAI unreachable |

### Error Response Format

```json
{
  "error": {
    "code":    "NOT_FOUND",
    "message": "Recipe with ID 'xyz' was not found.",
    "details": { "recipe_id": "xyz" }
  }
}
```

---

## Changelog

| Version | Date | Changes |
|---|---|---|
| v1.0 | 2024-09-01 | Initial release: chat, recommendations, recipes, user preferences, health check |
| v1.1 | 2024-10-01 | Added WebSocket support for chat endpoint |
| v1.2 | 2024-11-01 | Added `min_health_score` filter to recommendations endpoint |
