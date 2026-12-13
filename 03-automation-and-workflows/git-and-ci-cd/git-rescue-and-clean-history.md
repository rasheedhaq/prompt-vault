---
title: "Git Rescue & Clean Branch Audit"
category: "03-automation-and-workflows"
subcategory: "git-and-ci-cd"
tags: [git, recovery, rebase, merge, branch, workflow, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Git Rescue & Clean Branch Audit

## Why & When to Use
- Use when your Git repo is in a tangled state: detached `HEAD`, messy local commits, broken merge/rebase, diverged `main`, or accidentally staged files.
- Always inspects state and creates a safety backup branch before running any history-rewriting command.

## Copy-Paste Prompt

```markdown
Help me untangle my Git repository at `<REPO_PATH_OR_CURRENT_DIR>`.

- **What happened / Goal:** `<DESCRIBE_GIT_STATE_OR_GOAL>`

### SAFETY RULES
1. **Inspect first (read-only):** Run `git status`, `git branch -vv`, `git log --oneline --graph -n 15`, and `git reflog -n 10` (if needed) before suggesting changes.
2. **Backup branch before risky commands:** Never run `git reset --hard`, `git rebase`, `git clean -fd`, or force-push without first creating a safety branch/tag (e.g., `backup/<YYYYMMDD-HHMM>`) and getting my explicit approval.
3. **Never force-push `main` or shared branches** unless I explicitly request it and confirm nobody else relies on that branch.

### DELIVERABLES
1. Plain-English diagnosis of where `HEAD`, staged files, working tree, and remotes currently stand.
2. Exact, minimal recovery plan (with the backup step first).
3. Wait for my approval, execute the steps, and confirm a clean final `git status` + `git log`.
```

## What It Checks / Key Guardrails
- Preserves uncommitted or "lost" commits via `reflog` and a named backup branch before rewriting history.

## Expected Output
- Plain-English Git state diagnosis, backup-first step-by-step plan, and verified clean branch state after approval.
