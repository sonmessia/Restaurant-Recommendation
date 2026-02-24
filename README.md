# Restaurant Recommendation System

Architecture documentation for a Restaurant Recommendation System.

## Status
🚧 Under Development

---

## v2 Architecture — Knowledge Graph + Graph-RAG + GNN + AI Agent

The v2 architecture is built on **FalkorDB (Knowledge Graph)**, **CocoIndex**, **PyTorch Geometric (GNN)**, and **GPT-4o (AI Agent)**. It replaces traditional collaborative/content-based filtering with a graph-aware, hallucination-free chatbot experience.

### Architecture Docs

| Document | Description |
|---|---|
| [System Overview](docs/v2-architecture/system-overview.md) | 3-flow architecture diagram, component layout, latency analysis |
| [Tech Stack](docs/v2-architecture/tech-stack.md) | FalkorDB, CocoIndex, PyG, GPT-4o, LangChain — why each was chosen |
| [Data Flow](docs/v2-architecture/data-flow.md) | Sequence diagrams for all 3 system flows |
| [Graph-RAG Pipeline](docs/v2-architecture/graph-rag-pipeline.md) | Deep dive into the Graph-RAG retrieval and prompt design |

### Module Docs

| Document | Description |
|---|---|
| [01 — Data Layer](docs/v2-modules/01-data-layer.md) | PostgreSQL schemas, CocoIndex CDC pipeline, data quality |
| [02 — Knowledge Graph](docs/v2-modules/02-knowledge-graph.md) | CRKG design, FalkorDB config, Cypher query patterns |
| [03 — GNN Engine](docs/v2-modules/03-gnn-recommendation-engine.md) | GCN architecture, multi-task loss, training pipeline |
| [04 — AI Agent](docs/v2-modules/04-ai-agent.md) | AI Waiter chatbot, intent classification, LangChain integration |
| [05 — Serving API](docs/v2-modules/05-serving-api.md) | FastAPI endpoints, caching strategy, WebSocket support |
| [06 — Observability](docs/v2-modules/06-observability.md) | Metrics, ML monitoring, alerting, Grafana dashboards |

### Schema Docs

| Document | Description |
|---|---|
| [CRKG Graph Schema](docs/v2-schemas/crkg-graph-schema.md) | Complete node/edge schema for the Knowledge Graph |
| [Recipe Catalog](docs/v2-schemas/recipe-catalog.md) | Recipe JSON schema, nutrition facts, NDS formula |
| [User Profile](docs/v2-schemas/user-profile.md) | User profile JSON schema, segments, health priority score |
| [Nutrition Tags](docs/v2-schemas/nutrition-tags.md) | Full tag taxonomy, thresholds, LLM extraction process |

### API Docs

| Document | Description |
|---|---|
| [API Specification](docs/v2-api/api-specification.md) | All endpoints, request/response examples, WebSocket protocol, error codes |
