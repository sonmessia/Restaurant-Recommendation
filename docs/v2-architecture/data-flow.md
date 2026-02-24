# Data Flow — Restaurant Recommendation v2

## Table of Contents
1. [Overview](#overview)
2. [Flow 1 — Data Pipeline](#flow-1--data-pipeline)
3. [Flow 2 — Offline GNN Core](#flow-2--offline-gnn-core)
4. [Flow 3 — Real-time Graph-RAG](#flow-3--real-time-graph-rag)
5. [Cross-Flow Error Handling](#cross-flow-error-handling)

---

## Overview

The system operates three distinct data flows:

| Flow | Trigger | Latency Class | Output |
|---|---|---|---|
| Data Pipeline | Continuous (CDC events) | Seconds – minutes | CRKG nodes & edges in FalkorDB |
| Offline GNN Core | Nightly scheduled batch | Hours | Top-K `RECOMMENDED_FOR` edges |
| Real-time Graph-RAG | User chat message | < 2 s | Grounded chatbot response |

---

## Flow 1 — Data Pipeline

### Description

Operational data created or updated in PostgreSQL is automatically reflected in the FalkorDB Knowledge Graph (CRKG) within minutes.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant Op as Operator / App
    participant PG as PostgreSQL
    participant DEB as Debezium (CDC)
    participant CI as CocoIndex Pipeline
    participant LLM as OpenAI LLM<br/>(extraction)
    participant FDB as FalkorDB (CRKG)

    Op->>PG: INSERT / UPDATE recipe, user, ingredient
    PG->>DEB: WAL change event
    DEB->>CI: Change event (table, row data)

    CI->>CI: Classify event type<br/>(recipe | user | ingredient | order)

    alt Recipe or Ingredient
        CI->>LLM: Extract nutrition components<br/>from raw recipe text
        LLM-->>CI: { calories, protein, fat,<br/>sodium, fiber, vitamins, tags[] }
        CI->>CI: Compute NDS score
        CI->>CI: Generate graph triplets<br/>(Recipe)-[:CONTAINS]->(Ingredient)<br/>(Recipe)-[:HAS_TAG]->(NutritionTag)
    else User profile
        CI->>CI: Map health_conditions →<br/>DietaryRestriction nodes
        CI->>CI: Generate triplets:<br/>(User)-[:ALLERGIC_TO]->(Ingredient)
    else Order event
        CI->>CI: Generate triplets:<br/>(User)-[:ORDERED]->(Recipe, rating, timestamp)
        CI->>CI: If rating ≥ 4 → (User)-[:LIKES]->(Recipe)
    end

    CI->>FDB: MERGE nodes + edges (Cypher)<br/>CREATE IF NOT EXISTS, SET properties
    FDB-->>CI: Write acknowledgement

    CI->>CI: Update pipeline metrics<br/>(lag, throughput, error count)
```

### Data Transformations

| Step | Input | Output |
|---|---|---|
| CDC capture | Raw PostgreSQL row | Change event JSON |
| LLM extraction | Recipe text / ingredient list | Nutrition JSON (`calories`, `protein`, `sodium`, …) |
| NDS calculation | Nutrition JSON | Scalar score 0–100 |
| Triplet generation | Nutrition JSON + entity IDs | List of `(subject, predicate, object, properties)` |
| FalkorDB write | Triplet list | Graph nodes + edges |

### Error Handling — Flow 1

| Error Scenario | Handling Strategy |
|---|---|
| LLM API timeout | Retry with exponential backoff (3×); fall back to rule-based extraction |
| FalkorDB write failure | Dead-letter queue; retry on next pipeline run |
| Malformed CDC event | Log + skip; alert on-call if error rate > 1 % |
| Duplicate triplets | `MERGE` Cypher statement prevents duplicates |
| LLM extraction quality low | Confidence < 0.7 → flag for human review |

---

## Flow 2 — Offline GNN Core

### Description

Every night, PyTorch Geometric reads the current CRKG, trains (or fine-tunes) a GCN model with multi-task loss, and writes Top-K recommended recipes per user back into FalkorDB.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant SCH as Scheduler (cron)
    participant GNN as GNN Training Service
    participant FDB as FalkorDB (CRKG)
    participant PyG as PyTorch Geometric
    participant FS as Model Store<br/>(filesystem / S3)

    SCH->>GNN: Trigger nightly job (02:00 UTC)
    GNN->>FDB: Export heterogeneous graph<br/>Cypher: MATCH (n)-[r]->(m) RETURN n,r,m
    FDB-->>GNN: Node lists + edge lists (CSV / tensor)

    GNN->>PyG: Build HeteroData object<br/>(user, recipe, ingredient, nutrition_tag nodes;<br/>LIKES, ORDERED, CONTAINS, HAS_TAG edges)

    PyG->>PyG: Split: 80% train / 10% val / 10% test<br/>(temporal split by interaction timestamp)

    loop Training epochs (default 50)
        PyG->>PyG: GCN forward pass<br/>message passing: aggregate neighbours
        PyG->>PyG: Compute multi-task loss<br/>L = α × L_preference + (1-α) × L_health
        PyG->>PyG: Backward pass + Adam optimiser step
        PyG->>PyG: Log: train loss, val NDCG@10
    end

    PyG->>FS: Save model checkpoint (.pt)
    PyG->>PyG: Inference pass: compute<br/>user_embeddings[N_users × 128]<br/>recipe_embeddings[N_recipes × 128]

    PyG->>PyG: For each user: score all recipes<br/>score = α × preference_score + (1-α) × health_score<br/>Select Top-K (default K=50)

    GNN->>FDB: MERGE (Recipe)-[:RECOMMENDED_FOR {<br/>  preference_score, health_score, combined_score,<br/>  model_version, generated_at}]->(User)<br/>for each (user, top-k recipe) pair

    FDB-->>GNN: Write acknowledgement
    GNN->>GNN: Emit training report<br/>(NDCG@10, Hit@10, Health Coverage Score)
```

### Data Transformations

| Step | Input | Output |
|---|---|---|
| Graph export | FalkorDB CRKG | CSV node/edge files or in-memory tensors |
| HeteroData build | CSV/tensors | `torch_geometric.data.HeteroData` |
| GCN forward | HeteroData | Node embeddings `[N × 128]` |
| Scoring | Embeddings pair | Scalar preference + health scores |
| Top-K selection | Score matrix | `{user_id: [recipe_id, …]}` dict |
| FalkorDB write-back | Top-K dict | `RECOMMENDED_FOR` edges with scores |

### Error Handling — Flow 2

| Error Scenario | Handling Strategy |
|---|---|
| Training diverges (loss NaN) | Checkpoint rollback; alert and skip nightly write |
| FalkorDB export timeout | Retry once; if fails, use previous checkpoint embeddings |
| FalkorDB write-back partial failure | Idempotent MERGE; rerun write-back step only |
| Model degradation detected | NDCG@10 drops > 5 % → alert ML team, keep previous model |

---

## Flow 3 — Real-time Graph-RAG

### Description

A customer sends a natural-language message. Within 2 s, the system returns a grounded, personalized food recommendation with explanations derived from the CRKG — no hallucination.

### Sequence Diagram

```mermaid
sequenceDiagram
    participant User as User (Client App)
    participant API as FastAPI Gateway
    participant Auth as Auth Middleware
    participant CI as CocoIndex Retriever
    participant FDB as FalkorDB (CRKG)
    participant LC as LangChain Orchestrator
    participant GPT as GPT-4o

    User->>API: POST /api/v1/chat<br/>{ "message": "Gợi ý món cho người cao huyết áp?",<br/>  "user_id": "u123", "session_id": "s456" }

    API->>Auth: Validate JWT token
    Auth-->>API: User context { user_id, dietary_restrictions }

    API->>CI: route_query(message, user_context)
    CI->>CI: Semantic intent detection<br/>→ intent: "health_query"<br/>→ entities: ["hypertension", "recommendation"]

    CI->>FDB: Cypher query — fetch user profile<br/>MATCH (u:User {id:"u123"})<br/>RETURN u.health_conditions, u.dietary_restrictions

    FDB-->>CI: user profile data

    CI->>FDB: Cypher query — Top-K candidates<br/>MATCH (r:Recipe)-[:RECOMMENDED_FOR]->(u:User {id:"u123"})<br/>RETURN r ORDER BY r.combined_score DESC LIMIT 10

    FDB-->>CI: candidate recipes []

    CI->>FDB: Cypher subgraph extraction (2-hop)<br/>MATCH (r:Recipe)-[:HAS_TAG]->(t:NutritionTag)<br/>WHERE t.name IN ["Low_Sodium","Heart_Healthy"]<br/>MATCH (r)-[:CONTAINS]->(i:Ingredient)<br/>RETURN r, t, i LIMIT 200 nodes

    FDB-->>CI: Subgraph (recipes + tags + ingredients)

    CI->>CI: Serialise subgraph → structured text<br/>"Recipe: Canh Chua | Tags: Low_Sodium, Heart_Healthy<br/> Ingredients: tomato (100g), tamarind (20g)…"

    CI->>LC: { subgraph_text, user_profile,<br/>  conversation_history, intent }

    LC->>LC: Assemble constrained prompt<br/>(system prompt + context + user query)

    LC->>GPT: Chat completion (streaming)
    GPT-->>LC: Streamed tokens

    LC->>API: Forward streamed tokens
    API->>User: SSE stream (text/event-stream)
```

### Data Transformations

| Step | Input | Output |
|---|---|---|
| Intent detection | Raw user message | `{ intent, entities, filters }` |
| User profile fetch | `user_id` | `{ health_conditions, dietary_restrictions }` |
| Candidate retrieval | `user_id` + GNN Top-K edges | Ranked recipe list |
| Subgraph extraction | Recipe IDs + filters | Nodes + edges JSON |
| Subgraph serialisation | Nodes + edges JSON | Structured plain-text paragraph |
| Prompt assembly | Serialised context + history | Formatted prompt string |
| GPT-4o generation | Prompt | Streaming text tokens |

### Error Handling — Flow 3

| Error Scenario | Handling Strategy |
|---|---|
| GPT-4o API unavailable | Fallback to GPT-3.5-turbo; if both fail, return pre-computed Top-K with template text |
| FalkorDB query timeout (> 100 ms) | Return cached results (Redis, TTL 1 h); log anomaly |
| No GNN candidates for user (cold start) | Use popularity-based fallback: top-rated recipes globally |
| Empty subgraph (no matching tags) | Broaden query to 1-hop; remove health filter; disclose limitation in response |
| JWT invalid / expired | Return 401 immediately; do not call FalkorDB or GPT-4o |
| Toxic / irrelevant user message | Safety classifier check; return polite refusal if flagged |

---

## Cross-Flow Error Handling

```mermaid
flowchart TD
    DLQ[Dead-Letter Queue] -->|Retry after 5 min| CI[CocoIndex Pipeline]
    CI -->|Max retries exceeded| ALERT[PagerDuty Alert]
    
    subgraph FlowFallbacks["Flow Fallbacks"]
        F1[Flow 1 fail → DLQ]
        F2[Flow 2 fail → Keep prev checkpoint]
        F3[Flow 3 fail → Template response]
    end

    F1 --> DLQ
    F2 --> ALERT
    F3 --> ALERT
```

All errors are emitted as structured JSON log events to the ELK stack and trigger Prometheus alert rules when thresholds are exceeded (see `docs/v2-modules/06-observability.md`).
