# System Overview — Restaurant Recommendation v2

## Table of Contents
1. [Introduction](#introduction)
2. [Why Knowledge Graph?](#why-knowledge-graph)
3. [Architecture at a Glance](#architecture-at-a-glance)
4. [Three System Flows](#three-system-flows)
5. [Component Diagram](#component-diagram)
6. [Microservices Architecture](#microservices-architecture)
7. [Latency Analysis](#latency-analysis)

---

## Introduction

The v2 architecture of the Restaurant Recommendation System moves beyond traditional collaborative filtering and content-based filtering. It adopts a **Knowledge Graph + Graph-RAG + GNN + AI Agent** stack, enabling:

- Deep semantic understanding of food, nutrition, and user health.
- Graph-aware, explainable recommendations.
- A conversational AI Waiter experience grounded in structured knowledge — no hallucinations.

---

## Why Knowledge Graph?

| Approach | Limitation | v2 Solution |
|---|---|---|
| Collaborative Filtering | Cold-start, no semantic reasoning | GNN embeddings on CRKG |
| Content-based Filtering | Limited feature expressiveness | Rich graph edges (CONTAINS, HAS_TAG, …) |
| Pure LLM (ChatGPT) | Hallucination, no real-time menu data | Graph-RAG: LLM grounded in FalkorDB |
| Traditional RAG | Flat vector search, loses graph relations | Graph-RAG preserves subgraph structure |

The **Culinary Recipe Knowledge Graph (CRKG)** stored in FalkorDB encodes multi-hop relationships between users, recipes, ingredients, nutrition tags, restaurants, and dietary restrictions, enabling reasoning that flat vectors cannot express.

---

## Architecture at a Glance

```mermaid
flowchart TB
    subgraph DataLayer["Data & Indexing Layer"]
        PG[(PostgreSQL\nRaw Data)]
        CI[CocoIndex\nPipeline]
        FDB[(FalkorDB\nCRKG)]
    end

    subgraph GNNLayer["Offline GNN Core (Nightly)"]
        PyG[PyTorch Geometric\nGCN Training]
        EMB[User & Recipe\nEmbeddings 128d]
    end

    subgraph AgentLayer["Real-time AI Agent"]
        CI2[CocoIndex\nRetrieval]
        LC[LangChain\nOrchestrator]
        GPT[GPT-4o\nLLM]
    end

    subgraph Serving["Serving Layer"]
        API[FastAPI\nGateway]
        APP[Client\nApplication]
    end

    PG -->|CDC| CI
    CI -->|Triplets| FDB
    FDB -->|Graph Export| PyG
    PyG --> EMB
    EMB -->|Top-K edges| FDB

    APP -->|User Query| API
    API --> CI2
    CI2 -->|Cypher Query| FDB
    FDB -->|Subgraph| CI2
    CI2 -->|Structured Context| LC
    LC -->|Constrained Prompt| GPT
    GPT -->|Grounded Response| API
    API -->|SSE Stream| APP
```

---

## Three System Flows

### Flow 1 — Data Pipeline (Continuous)

Raw data (restaurants, recipes, customers) enters **PostgreSQL**. **CocoIndex** listens to changes via CDC, calls an LLM to extract nutritional components, converts them to graph triplets, and writes **Nodes + Edges** into **FalkorDB**, building the CRKG.

### Flow 2 — Offline GNN Core (Nightly Batch)

**PyTorch Geometric** extracts the heterogeneous graph from FalkorDB, runs GCN message passing, optimises a **multi-task loss** (preference prediction + NDS health score), and writes **Top-K Candidate Recipes** per user back into FalkorDB as `RECOMMENDED_FOR` edges.

### Flow 3 — Real-time Graph-RAG (< 2 s end-to-end)

A customer sends a natural-language query to the chatbot. **CocoIndex** detects the intent, issues a **Cypher query** against FalkorDB, retrieves candidate recipes and their subgraphs, serialises the subgraph into structured text, and injects it into a **constrained prompt** for **GPT-4o**. The model returns a grounded recommendation without hallucination.

---

## Component Diagram

```mermaid
graph LR
    PG[(PostgreSQL)] -->|CDC events| CI
    CI[CocoIndex] -->|Triplets\nNodes+Edges| FDB[(FalkorDB\nCRKG)]
    FDB -->|HeteroGraph| PyG[PyG GCN]
    PyG -->|Top-K Recommendations| FDB
    FDB -->|Subgraph| CI
    CI -->|Graph Context| LC[LangChain]
    LC -->|Prompt| GPT[GPT-4o]
    GPT -->|Response| LC
    LC -->|Answer| API[FastAPI]
```

---

## Microservices Architecture

| Service | Responsibility | Tech |
|---|---|---|
| **data-pipeline-service** | CDC listener, CocoIndex pipeline, triplet ingestion | Python, CocoIndex |
| **graph-db-service** | FalkorDB host, Cypher query interface | FalkorDB (Docker) |
| **gnn-training-service** | Nightly GCN training, embedding computation | Python, PyTorch, PyG |
| **ai-agent-service** | Graph-RAG retrieval, prompt assembly, GPT-4o call | Python, LangChain, CocoIndex |
| **serving-api** | REST + WebSocket gateway, auth, rate limiting | Python, FastAPI |
| **cache-service** | Short-TTL query cache | Redis |
| **raw-data-store** | Persistent relational storage | PostgreSQL |

Each service communicates via internal HTTP/gRPC or message queues; the **serving-api** is the sole public-facing entry point.

---

## Latency Analysis

**Target: < 2 seconds end-to-end for a chatbot response (Flow 3)**

| Step | Component | Target Latency |
|---|---|---|
| API receive + auth | FastAPI | < 20 ms |
| Intent detection | CocoIndex semantic search | < 50 ms |
| Cypher query to FalkorDB | FalkorDB (in-memory) | < 10 ms |
| Subgraph retrieval (2-hop) | FalkorDB | < 30 ms |
| Subgraph serialisation | CocoIndex | < 20 ms |
| Prompt assembly | LangChain | < 10 ms |
| GPT-4o API call (streaming) | OpenAI | 800 ms – 1 400 ms |
| Response streaming to client | FastAPI SSE | 0 ms (concurrent) |
| **Total** | | **~950 ms – 1 550 ms** |

FalkorDB's fully in-memory architecture is the key enabler: graph traversals that would take hundreds of milliseconds on disk-based databases complete in single-digit milliseconds, leaving the GPT-4o round-trip as the dominant latency factor.
