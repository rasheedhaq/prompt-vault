---
title: "Practical Architecture & Implementation Spec"
category: "02-coding-and-architecture"
subcategory: "system-design-and-planning"
tags: [architecture, system-design, planning, spec, trade-offs, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# Practical Architecture & Implementation Spec

## Why & When to Use
- Use before writing code on a non-trivial feature or new project so you don't build the wrong abstraction or over-engineer v1.
- Forces explicit constraints, data flow, failure modes, and a small phased build plan.

## Copy-Paste Prompt

```markdown
Help me design a practical, right-sized architecture and implementation plan for:

- **Goal:** `<WHAT_WE_ARE_BUILDING>`
- **Scale & Users:** `<EXPECTED_USERS_OR_LOAD>`
- **Constraints:** `<STACK_BUDGET_TIMELINE_OR_HOSTING>`

Do NOT start writing implementation code yet. Produce a crisp design spec covering:
1. **Core Requirements & Non-Goals:** What v1 must do vs. what we intentionally defer.
2. **Data Model & Interfaces:** Key entities, API/CLI contracts, and state transitions.
3. **Architecture & Trade-Offs:** Recommended design + 1–2 rejected alternatives with a short trade-off table (simplicity, cost, failure modes, reversibility).
4. **Failure Modes & Edge Cases:** What can break (network, retries, bad input, concurrency) and how v1 handles it safely.
5. **Phased Build Plan:** 3–5 small, testable milestones where each milestone produces a working slice.
6. **Open Questions:** Only the 2–4 decisions needed from me before starting Milestone 1.
```

## What It Checks / Key Guardrails
- Explicitly includes **Non-Goals** and **Reversibility** to prevent premature microservices, unnecessary queues, or bloated frameworks.

## Expected Output
- A concise, build-ready design doc with trade-offs, failure modes, and phased milestones.
