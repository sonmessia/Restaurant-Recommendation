# Module 05 — Serving API

## Table of Contents
1. [API Gateway Design](#api-gateway-design)
2. [Endpoints](#endpoints)
3. [Request & Response Schemas](#request--response-schemas)
4. [Caching Strategy](#caching-strategy)
5. [WebSocket Support](#websocket-support)

---

## API Gateway Design

### Framework: FastAPI

FastAPI is selected for its:
- **Async-first** design (fully compatible with FalkorDB async client, aiohttp, SSE).
- **Automatic OpenAPI docs** (Swagger UI at `/docs`).
- **Pydantic** schema validation with zero additional code.
- **Streaming support** via `StreamingResponse` and `EventSourceResponse`.

### Authentication: JWT

All endpoints (except `/health/check`) require a valid **JWT Bearer token** in the `Authorization` header.

```
Authorization: Bearer <jwt_token>
```

JWT payload structure:
```json
{
  "sub": "user_id_uuid",
  "iat": 1710000000,
  "exp": 1710086400,
  "roles": ["user"],
  "session_id": "session_uuid"
}
```

Tokens are issued by a separate **Auth Service** (OAuth2 / password flow) and validated by middleware using the shared secret.

### Rate Limiting

| Scope | Limit |
|---|---|
| Per authenticated user | 60 requests / minute |
| Per API key (server-to-server) | 600 requests / minute |
| Chat endpoint (POST /api/v1/chat) | 10 requests / minute per user |
| Health check | Unlimited |

Rate limiting is enforced via **Redis** (sliding window algorithm, key: `ratelimit:{user_id}:{endpoint}`).

---

## Endpoints

### `POST /api/v1/chat`

Main chatbot endpoint. Streams a grounded recommendation response via **Server-Sent Events (SSE)**.

- **Auth required**: Yes
- **Rate limit**: 10 req/min per user
- **Response**: `text/event-stream`

---

### `GET /api/v1/recommendations/{user_id}`

Returns pre-computed GNN Top-K recommendations for a user (refreshed nightly).

- **Auth required**: Yes
- **Cache**: FalkorDB `RECOMMENDED_FOR` edges (refreshed nightly by GNN)

---

### `GET /api/v1/recipes/{recipe_id}`

Recipe detail with graph context (ingredients, nutrition tags, restaurant).

- **Auth required**: Yes
- **Cache**: Redis, TTL 1 h

---

### `GET /api/v1/recipes/{recipe_id}/nutrition`

Detailed nutrition information for a recipe from the CRKG.

- **Auth required**: Yes
- **Cache**: Redis, TTL 1 h

---

### `POST /api/v1/users/{user_id}/preferences`

Update user dietary preferences and health conditions. Triggers a pipeline event to update the CRKG.

- **Auth required**: Yes (user can only update their own profile)

---

### `GET /api/v1/health/check`

System health check. Returns status of all downstream dependencies.

- **Auth required**: No

---

## Request & Response Schemas

### `POST /api/v1/chat`

**Request:**
```json
{
  "message": "Suggest something healthy for high blood pressure",
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "stream": true
}
```

**SSE Response (streamed tokens):**
```
data: {"token": "Here"}
data: {"token": " are"}
data: {"token": " some"}
...
data: {"done": true, "full_response": {"recommendations": [{"recipe_id": "r42", "name": "Canh Chua Ca", "reason": "Tagged Low_Sodium (92% confidence) and Heart_Healthy (85% confidence), ideal for hypertension management.", "health_tags": ["Low_Sodium", "Heart_Healthy"], "confidence": 0.92, "allergy_warning": null}], "disclaimer": "This is a food suggestion, not medical advice.", "follow_up_question": "Would you prefer a hot or cold dish?"}}
```

**Non-streaming Response (stream=false):**
```json
{
  "session_id": "550e8400-e29b-41d4-a716-446655440000",
  "recommendations": [
    {
      "recipe_id": "r42",
      "name": "Canh Chua Ca",
      "reason": "Tagged Low_Sodium (92% confidence) and Heart_Healthy (85% confidence), ideal for hypertension management.",
      "health_tags": ["Low_Sodium", "Heart_Healthy"],
      "confidence": 0.92,
      "allergy_warning": null
    }
  ],
  "disclaimer": "This is a food suggestion, not medical advice.",
  "follow_up_question": "Would you prefer a hot or cold dish?",
  "latency_ms": 1240
}
```

**Response Fields:**

| Field | Type | Description |
|---|---|---|
| `session_id` | UUID | Conversation session identifier |
| `recommendations[].recipe_id` | String | Recipe identifier (verifiable in FalkorDB) |
| `recommendations[].name` | String | Recipe display name |
| `recommendations[].reason` | String | Explanation citing health tags |
| `recommendations[].health_tags` | String[] | Applicable nutrition tags |
| `recommendations[].confidence` | Float | Tag confidence (0–1) |
| `recommendations[].allergy_warning` | String (nullable) | Allergy notice if applicable |
| `disclaimer` | String (nullable) | Medical/dietary disclaimer |
| `follow_up_question` | String (nullable) | Optional clarifying question |
| `latency_ms` | Integer | Total server-side processing time in milliseconds |

---

### `GET /api/v1/recommendations/{user_id}`

**Response:**
```json
{
  "user_id": "u123",
  "generated_at": "2024-09-01T02:30:00Z",
  "model_version": "gcn-v3.2-20240901",
  "recommendations": [
    {
      "recipe_id": "r42",
      "name": "Canh Chua Ca",
      "cuisine": "Vietnamese",
      "price": 55000,
      "nds_score": 82.5,
      "preference_score": 0.87,
      "health_score": 0.93,
      "combined_score": 0.896,
      "health_tags": ["Low_Sodium", "Heart_Healthy"],
      "image_url": "https://cdn.example.com/recipes/r42.jpg"
    }
  ],
  "total": 50
}
```

---

### `GET /api/v1/recipes/{recipe_id}`

**Response:**
```json
{
  "recipe_id": "r42",
  "name": "Canh Chua Ca",
  "description": "Classic Vietnamese sweet and sour fish soup",
  "cuisine": "Vietnamese",
  "preparation_time_minutes": 30,
  "price": 55000,
  "nds_score": 82.5,
  "popularity_score": 0.76,
  "image_url": "https://cdn.example.com/recipes/r42.jpg",
  "health_tags": [
    {"name": "Low_Sodium",    "confidence": 0.92},
    {"name": "Heart_Healthy", "confidence": 0.85}
  ],
  "ingredients": [
    {"name": "Tomato",   "quantity": 100.0, "unit": "g"},
    {"name": "Tamarind", "quantity": 20.0,  "unit": "g"},
    {"name": "Fish",     "quantity": 150.0, "unit": "g"}
  ],
  "available_at": [
    {"restaurant_id": "rst01", "restaurant_name": "Nhà Hàng Sài Gòn", "price": 55000}
  ]
}
```

---

### `GET /api/v1/recipes/{recipe_id}/nutrition`

**Response:**
```json
{
  "recipe_id": "r42",
  "name": "Canh Chua Ca",
  "serving_size_g": 350,
  "nutrition_per_serving": {
    "calories":      120.5,
    "protein_g":       8.2,
    "fat_g":           2.1,
    "carbohydrates_g": 15.0,
    "sodium_mg":      180.0,
    "fiber_g":          3.5,
    "sugar_g":          4.2,
    "cholesterol_mg":  35.0,
    "vitamin_c_mg":    18.0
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

### `POST /api/v1/users/{user_id}/preferences`

**Request:**
```json
{
  "health_conditions":    ["hypertension"],
  "dietary_restrictions": ["halal"],
  "favourite_cuisines":   ["Vietnamese", "Japanese"],
  "known_allergies":      ["shellfish"],
  "spice_tolerance":       3
}
```

**Response:**
```json
{
  "user_id": "u123",
  "updated_at": "2024-09-15T10:30:00Z",
  "message": "Preferences updated. Your recommendations will refresh within 5 minutes."
}
```

---

### `GET /api/v1/health/check`

**Response (healthy):**
```json
{
  "status": "healthy",
  "timestamp": "2024-09-15T10:30:00Z",
  "components": {
    "falkordb":   {"status": "healthy", "latency_ms": 2},
    "postgresql": {"status": "healthy", "latency_ms": 5},
    "redis":      {"status": "healthy", "latency_ms": 1},
    "openai_api": {"status": "healthy", "latency_ms": 320},
    "cocoindex":  {"status": "healthy", "latency_ms": 8}
  }
}
```

**Response (degraded):**
```json
{
  "status": "degraded",
  "timestamp": "2024-09-15T10:30:00Z",
  "components": {
    "falkordb":   {"status": "healthy",  "latency_ms": 2},
    "openai_api": {"status": "degraded", "latency_ms": 4500, "note": "High latency"}
  }
}
```

---

### Error Responses

| HTTP Code | Code | Description |
|---|---|---|
| 400 | `INVALID_REQUEST` | Missing or malformed request body |
| 401 | `UNAUTHORIZED` | Missing or invalid JWT |
| 403 | `FORBIDDEN` | User cannot access this resource |
| 404 | `NOT_FOUND` | Recipe or user not found |
| 429 | `RATE_LIMITED` | Too many requests |
| 500 | `INTERNAL_ERROR` | Unexpected server error |
| 503 | `SERVICE_UNAVAILABLE` | FalkorDB or GPT-4o unreachable |

**Error format:**
```json
{
  "error": {
    "code": "RATE_LIMITED",
    "message": "Too many requests. Retry after 30 seconds.",
    "retry_after_seconds": 30
  }
}
```

---

## Caching Strategy

| Data Type | Cache Location | TTL | Notes |
|---|---|---|---|
| GNN Top-K recommendations | FalkorDB `RECOMMENDED_FOR` edges | Refreshed nightly | No Redis layer; query directly |
| Recipe details | Redis | 1 hour | Key: `recipe:{recipe_id}` |
| Nutrition info | Redis | 1 hour | Key: `nutrition:{recipe_id}` |
| Frequent Cypher results | Redis | 1 hour | Key: hash of Cypher query + params |
| User preferences | Redis | 5 minutes | Key: `user_prefs:{user_id}` |
| LLM / chat responses | **NOT cached** | — | Every conversation is personalised |

### Cache Invalidation

- Recipe or nutrition cache is invalidated when a CocoIndex pipeline event updates that recipe in FalkorDB (via pub/sub event from the pipeline service).
- User preferences cache is invalidated immediately on `POST /api/v1/users/{user_id}/preferences`.

---

## WebSocket Support

For clients that prefer persistent connections over SSE, the chat endpoint also supports **WebSocket**:

```
WS /api/v1/ws/chat?token=<jwt_token>
```

**Client → Server message:**
```json
{"type": "message", "content": "What's a good low-carb dinner?", "session_id": "s456"}
```

**Server → Client messages (streamed):**
```json
{"type": "token",    "content": "Here"}
{"type": "token",    "content": " are"}
{"type": "done",     "recommendations": [...], "latency_ms": 1180}
```

**Connection lifecycle:**
- Connection established → server sends `{"type": "connected", "session_id": "s456"}`.
- Idle for > 5 minutes → server sends `{"type": "timeout"}` and closes connection.
- JWT expiry → server sends `{"type": "auth_expired"}` and closes connection.
