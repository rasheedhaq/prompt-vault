---
title: "Senior Code & Diff Review"
category: "02-coding-and-architecture"
subcategory: "code-review-and-refactoring"
tags: [code-review, pr-review, refactoring, quality, tests, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# Senior Code & Diff Review

## Why & When to Use
- Use before merging a PR, committing an AI-generated feature, or shipping a refactor to catch subtle bugs, security holes, and over-engineering.
- Produces actionable, severity-ranked findings instead of vague praise or formatting nitpicks.

## Copy-Paste Prompt

```markdown
Perform a strict senior-engineer code review of `<BRANCH_PR_OR_FILE_PATHS>` (or the current `git diff`). Do NOT edit files yet—return a clear, evidence-backed review first.

### REVIEW LENS (IN PRIORITY ORDER)
1. **Correctness & Edge Cases:** Off-by-one errors, null/empty handling, async/race conditions, partial failure states, resource leaks.
2. **Security & Data Safety:** Injection, auth/permission checks, secret exposure, unsafe deserialization, unvalidated input.
3. **Simplicity & Maintainability:** Duplicated logic, overly clever abstractions, hidden side effects, unclear naming.
4. **Tests & Observability:** Missing edge-case tests, brittle mocks that hide real bugs, unhelpful error messages.

### OUTPUT FORMAT
- **Summary Verdict:** `Approve` | `Approve with Minor Fixes` | `Request Changes`
- **Findings** grouped by severity:
  - `[BLOCKER]` / `[MAJOR]` / `[MINOR]` / `[NIT]`
  - Each item must cite `file:line`, explain **why it matters**, and suggest a concrete fix.
- **What Looks Good:** 1–3 brief strengths worth keeping.
```

## What It Checks / Key Guardrails
- Stays read-only until you choose which findings to apply.
- Filters out style bike-shedding unless it harms readability or correctness.

## Expected Output
- A concise verdict plus severity-tagged findings with `file:line` citations and concrete fixes.
