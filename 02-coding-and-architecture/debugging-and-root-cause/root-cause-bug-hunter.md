---
title: "Root-Cause Bug Hunter"
category: "02-coding-and-architecture"
subcategory: "debugging-and-root-cause"
tags: [debugging, root-cause, reproduction, testing, coding, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Root-Cause Bug Hunter

## Why & When to Use
- Use when a bug keeps resurfacing, an error message is vague, or an AI/developer is tempted to slap a `try/catch` or quick band-aid over a symptom.
- Forces reproduction and call-path tracing *before* editing a single line of code.

## Copy-Paste Prompt

```markdown
Investigate this bug systematically and find the true root cause before proposing or writing a fix:

- **Symptom / Error:** `<PASTE_ERROR_OR_BEHAVIOR>`
- **Where it happens:** `<FILE_COMMAND_OR_URL>`
- **Expected behavior:** `<WHAT_SHOULD_HAPPEN>`

### RULES
1. **Reproduce first:** Run the failing test, command, or minimal reproduction and observe the exact failure output before editing code.
2. **No symptom patches:** Do not mask the error with silent fallbacks, broad `try/catch`, or hardcoded special cases unless the underlying cause is fixed.
3. **Trace the chain:** Follow the data/control flow from input → state mutation → failure point and cite exact `file:line` references.

### DELIVERABLES
1. **Reproduction result:** Exact command/steps and observed error.
2. **Root cause:** Why it happens (including any race condition, stale state, edge case, or bad assumption).
3. **Fix plan:** Minimal, clean fix + any sibling call sites that share the same bug.
4. **Verification:** Implement the approved fix, add or update a regression test that fails without the fix and passes with it, and run the relevant test suite.
```

## What It Checks / Key Guardrails
- Blocks premature edits until a reproduction exists and the root cause is isolated.
- Checks sibling call sites so the same bug isn't left unpatched elsewhere.

## Expected Output
- Exact reproduction evidence, `file:line` root-cause trace, minimal fix, and passing regression test output.
