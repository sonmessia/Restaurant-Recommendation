# Graph-RAG Pipeline — Restaurant Recommendation v2

## Table of Contents
1. [What Is Graph-RAG?](#what-is-graph-rag)
2. [Graph-RAG vs Alternatives](#graph-rag-vs-alternatives)
3. [Pipeline Architecture](#pipeline-architecture)
4. [CocoIndex as the Bridge](#cocoindex-as-the-bridge)
5. [Subgraph Extraction Strategy](#subgraph-extraction-strategy)
6. [Subgraph Serialisation](#subgraph-serialisation)
7. [Prompt Engineering](#prompt-engineering)
8. [Anti-Hallucination Mechanisms](#anti-hallucination-mechanisms)
9. [Context Window Management](#context-window-management)
10. [Prompt Engineering Best Practices](#prompt-engineering-best-practices)

---

## What Is Graph-RAG?

**Graph-RAG** (Graph Retrieval-Augmented Generation) is an extension of standard RAG where the retrieval step returns a **structured subgraph** (nodes + edges + properties) from a knowledge graph, rather than a flat list of vector-similar text chunks.

This enables the LLM to reason over **multi-hop relationships** — for example:

> "Recommend recipes for a user with hypertension who dislikes fish"

requires traversing:
1. `User → ALLERGIC_TO → Ingredient` (fish)
2. `Recipe → HAS_TAG → NutritionTag(Low_Sodium, Heart_Healthy)`
3. `Recipe → CONTAINS → Ingredient` (exclude fish)
4. `Recipe → RECOMMENDED_FOR → User` (GNN score)

A flat vector search cannot capture all these constraints simultaneously.

---

## Graph-RAG vs Alternatives

| Criterion | Pure LLM | Traditional RAG | Graph-RAG (v2) |
|---|---|---|---|
| Knowledge source | Parametric (training data) | External text chunks | Structured knowledge graph |
| Hallucination risk | High | Medium | Low (grounded in KG) |
| Multi-hop reasoning | Limited | No | Yes |
| Real-time data | No | Partial | Yes (FalkorDB in-memory) |
| Explainability | Low | Medium | High (node + edge attribution) |
| Constraint satisfaction | Unreliable | No | Yes (Cypher filters) |
| Update latency | Retraining required | Re-index required | Near-real-time (CDC) |

---

## Pipeline Architecture

```mermaid
flowchart LR
    Q[User Query] --> ID[Intent Detector\nCocoIndex]
    ID --> CG[Cypher Query\nGenerator]
    CG --> FDB[(FalkorDB\nCRKG)]
    FDB --> SG[Subgraph\nExtractor]
    SG --> SER[Subgraph\nSerialiser]
    SER --> PA[Prompt\nAssembler\nLangChain]
    PA --> GPT[GPT-4o]
    GPT --> RESP[Grounded\nResponse]
```

---

## CocoIndex as the Bridge

CocoIndex plays two roles in Graph-RAG:

### 1. Semantic Query Understanding

CocoIndex runs a lightweight embedding model to classify the user query into an intent and extract key entities:

```
Input:  "Suggest dishes for someone with high blood pressure"
Output: {
  "intent": "health_query",
  "health_conditions": ["hypertension"],
  "dietary_filters": [],
  "cuisine_preference": null,
  "top_k": 5
}
```

### 2. Cypher Query Generation

Based on the intent + entities, CocoIndex generates parameterised Cypher queries:

```cypher
// Health-condition-aware recommendation
MATCH (r:Recipe)-[:HAS_TAG]->(t:NutritionTag)
WHERE t.name IN ["Low_Sodium", "Heart_Healthy"]
MATCH (r)-[:RECOMMENDED_FOR]->(u:User {id: $user_id})
OPTIONAL MATCH (r)-[:CONTAINS]->(i:Ingredient)
WHERE NOT EXISTS {
  MATCH (u)-[:ALLERGIC_TO]->(i)
}
RETURN r, collect(DISTINCT t) AS tags, collect(DISTINCT i) AS ingredients
ORDER BY r.combined_score DESC
LIMIT $top_k
```

### Query Routing Decision

| Query Type | Routing Strategy |
|---|---|
| Health condition filter | Graph traversal (Cypher, tag-based) |
| "Similar to recipe X" | 1-hop ingredient overlap via Cypher |
| "What does the chef recommend?" | GNN Top-K (`RECOMMENDED_FOR` edge) |
| Generic / chitchat | Vector semantic search in CocoIndex |
| Hybrid ("healthy ramen") | Tag filter + GNN score, combined |

---

## Subgraph Extraction Strategy

### Hop Depth Selection

| Scenario | Hop Depth | Max Nodes | Rationale |
|---|---|---|---|
| Recipe detail request | 1-hop | 50 | Ingredients + tags only |
| Health-aware recommendation | 2-hop | 200 | Recipe → Tag → related recipes |
| User taste profile | 2-hop | 150 | User → LIKES → Recipe → Cuisine |
| Complex constraint (allergy + health) | 2-hop + filter | 200 | Multi-constraint traversal |

### 1-Hop Extraction

```cypher
MATCH (r:Recipe {id: $recipe_id})-[rel]->(neighbor)
RETURN r, rel, neighbor
LIMIT 50
```

Returns direct neighbours: ingredients, nutrition tags, restaurant, cuisine.

### 2-Hop Extraction

```cypher
MATCH path = (r:Recipe)-[*1..2]->(n)
WHERE r.id IN $candidate_ids
  AND n:NutritionTag OR n:Ingredient OR n:Cuisine
RETURN nodes(path), relationships(path)
LIMIT 200
```

### Relevance Filtering

After extraction, CocoIndex applies a relevance filter to reduce noise:
- Keep only nodes with `relevance_score > 0.5` (computed from cosine similarity to the query embedding).
- Drop intermediate traversal nodes that do not contribute to the query intent.

---

## Subgraph Serialisation

The raw graph (JSON nodes + edges) is converted to a structured text block that the LLM can parse:

### Input (raw subgraph JSON excerpt)

```json
{
  "nodes": [
    { "type": "Recipe", "id": "r42", "name": "Canh Chua Ca", "nds_score": 82 },
    { "type": "NutritionTag", "id": "t7", "name": "Low_Sodium" },
    { "type": "Ingredient", "id": "i15", "name": "Tomato", "calories_per_100g": 18 }
  ],
  "edges": [
    { "from": "r42", "to": "t7", "type": "HAS_TAG", "confidence": 0.95 },
    { "from": "r42", "to": "i15", "type": "CONTAINS", "quantity": "100g" }
  ]
}
```

### Output (serialised structured text)

```
[Recipe: Canh Chua Ca | NDS Score: 82/100]
  Health Tags: Low_Sodium (confidence: 95%), Heart_Healthy (confidence: 88%)
  Key Ingredients: Tomato (100g, 18 cal/100g), Tamarind (20g), Fish (80g)
  Cuisine: Vietnamese | Preparation: 30 min | Suitable For: Hypertension, Heart Disease
  Recommendation Score: 0.87 (preference: 0.82, health compatibility: 0.93)
```

This format is deterministic, token-efficient, and easy for GPT-4o to reference verbatim.

---

## Prompt Engineering

### System Prompt Template

```
You are an AI Waiter at a Vietnamese restaurant recommendation service.
Your role is to help customers discover dishes that match their taste AND support their health goals.

RULES:
1. ONLY recommend dishes that appear in the [KNOWLEDGE BASE] section below.
2. NEVER invent ingredients, nutrition facts, or health claims not in the [KNOWLEDGE BASE].
3. Always mention why a dish is suitable (cite the health tag and its confidence).
4. If no suitable dish is found, say so honestly and suggest broadening the search.
5. Respond in the same language the customer used.
6. Keep responses concise: 3-5 sentences per recommendation.

OUTPUT FORMAT (JSON):
{
  "recommendations": [
    {
      "recipe_id": "<id>",
      "name": "<name>",
      "reason": "<1-2 sentence explanation citing health tags>",
      "health_tags": ["<tag1>", "<tag2>"],
      "confidence": 0.0-1.0
    }
  ],
  "disclaimer": "<optional allergy / medical disclaimer>",
  "follow_up_question": "<optional clarifying question>"
}
```

### Context Injection Format

```
[KNOWLEDGE BASE]
--- Candidate Recipes ---
{serialised_subgraph_text}

--- User Profile ---
Health Conditions: {user.health_conditions}
Dietary Restrictions: {user.dietary_restrictions}
Known Allergies: {user.allergies}
Favourite Cuisines: {user.favourite_cuisines}

--- Conversation History ---
{last_5_turns}
```

### Few-Shot Examples

```
USER: "I have diabetes. What soup can I have?"
ASSISTANT: {
  "recommendations": [
    {
      "recipe_id": "r99",
      "name": "Canh Rau Cai Xanh",
      "reason": "This green vegetable soup carries the Diabetic_Friendly tag (confidence 91%) with low glycaemic load and only 4g net carbs per serving.",
      "health_tags": ["Diabetic_Friendly", "Low_Sugar"],
      "confidence": 0.91
    }
  ],
  "disclaimer": "Please consult your dietitian for personalised medical advice.",
  "follow_up_question": "Would you prefer a hot or cold soup?"
}
```

---

## Anti-Hallucination Mechanisms

| Mechanism | Implementation |
|---|---|
| **Source attribution** | Every recommendation cites a `recipe_id` from FalkorDB; if ID is not in the subgraph, GPT-4o cannot reference it |
| **Constrained output format** | JSON schema with `recipe_id` field; post-generation validation checks IDs against retrieved set |
| **No-fabrication rule** | System prompt explicitly forbids inventing facts not in `[KNOWLEDGE BASE]` |
| **Confidence scoring** | `HAS_TAG` edge has `confidence_score`; low-confidence tags are omitted from context |
| **Fallback disclosure** | If no match found, model must state this; a template fallback response is provided |
| **Post-generation check** | API layer verifies each `recipe_id` in the response exists in the retrieved candidate set; invalid IDs are stripped |

---

## Context Window Management

GPT-4o supports 128 K tokens. Token budget allocation per request:

| Section | Token Budget | Notes |
|---|---|---|
| System prompt | 400 tokens | Fixed |
| User profile | 100 tokens | Compressed |
| Conversation history | 800 tokens | Last 5 turns × ~160 tokens |
| Subgraph context | 1 500 tokens | ~200 nodes serialised |
| User query | 100 tokens | Current message |
| **Total input** | **≈ 2 900 tokens** | Well within 128 K limit |
| Expected output | 300–500 tokens | JSON response |

If the subgraph exceeds 1 500 tokens, CocoIndex applies **relevance trimming**: nodes with lowest relevance scores are dropped first, preserving the top-ranked candidates.

---

## Prompt Engineering Best Practices

1. **Ground everything**: Never ask the LLM to "suggest" without providing explicit knowledge base context.
2. **Use JSON output mode**: Structured output reduces free-form hallucination.
3. **Cite confidence scores**: Include `HAS_TAG.confidence_score` so the LLM can hedge appropriately.
4. **Allergy safety**: Always inject known allergies into the system prompt as a hard constraint, not a soft suggestion.
5. **Multi-lingual support**: Instruct the model to respond in the user's language; FalkorDB data can be stored with localised names.
6. **Short context, high precision**: Prefer a small, highly relevant subgraph (< 200 nodes) over a large, noisy one.
7. **Turn-level memory**: Inject only the last 5 turns; full history causes context dilution and increases cost.
8. **Graceful degradation**: Define explicit fallback text when no recipes match, avoiding vague "I don't know" responses.
