---
title: "New Codebase Rapid Onboarding"
category: "04-research-and-learning"
subcategory: "codebase-exploration"
tags: [onboarding, architecture, codebase, exploration, reading, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# New Codebase Rapid Onboarding

## Why & When to Use
- Use when opening an unfamiliar repository, inherited codebase, or open-source project and you want a clear mental map in 5 minutes instead of guessing file by file.
- Produces verified entry points, data flow, and local run/test instructions strictly from files actually inspected.

## Copy-Paste Prompt

```markdown
Explore the repository at `<REPO_PATH_OR_CURRENT_DIR>` in read-only mode and give me a crisp onboarding guide so I can understand and safely modify it today.

### RULES
- Only state file paths, symbol names, commands, and behaviors you directly observed in the files you read—never guess.
- Keep it practical and concise; skip boilerplate directory listings.

### COVER THESE 6 AREAS
1. **What It Does & Tech Stack:** Core purpose, languages, frameworks, runtime/package manager, and external services.
2. **Directory Map:** Only the key directories that matter and what each owns.
3. **Entry Points & End-to-End Flow:** Trace 1–2 primary user/request flows from entry point → business logic → storage/output (`file:line` citations).
4. **Config & Secrets:** Required env vars, config files, and where defaults live (do not print real secret values).
5. **How to Build, Run & Test Locally:** Exact commands found in `package.json`, `pyproject.toml`, `Makefile`, or CI workflows.
6. **First-Change Hotspots & Gotchas:** Where new features usually go, plus any fragile areas, TODOs, or missing test coverage.
```

## What It Checks / Key Guardrails
- Enforces file-verified claims only (no hallucinated commands or guessed architecture).

## Expected Output
- A concise, high-signal onboarding map with `file:line` citations and verified local commands.
