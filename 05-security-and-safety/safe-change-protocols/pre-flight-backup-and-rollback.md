---
title: "Pre-Flight Backup & Rollback Playbook"
category: "05-security-and-safety"
subcategory: "safe-change-protocols"
tags: [backup, rollback, safety, ops, migration, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Pre-Flight Backup & Rollback Playbook

## Why & When to Use
- Use before any high-impact change: database migration, router/firewall edit, OS registry/partition tweak, production deploy, or bulk file refactor.
- Forces a verified backup, blast-radius check, smoke test, and copy-paste rollback plan *before* executing.

## Copy-Paste Prompt

```markdown
I am about to perform a risky or hard-to-reverse change:

- **Planned change:** `<DESCRIBE_CHANGE>`
- **Target system / files:** `<SYSTEM_DB_OR_PATH>`

Do NOT execute the change yet. Build a strict **Pre-Flight & Rollback Playbook**:

1. **Blast Radius:** What breaks if this goes wrong (data loss, downtime, network lockout, broken dependencies)?
2. **Pre-Flight Backup Step:** Exact command or UI step to capture a verifiable backup/snapshot right now (and how to verify the backup is valid, not empty).
3. **Dry-Run / Canary Check:** How to test on the smallest possible slice first.
4. **Execution Steps:** Clean numbered steps with clear stop-conditions if an error appears.
5. **Smoke Test (Post-Change):** 2–3 quick checks proving the change actually worked.
6. **Copy-Paste Rollback Plan:** Exact commands/steps to restore the previous working state within minutes if the smoke test fails.

Ask for my confirmation once the backup is verified before proceeding.
```

## What It Checks / Key Guardrails
- Requires *verified* backups (checking the backup exists and is non-empty) and defines stop-conditions before starting.

## Expected Output
- A 6-part safety runbook with verified backup steps, smoke tests, and instant rollback commands.
