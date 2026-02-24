# Module 04 — AI Agent (AI Waiter Chatbot)

## Table of Contents
1. [Architecture Overview](#architecture-overview)
2. [Conversation Flow](#conversation-flow)
3. [Intent Classification](#intent-classification)
4. [Graph-RAG Retrieval](#graph-rag-retrieval)
5. [Prompt Engineering](#prompt-engineering)
6. [LangChain Integration](#langchain-integration)
7. [Anti-Hallucination Strategy](#anti-hallucination-strategy)

---

## Architecture Overview

The **AI Waiter** is a conversational chatbot that helps customers discover food recommendations grounded in the CRKG. It combines Graph-RAG retrieval (CocoIndex + FalkorDB) with GPT-4o generation, orchestrated by LangChain.

```mermaid
flowchart TB
    USER[User Message] --> API[FastAPI\n/api/v1/chat]
    API --> AUTH[Auth Middleware\nJWT Validation]
    AUTH --> INTENT[Intent Classifier\nCocoIndex]
    INTENT --> ROUTER{Route by intent}
    ROUTER -->|recommend / health_query| GRAPH[Graph-RAG\nRetrieval]
    ROUTER -->|ingredient_query| GRAPH
    ROUTER -->|general_chat| LLM_DIRECT[Direct GPT-4o\nno retrieval]
    GRAPH --> FDB[(FalkorDB\nCRKG)]
    FDB --> SERIAL[Subgraph\nSerialiser]
    SERIAL --> CHAIN[LangChain\nOrchestrator]
    LLM_DIRECT --> CHAIN
    CHAIN --> MEM[Conversation Memory]
    CHAIN --> GPT[GPT-4o]
    GPT --> SSE[SSE Stream\nto Client]
```

---

## Conversation Flow

```mermaid
sequenceDiagram
    participant U as User
    participant API as FastAPI
    participant IC as Intent Classifier
    participant GR as Graph-RAG
    participant LC as LangChain
    participant GPT as GPT-4o

    U->>API: "Tôi bị tiểu đường, có món gì ăn được không?"
    API->>IC: classify intent
    IC-->>API: { intent: "health_query", conditions: ["diabetes"] }
    API->>GR: retrieve(user_id, intent, conditions)
    GR->>GR: Cypher: fetch user profile + Top-K + subgraph
    GR-->>API: structured context (serialised subgraph)
    API->>LC: build_chain(context, history, user_query)
    LC->>GPT: constrained prompt (streaming)
    GPT-->>LC: streamed tokens
    LC-->>API: forward tokens
    API-->>U: SSE: { "recommendations": [...] }

    U->>API: "Canh Chua có nhiều calories không?"
    API->>IC: classify intent
    IC-->>API: { intent: "ingredient_query", recipe: "Canh Chua" }
    API->>GR: retrieve(recipe="Canh Chua", detail="nutrition")
    GR-->>API: structured nutrition context
    API->>LC: build_chain(context, history, user_query)
    LC->>GPT: constrained prompt (streaming)
    GPT-->>LC: streamed tokens
    LC-->>API: forward tokens
    API-->>U: SSE: nutrition details
```

---

## Intent Classification

### Intent Categories

| Intent | Description | Example Query |
|---|---|---|
| `recommend` | General dish recommendation | "What do you recommend for dinner?" |
| `health_query` | Health-condition-aware recommendation | "What can I eat with hypertension?" |
| `dietary_query` | Dietary restriction filter | "Show me vegan options" |
| `ingredient_query` | Ingredient or nutrition detail | "Does Pho contain gluten?" |
| `general_chat` | Chitchat / off-topic | "What time do you close?" |

### Intent Routing Rules

```python
INTENT_ROUTES = {
    "recommend":       "graph_rag",
    "health_query":    "graph_rag",
    "dietary_query":   "graph_rag",
    "ingredient_query":"graph_rag",
    "general_chat":    "direct_llm",
}
```

For `general_chat`, CocoIndex retrieval is skipped; GPT-4o is called with system prompt only (no subgraph context).

### Context Management

Each session maintains:

```python
context = {
    "user_id": "u123",
    "session_id": "s456",
    "dietary_restrictions": ["halal"],
    "health_conditions": ["hypertension"],
    "known_allergies": ["shellfish"],
    "conversation_history": [   # last 5 turns
        {"role": "user",      "content": "…"},
        {"role": "assistant", "content": "…"},
    ],
    "current_intent": "health_query",
    "retrieved_recipe_ids": ["r42", "r99"]   # grounding set for post-check
}
```

---

## Graph-RAG Retrieval

### Step-by-Step Retrieval Process

1. **Intent + entity extraction** (CocoIndex NLP)
2. **User profile fetch** (Cypher)
3. **GNN Top-K fetch** (`RECOMMENDED_FOR` edges, Cypher)
4. **Health/dietary filter** (Cypher WHERE clauses on tags)
5. **Allergen exclusion** (Cypher NOT EXISTS subquery)
6. **Subgraph extraction** (1-hop or 2-hop, max 200 nodes)
7. **Subgraph serialisation** (structured text)
8. **Context packaging** (injected into LangChain prompt)

### Query Routing Decision

| Condition | Strategy |
|---|---|
| Health condition present | Cypher tag filter + GNN Top-K |
| Dietary restriction present | Cypher SUITABLE_FOR filter + GNN Top-K |
| Ingredient / nutrition detail | 1-hop Cypher on specific recipe |
| "Similar to X" | Ingredient overlap Cypher |
| General preference | GNN Top-K only |
| No user history (cold start) | Global popularity ranking |

### Cypher Query Templates

#### Health-Condition Query

```cypher
MATCH (t:NutritionTag)
WHERE t.name IN $health_tags
MATCH (r:Recipe)-[ht:HAS_TAG]->(t)
WHERE ht.confidence_score >= 0.8
OPTIONAL MATCH (r)-[rec:RECOMMENDED_FOR]->(u:User {user_id: $user_id})
WHERE NOT EXISTS {
    MATCH (u)-[:ALLERGIC_TO]->(i:Ingredient)<-[:CONTAINS]-(r)
}
RETURN r, collect(t.name) AS tags,
       coalesce(rec.combined_score, r.popularity_score) AS score
ORDER BY score DESC
LIMIT $top_k
```

#### Dietary Restriction Query

```cypher
MATCH (r:Recipe)-[:SUITABLE_FOR]->(d:DietaryRestriction)
WHERE d.name IN $dietary_restrictions
OPTIONAL MATCH (r)-[rec:RECOMMENDED_FOR]->(u:User {user_id: $user_id})
RETURN r, rec.combined_score AS score
ORDER BY score DESC
LIMIT $top_k
```

#### Ingredient Detail Query

```cypher
MATCH (r:Recipe {name: $recipe_name})-[:CONTAINS]->(i:Ingredient)
MATCH (r)-[:HAS_TAG]->(t:NutritionTag)
RETURN r.name, r.nds_score,
       collect(DISTINCT { name: i.name, quantity: i.quantity, unit: i.unit }) AS ingredients,
       collect(DISTINCT t.name) AS tags
```

---

## Prompt Engineering

### System Prompt Template

```
You are "Bếp AI" — a friendly and knowledgeable AI Waiter for a Vietnamese food recommendation platform.

Your primary goal: help customers find dishes they will enjoy that also support their health goals.

STRICT RULES:
1. ONLY recommend dishes listed in the [KNOWLEDGE BASE] section.
2. NEVER fabricate ingredients, nutrition facts, or health benefits not in [KNOWLEDGE BASE].
3. For every recommendation, cite the supporting health tag and its confidence score.
4. If a dish contains an allergen the user is sensitive to, warn them clearly.
5. Respond in the customer's language (Vietnamese or English).
6. Keep each recommendation brief: dish name + 1 health reason + 1 taste note.
7. If no matching dish exists, say so transparently and ask a clarifying question.

OUTPUT FORMAT: Valid JSON only.
{
  "recommendations": [
    {
      "recipe_id": "<exact ID from KNOWLEDGE BASE>",
      "name": "<dish name>",
      "reason": "<why this dish matches their needs, cite health tag>",
      "health_tags": ["<tag1>"],
      "confidence": <float>,
      "allergy_warning": "<if applicable, else null>"
    }
  ],
  "disclaimer": "<medical disclaimer if health condition mentioned>",
  "follow_up_question": "<optional: ask to narrow down preferences>"
}
```

### Context Injection Format

```
[KNOWLEDGE BASE]
{serialised_subgraph_text}

[USER PROFILE]
Health Conditions: {user.health_conditions}
Dietary Restrictions: {user.dietary_restrictions}
Known Allergies: {user.known_allergies}
Favourite Cuisines: {user.favourite_cuisines}

[CONVERSATION HISTORY]
{last_5_turns_formatted}

[USER MESSAGE]
{current_user_message}
```

### Safety Guardrails

| Risk | Guardrail |
|---|---|
| Severe allergy violation | ALLERGIC_TO edges excluded from Cypher results; system prompt reiterates allergy constraint |
| Medical over-claim | Disclaimer injected when health condition is mentioned |
| Dietary violation | SUITABLE_FOR filter applied before passing context to LLM |
| Off-topic medical advice | System prompt limits scope to food recommendations |
| Toxic input | Pre-filter with a lightweight toxicity classifier before routing |

---

## LangChain Integration

### Chain Architecture

```python
# Pseudo-code chain design
from langchain.chains import ConversationalRetrievalChain
from langchain.memory import ConversationBufferWindowMemory
from langchain_openai import ChatOpenAI

llm = ChatOpenAI(model="gpt-4o", streaming=True, temperature=0.2)

memory = ConversationBufferWindowMemory(
    k=5,                            # keep last 5 turns
    memory_key="chat_history",
    return_messages=True
)

retriever = CocoIndexRetriever(
    graph=falkordb_client,
    top_k=10,
    min_tag_confidence=0.8
)

chain = ConversationalRetrievalChain.from_llm(
    llm=llm,
    retriever=retriever,
    memory=memory,
    return_source_documents=True,   # for post-generation ID verification
    verbose=False
)
```

### Memory Management

- `ConversationBufferWindowMemory(k=5)` retains the last 5 conversation turns.
- The window is stored server-side, keyed by `session_id`; client sends only the current message.
- Sessions expire after 30 minutes of inactivity (Redis TTL on session key).

### Tool Definitions

```python
tools = [
    Tool(
        name="graph_search",
        description="Search FalkorDB CRKG for recipes matching health or dietary criteria.",
        func=cocoindex_retriever.search
    ),
    Tool(
        name="recipe_detail",
        description="Fetch ingredient and nutrition details for a specific recipe by name or ID.",
        func=cocoindex_retriever.get_recipe_detail
    )
]
```

### Streaming Response

LangChain's `AsyncCallbackHandler` streams GPT-4o tokens to the FastAPI SSE endpoint as they arrive:

```
data: {"token": "Tôi"}
data: {"token": " gợi"}
data: {"token": " ý"}
...
data: {"token": ".", "done": true, "recommendations": [...]}
```

---

## Anti-Hallucination Strategy

| Mechanism | Detail |
|---|---|
| **Source ID constraint** | Every `recipe_id` in the LLM response must exist in `context.retrieved_recipe_ids` |
| **Post-generation validation** | API layer parses JSON response; strips any recipe not in the retrieved set |
| **Constrained prompt** | System prompt forbids inventing facts not in `[KNOWLEDGE BASE]` |
| **Confidence floor** | Tags with `confidence_score < 0.7` are omitted from context |
| **Fallback response** | If validation strips all recommendations, return a static "no match" message with the nearest popularity-based fallback |
| **Human escalation** | If user asks for medical dosing advice or diagnosis, return a disclaimer and suggest consulting a doctor |
| **Hallucination rate monitoring** | Sample 1 % of responses; flag if a recipe_id in response is not in retrieved set (see `docs/v2-modules/06-observability.md`) |
