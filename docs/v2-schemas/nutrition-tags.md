# Nutrition Tags

## Table of Contents
1. [Overview](#overview)
2. [Tag Taxonomy](#tag-taxonomy)
3. [Health Condition Tags](#health-condition-tags)
4. [Dietary Tags](#dietary-tags)
5. [Fitness Tags](#fitness-tags)
6. [NDS Score Formula](#nds-score-formula)
7. [LLM Tag Extraction Process](#llm-tag-extraction-process)
8. [Tag Confidence Scoring](#tag-confidence-scoring)

---

## Overview

**Nutrition Tags** are structured labels assigned to recipes by the CocoIndex data pipeline using LLM extraction and rule-based NDS calculation. They enable the CRKG to encode health semantics, allowing the Graph-RAG chatbot to answer questions like "What dishes are suitable for someone with diabetes?"

Tags are stored as `NutritionTag` nodes in FalkorDB and connected to `Recipe` nodes via `HAS_TAG` edges with a `confidence_score` property.

---

## Tag Taxonomy

| Category | Tags |
|---|---|
| **Health Condition** | Low_Sodium, Low_Sugar, Low_Fat, Low_Cholesterol, High_Fiber, Heart_Healthy, Diabetic_Friendly, Kidney_Friendly |
| **Dietary** | Vegetarian, Vegan, Halal, Kosher, Gluten_Free, Dairy_Free, Nut_Free |
| **Fitness** | High_Protein, Low_Carb, Keto_Friendly, Calorie_Light |

---

## Health Condition Tags

| Tag | Trigger Conditions | Primary Benefit | User Health Mapping |
|---|---|---|---|
| `Low_Sodium` | sodium_mg < 400 per serving | Blood pressure management | hypertension, heart_disease, kidney_disease |
| `Low_Sugar` | sugar_g < 5 per serving | Blood glucose management | diabetes |
| `Low_Fat` | fat_g < 5 per serving | Weight / cardiovascular | heart_disease, obesity |
| `Low_Cholesterol` | cholesterol_mg < 50 per serving | Cardiovascular health | heart_disease |
| `High_Fiber` | fiber_g ≥ 5 per serving | Digestive health, glucose control | diabetes, ibs |
| `Heart_Healthy` | Low_Sodium AND Low_Fat AND Low_Cholesterol | Cardiovascular support | hypertension, heart_disease |
| `Diabetic_Friendly` | Low_Sugar AND High_Fiber AND glycaemic_load < 10 | Blood sugar stability | diabetes |
| `Kidney_Friendly` | Low_Sodium AND low phosphorus AND low potassium | Kidney disease management | kidney_disease |

### Nutritional Thresholds

```yaml
Low_Sodium:
  sodium_mg_per_serving: "< 400"
  note: "WHO daily limit 2000mg; < 400mg per meal is low"

Low_Sugar:
  sugar_g_per_serving: "< 5"

Low_Fat:
  fat_g_per_serving: "< 5"

Low_Cholesterol:
  cholesterol_mg_per_serving: "< 50"

High_Fiber:
  fiber_g_per_serving: ">= 5"

Heart_Healthy:
  requires: [Low_Sodium, Low_Fat, Low_Cholesterol]
  nds_score: ">= 60"

Diabetic_Friendly:
  requires: [Low_Sugar, High_Fiber]
  estimated_glycaemic_load: "< 10"

Kidney_Friendly:
  requires: [Low_Sodium]
  phosphorus_mg_per_serving: "< 150"
  potassium_mg_per_serving: "< 200"
```

---

## Dietary Tags

| Tag | Definition | Source |
|---|---|---|
| `Vegetarian` | No meat or seafood; may contain dairy/eggs | Operator or LLM ingredient analysis |
| `Vegan` | No animal products (including dairy, eggs, honey) | LLM ingredient analysis |
| `Halal` | Prepared according to Islamic dietary law | Operator certification |
| `Kosher` | Prepared according to Jewish dietary law | Operator certification |
| `Gluten_Free` | No wheat, barley, rye, or their derivatives | LLM allergen analysis |
| `Dairy_Free` | No milk, cheese, butter, or dairy derivatives | LLM allergen analysis |
| `Nut_Free` | No tree nuts or peanuts | LLM allergen analysis |

**Note:** `Halal` and `Kosher` are set by the operator and are **not** inferred by the LLM. They require certification and are stored as explicit `SUITABLE_FOR` edges in the CRKG with `confidence_score = 1.0`.

---

## Fitness Tags

| Tag | Trigger Conditions | Suitable For |
|---|---|---|
| `High_Protein` | protein_g ≥ 20 per serving | Athletes, muscle building |
| `Low_Carb` | carbohydrates_g ≤ 20 per serving | Low-carb diets, blood sugar control |
| `Keto_Friendly` | carbohydrates_g ≤ 10 AND fat_g ≥ 15 per serving | Ketogenic diet |
| `Calorie_Light` | calories ≤ 300 per serving | Weight management |

```yaml
High_Protein:
  protein_g_per_serving: ">= 20"

Low_Carb:
  carbohydrates_g_per_serving: "<= 20"

Keto_Friendly:
  carbohydrates_g_per_serving: "<= 10"
  fat_g_per_serving: ">= 15"

Calorie_Light:
  calories_per_serving: "<= 300"
```

---

## NDS Score Formula

The **Nutrient Density Score (NDS)** (0–100) is computed by the CocoIndex pipeline after LLM nutrition extraction:

```
NDS = 100 × (
    w_protein × normalize(protein_g,    0, 50) +
    w_fiber   × normalize(fiber_g,      0, 10) +
    w_vitC    × normalize(vitamin_c_mg, 0, 90)
  )
  − penalty_sodium × max(0, sodium_mg − 600) / 100
  − penalty_satfat × max(0, saturated_fat_g − 10) / 5

Parameters:
  w_protein     = 0.40    (protein is the primary positive contributor)
  w_fiber       = 0.35    (fibre strongly correlates with long-term health)
  w_vitC        = 0.25    (micronutrient density indicator)
  penalty_sodium = 0.05   (per 100mg sodium above 600mg daily threshold)
  penalty_satfat = 0.10   (per gram saturated fat above 10g threshold)

normalize(x, min, max) = min(1.0, max(0.0, (x − min) / (max − min)))
```

### NDS Interpretation Table

| NDS Range | Label | Recommended For |
|---|---|---|
| 80–100 | Excellent | All users; priority for health_conscious segment |
| 60–79 | Good | General recommendation pool |
| 40–59 | Average | Standard pool; lower priority for health queries |
| 20–39 | Below average | Excluded from health-query results |
| 0–19 | Poor | Only shown when no other option; disclaimer added |

---

## LLM Tag Extraction Process

### Step 1 — Nutrition JSON Extraction

The pipeline sends raw recipe text (ingredients + cooking method) to the LLM with a structured extraction prompt. The model returns:
- Estimated nutrition per serving (calories, protein, fat, sodium, fibre, etc.)
- Initial health tag suggestions with confidence scores

### Step 2 — Rule-based Threshold Validation

The pipeline applies the numeric thresholds defined above to validate or override LLM suggestions:

```python
def validate_tags(nutrition: dict, llm_tags: list[dict]) -> list[dict]:
    validated = []
    # Rule: Low_Sodium requires sodium_mg < 400
    if nutrition["sodium_mg"] < 400:
        validated.append({"tag": "Low_Sodium", "confidence": 0.95})
    elif any(t["tag"] == "Low_Sodium" for t in llm_tags):
        # LLM suggested but threshold not met → reject
        pass
    # ... similar for other tags
    return validated
```

### Step 3 — NDS Calculation

After nutrition extraction, NDS is computed deterministically using the formula above. Tags that depend on NDS (e.g. `Heart_Healthy`) are assigned after NDS is computed.

### Step 4 — Confidence Merging

Final confidence score combines rule confidence and LLM confidence:

```
final_confidence = 0.7 × rule_confidence + 0.3 × llm_confidence
```

Where `rule_confidence = 0.95` if the numeric threshold is met, `0.0` otherwise.

---

## Tag Confidence Scoring

| Confidence Range | Interpretation | Usage |
|---|---|---|
| 0.90 – 1.00 | Very high — both rule and LLM agree | Used in all recommendation contexts |
| 0.70 – 0.89 | High — rule-confirmed | Used in health query context |
| 0.50 – 0.69 | Medium — LLM only, threshold borderline | Used in general recommendations only |
| 0.00 – 0.49 | Low — uncertain | Excluded from CRKG; not assigned |

**Minimum confidence threshold for CRKG**: 0.50

Tags below 0.50 confidence are discarded by the pipeline and not written to FalkorDB.

For Graph-RAG retrieval in health-sensitive queries, only tags with `confidence_score ≥ 0.80` are included in the subgraph context passed to GPT-4o.
