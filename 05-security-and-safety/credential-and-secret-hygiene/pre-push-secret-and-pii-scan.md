---
title: "Pre-Push Secret & PII Leak Audit"
category: "05-security-and-safety"
subcategory: "credential-and-secret-hygiene"
tags: [security, secrets, pii, git, pre-push, audit, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# Pre-Push Secret & PII Leak Audit

## Why & When to Use
- Use right before making a repository public or pushing commits to GitHub—especially after fast prototyping or AI-assisted debugging sessions.
- Checks both the working tree and Git commit history for leaked keys, tokens, `.env` files, personal usernames/paths, and internal IPs.

## Copy-Paste Prompt

```markdown
Audit `<REPO_PATH_OR_CURRENT_DIR>` for accidentally exposed secrets or personal information BEFORE I push to GitHub. Stay strictly read-only and NEVER echo full secret values in your output—mask everything except the first/last 2 characters if needed.

### WHAT TO SCAN
1. **Working tree & staged changes** (`git status`, `git diff --cached`)
2. **Existing commit history** (`git log -p` / tracked files) — because deleting a secret in a later commit does NOT remove it from Git history!
3. **Check specifically for:**
   - API keys, OAuth tokens, JWTs, private keys (`BEGIN ... PRIVATE KEY`), connection strings with passwords
   - `.env*`, credential JSONs, SSH keys, or browser/cloud config dumps tracked by Git
   - Personal info: real emails, phone numbers, home/router SSIDs, MAC addresses, private LAN IPs tied to personal setups, or machine-specific paths like `C:\Users\<name>` / `/Users/<name>`

### OUTPUT FORMAT
- **Go / No-Go Verdict** for pushing publicly
- **Findings Table:** `Severity | File & Commit | Type of Leak | Masked Snippet | Remediation`
- **If anything leaked in history:** Give exact next steps (1. Rotate/revoke the credential immediately, 2. Rewrite history with `git filter-repo` or recreate initial commit if unpushed, 3. Add to `.gitignore`).
```

## What It Checks / Key Guardrails
- Masks discovered secrets in chat output so logs/transcripts don't re-expose them.
- Checks full Git history, not just the latest snapshot.

## Expected Output
- Go/No-Go push verdict, masked findings table, and exact rotation/cleanup steps if needed.
