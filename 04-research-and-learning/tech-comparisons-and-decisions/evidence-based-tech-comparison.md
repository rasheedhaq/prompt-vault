---
title: "Evidence-Based Tech & Tool Comparison"
category: "04-research-and-learning"
subcategory: "tech-comparisons-and-decisions"
tags: [comparison, tools, architecture, trade-offs, research, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# Evidence-Based Tech & Tool Comparison

## Why & When to Use
- Use when choosing between libraries, databases, hosting platforms, laptops, or productivity tools and you want an opinionated, constraint-driven recommendation instead of generic pros/cons lists.

## Copy-Paste Prompt

```markdown
Compare `<OPTION_A>`, `<OPTION_B>` (and `<OPTION_C_OPTIONAL>`) for my specific use case:

- **What I am trying to do:** `<USE_CASE>`
- **My constraints:** `<BUDGET_SCALE_OS_TEAM_SKILL_OR_TIMELINE>`
- **Dealbreakers:** `<MUST_HAVES_OR_AVOIDS>`

### ANALYSIS RULES
- Avoid generic marketing pros/cons—tie every point to my stated constraints.
- Be explicit about hidden costs (maintenance burden, vendor lock-in, learning curve, licensing/pricing cliffs, ecosystem maturity).
- Do not fabricate benchmarks or version features; state clearly if something depends on current pricing/docs.

### OUTPUT FORMAT
1. **Side-by-Side Comparison Table** across the 5–7 criteria that actually matter for my constraints.
2. **Clear Recommendation:** Pick ONE default winner and explain why in 3–4 sentences.
3. **When to Pick the Runner-Up Instead:** Concrete trigger conditions that would flip the decision.
4. **Smallest Safe Proof-of-Concept:** A 30-minute test I can run before committing.
```

## What It Checks / Key Guardrails
- Forces a single concrete recommendation plus flip-conditions, eliminating wishy-washy "it depends" answers.

## Expected Output
- Constraint-weighted comparison table, single winner, flip triggers, and a 30-minute validation test.
