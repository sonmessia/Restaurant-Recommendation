# Module 06 — Experimentation

## Table of Contents

- [Overview](#overview)
- [Experiment Design](#experiment-design)
- [Metrics Framework](#metrics-framework)
- [Statistical Testing](#statistical-testing)
- [Experiment Lifecycle](#experiment-lifecycle)
- [Infrastructure](#infrastructure)

---

## Overview

The Experimentation module provides a rigorous A/B testing framework to evaluate recommendation algorithm changes, UI treatments, and business rule modifications before full rollout.

---

## Experiment Design

### Traffic Splitting

Traffic is split using **hash-based user assignment** to ensure:
- Deterministic assignment (same user always in same bucket)
- No leakage between variants
- Consistent experience across sessions

```
experiment_bucket = hash(user_id + experiment_id) % 100
```

Assignment to variants based on configured bucket ranges:
- Control: buckets 0–49 (50%)
- Treatment A: buckets 50–74 (25%)
- Treatment B: buckets 75–99 (25%)

### Sample Size Requirements

| Parameter | Value | Notes |
|-----------|-------|-------|
| Minimum samples per variant | 10,000 unique users | Statistical power requirement |
| Minimum experiment duration | 7 days | Capture weekly behavioral patterns |
| Maximum experiment duration | 14 days | Avoid novelty effects confounding results |
| Holdback group | 5% of users | Always in control; used for long-term health tracking |

### Experiment Layers

To run multiple experiments simultaneously without interference:

| Layer | Scope | Examples |
|-------|-------|---------|
| `algorithm` | Recommendation model / ranking logic | New ranker, CF model update |
| `ui` | Frontend presentation | Card layout, photo size, order of sections |
| `business_rules` | Re-ranking business rules | Diversity weights, sponsored ratio |
| `features` | Feature engineering changes | New feature, feature removal |

Each layer uses independent hash seeds, preventing cross-layer interaction.

---

## Metrics Framework

### Primary Metrics

| Metric | Definition | Minimum Detectable Effect (MDE) |
|--------|-----------|--------------------------------|
| **CTR** | Clicks / Impressions per session | ±0.5% absolute |
| **Conversion Rate** | Orders / Sessions | ±0.2% absolute |
| **Revenue per User** | Total order revenue / Active users | ±1% relative |

### Secondary Metrics

| Metric | Definition | Direction |
|--------|-----------|-----------|
| `avg_restaurants_viewed` | Avg unique restaurants viewed per session | Higher is better (exploration) |
| `session_duration_min` | Avg session duration in minutes | Neutral (engagement proxy) |
| `bounce_rate` | Sessions with 0 restaurant clicks / All sessions | Lower is better |
| `search_rate` | Sessions with ≥1 search / All sessions | Lower = recs more satisfying |
| `diversity_score` | Avg intra-list cuisine diversity (ILD) | Track; don't optimize directly |
| `new_restaurant_discovery` | % recs showing restaurants user never visited | Track for catalog health |

### Guardrail Metrics

These metrics must not regress significantly; a breach blocks experiment promotion:

| Guardrail | Threshold | Justification |
|-----------|-----------|--------------|
| `page_load_time_p99` | No increase >50ms | User experience |
| `error_rate` | No increase >0.5% absolute | Reliability |
| `user_complaints` | No increase >10% relative | User satisfaction |
| `recommendation_latency_p99` | No increase >20ms | Performance |

---

## Statistical Testing

### Methodology

- **Primary test**: Sequential testing (allows early stopping without inflating Type I error)
- **Significance level**: α = 0.05 (5% false positive rate)
- **Statistical power**: 0.80 (80% chance of detecting true effect at MDE)
- **Multiple comparison correction**: Bonferroni correction when testing >3 metrics simultaneously

### Sequential Testing

Sequential testing allows monitoring results continuously and stopping early if:
- A significant result is detected (stop early — winner found)
- The experiment is clearly futile (stop early — no effect)

This uses the **mSPRT** (mixture Sequential Probability Ratio Test) framework with α-spending to maintain the overall Type I error rate at 0.05.

### Power Analysis

For CTR (baseline 8%, MDE 0.5%):

```
Required sample size ≈ 10,000 users per variant
(two-tailed, α=0.05, power=0.80)
```

### Variance Reduction

**CUPED** (Controlled-experiment Using Pre-Experiment Data) is applied to reduce variance and improve sensitivity:

```
Y_cuped = Y_post - θ × (Y_pre - E[Y_pre])
θ = Cov(Y_post, Y_pre) / Var(Y_pre)
```

Pre-experiment metric: same user's CTR from the 7 days prior to experiment start.

---

## Experiment Lifecycle

```mermaid
flowchart LR
    H["1. Hypothesis\n(What & Why)"] --> D["2. Design\n(Metrics, Power, Duration)"]
    D --> I["3. Implementation\n(Feature flag, traffic split)"]
    I --> M["4. Monitoring\n(Daily metric review)"]
    M --> A["5. Analysis\n(Statistical tests)"]
    A --> Dec{"6. Decision"}
    Dec -- "Winner" --> Roll["7a. Rollout\n(100% traffic)"]
    Dec -- "Inconclusive" --> Doc["7b. Document\n& Archive"]
    Dec -- "Loser" --> Kill["7c. Kill\n& Post-mortem"]
    Roll --> Docs2["8. Documentation\n(Impact report)"]
    Kill --> Docs2
```

### Stage 1: Hypothesis

Document the hypothesis before any implementation:
- **Problem**: What user pain point or opportunity is being addressed?
- **Hypothesis**: "We believe that [change X] will [achieve outcome Y] for [user segment Z]"
- **Expected impact**: Estimated CTR lift, revenue impact
- **Risks**: Potential negative effects to guardrail metrics

### Stage 2: Design

| Decision | Options |
|----------|---------|
| Control vs. treatment split | 50/50 (default), 80/20 (for risky changes) |
| User segments targeted | All users, cold_start only, power_users only, etc. |
| Experiment layer | algorithm / ui / business_rules / features |
| Primary metric | CTR / Conversion Rate / Revenue per User |
| Duration | 7–14 days |

### Stage 3: Implementation

- **Feature flags**: All experiment branches behind a feature flag service
- **Traffic assignment**: Hash-based, server-side, logged with every event
- **Event tracking**: Every impression and interaction includes `experiment_variants` metadata
- **Instrumentation review**: QA sign-off on tracking before experiment starts

### Stage 4: Monitoring

Daily monitoring during experiment:
- Primary and secondary metrics per variant
- Guardrail metric alerts (auto-pause if guardrail breached)
- Sample ratio mismatch (SRM) check: Chi-squared test on traffic distribution
- Data quality checks: null rates, logging errors

### Stage 5: Analysis

At experiment conclusion:
1. Run statistical tests (mSPRT / standard t-test depending on stopping reason)
2. Apply Bonferroni correction for multiple metrics
3. Check heterogeneous treatment effects (by user segment, device, geo)
4. Calculate practical significance alongside statistical significance

### Stage 6: Decision Framework

| Outcome | Condition | Action |
|---------|-----------|--------|
| **Ship** | Statistically significant positive on primary metric AND no guardrail regression | Full rollout, then document |
| **Iterate** | Directional positive but insufficient power | Extend or redesign experiment |
| **Hold** | Significant on primary but guardrail regression | Investigate before decision |
| **Kill** | Negative or neutral on primary metric | Document learnings, archive |

---

## Infrastructure

### Feature Flag Service

- All experiment branches controlled via feature flags
- Flags stored in Redis with real-time update propagation
- SDK available for Python (serving layer) and JavaScript (frontend)

### Experiment Config Example

```json
{
  "experiment_id": "exp_ranking_v3_diversity",
  "name": "MMR Diversity Weight Tuning v3",
  "layer": "algorithm",
  "status": "running",
  "start_date": "2024-03-10",
  "end_date": "2024-03-24",
  "variants": [
    {
      "id": "control",
      "name": "Current MMR (λ=0.7)",
      "traffic_pct": 50,
      "config": { "mmr_lambda": 0.7, "category_max_ratio": 0.4 }
    },
    {
      "id": "treatment_a",
      "name": "Higher Diversity (λ=0.6)",
      "traffic_pct": 50,
      "config": { "mmr_lambda": 0.6, "category_max_ratio": 0.35 }
    }
  ],
  "primary_metric": "conversion_rate",
  "secondary_metrics": ["ctr", "avg_restaurants_viewed", "diversity_score"],
  "guardrails": ["page_load_time_p99", "error_rate"],
  "target_segments": ["active", "power_user"],
  "min_samples_per_variant": 10000,
  "owner": "ml-platform-team"
}
```

### Results Tracking

Experiment results are stored in BigQuery and surfaced via:
- **Metabase dashboard**: Real-time metric visualization per variant
- **Automated report**: Generated at experiment end; includes statistical analysis, confidence intervals, and recommendation
- **Experiment registry**: All experiments documented with hypothesis, results, and decision rationale
