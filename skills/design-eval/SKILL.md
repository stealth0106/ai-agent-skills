---
name: design-eval
description: >
  Scaffold and orchestrate an LLM evaluation system for any AI-generated feature,
  using Hamel Husain's evals-skills for methodology and project-specific patterns
  for implementation. Use when the user wants to build, design, or set up evals
  for an AI feature. Do NOT use when the user just wants to run an existing eval
  or validate a single judge — use the specific evals-skills for those.
---

# Design an Eval System

Scaffold and orchestrate an evaluation system for any AI-generated feature, using Hamel Husain's evals-skills for methodology and your project's patterns for implementation.

> **Prerequisite:** Install Hamel's evals-skills first: `npx skills add https://github.com/hamelsmu/evals-skills`

## Instructions

When the user asks to create an eval for a feature, follow this process:

### Step 1: Audit First

Run the eval-audit skill on the feature's eval pipeline (or lack thereof). This will:
- Diagnose gaps across 6 areas
- Recommend which other evals-skills to use next
- Prioritize by severity

If this is a brand-new eval (no pipeline exists yet), skip to Step 2.

### Step 2: Error Analysis (Before Building Anything)

Run the error-analysis skill to systematically review real outputs.

**Gather real data from your project's data store:**
- Pull ~100 real outputs (or as many as exist)
- Query the relevant database tables or API logs for the feature being evaluated

If real data is sparse, use the generate-synthetic-data skill to create test inputs with dimension-based tuples covering key variation axes relevant to your domain.

### Step 3: Build Evaluators

Based on error analysis findings, build evaluators in this order:

**Code-based checks first (no LLM needed):**
- Structural validation (JSON format, required fields, field types)
- Quality gates (min/max counts, URL validity, length checks)
- Pattern matching (forbidden content, format compliance)

**LLM judges only for subjective criteria:**
- Use the write-judge-prompt skill for each failure mode that code can't check
- Use **binary Pass/Fail** per failure mode (not 1-5 scales)
- Use a **different model family** for judging than generation (avoid self-rating bias)

### Step 4: Validate Judges

Run the validate-evaluator skill to calibrate each LLM judge:
- Split labeled data into train (10-20%) / dev (40-45%) / test (40-45%)
- Target TPR > 90% and TNR > 90% on dev set
- Final measurement on held-out test set (run once)
- Apply Rogan-Gladen bias correction for production data
- Report confidence intervals via bootstrap

### Step 5: Set Up Prompt Versioning

1. **v1.0 = exact production prompt** (baseline — always measure this first)
2. Each subsequent version changes ONE thing with a hypothesis
3. Track versions in a registry file with: date, description, target failure mode, hypothesis
4. Never change multiple things per version — you won't know what helped or hurt

### Step 6: Run, Compare, Iterate

1. **Generate** outputs with each prompt version
2. **Score** with the eval pipeline (code checks + LLM judges)
3. **Compare** versions — aggregate pass rates with bias correction
4. **Key lessons:**
   - Model upgrade often matters more than prompt changes
   - Hardcoded examples in prompts anchor the LLM and reduce diversity
   - Self-rating bias is real — same model gives inflated scores to its own output
   - Test with diverse topics early — a prompt that works for one domain may fail for another
   - Cross-item duplication is the hardest problem to catch with per-item judges

### Step 7: Production Monitoring

Once deployed:
1. **Tag production traces** — log model version, prompt version, user context
2. **Set threshold alerts** — if pass rates drop below thresholds, trigger alerts
3. **Sample and review** — periodically pull random production outputs and score them
4. **User feedback loop** — connect user signals (thumbs up/down, regeneration requests) back to eval scores
5. **Data flywheel** — every production failure becomes a future test case
6. **Re-run error analysis** after significant changes (model switches, prompt rewrites, new features)

### For RAG-Specific Evals

Use the evaluate-rag skill which separates:
- **Retrieval quality**: Recall@k, MRR, NDCG
- **Generation quality**: Faithfulness and relevance judges
- Fix retrieval first (usually the bottleneck)

### For Human Review Tooling

Use the build-review-interface skill to create HTML annotation interfaces for:
- Reviewing AI outputs with Pass/Fail buttons
- Keyboard shortcuts for fast labeling
- Auto-save labeled data for judge validation

## Suggested File Organization

```
scripts/eval/
├── generate-{feature}.ts              # Generation script
├── run-{feature}-eval.ts              # Eval runner
├── {feature}-prompt-versions.ts       # Prompt version registry
├── {feature}-judges/                  # LLM judges for this feature
│   ├── index.ts                       # Orchestrator
│   └── {feature}-{failure-mode}.ts    # One per failure mode (binary Pass/Fail)
├── validators/                        # Shared code-based validators
├── compare-versions.cjs               # Quick comparison utility
└── analyze-scores.cjs                 # Score distribution analysis

tests/
├── test-cases/{feature}-eval-cases.json   # Test case definitions
└── test-results/{feature}/                # Generated outputs + results (gitignored)
```

## Anti-Patterns

- Building evaluators before completing error analysis on real traces
- Brainstorming failure categories without reading traces first
- Using 1-5 Likert scales instead of binary Pass/Fail
- Using the same model for generation and judging (self-rating bias)
- Holistic judges covering multiple dimensions instead of one judge per failure mode
- Reporting judge accuracy without TPR/TNR breakdown
- Point estimates without confidence intervals
- Skipping the baseline — always measure production prompt v1.0 first
- Changing multiple things per prompt version
- Set-and-forget — not re-running analysis after major changes
