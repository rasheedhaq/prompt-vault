---
title: "Repo & Dependency Security Audit"
category: "05-security-and-safety"
subcategory: "repo-and-dependency-audits"
tags: [security, dependencies, audit, cve, supply-chain, permissions, read-only]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "read-only"
---

# Repo & Dependency Security Audit

## Why & When to Use
- Use before adopting an open-source repo, deploying an app, or adding new npm/pip/cargo packages.
- Checks lockfiles, known CVEs, suspicious install scripts, overly broad permissions, and insecure config defaults in read-only mode.

## Copy-Paste Prompt

```markdown
Perform a read-only security and dependency audit on `<REPO_PATH_OR_CURRENT_DIR>`. Do NOT upgrade packages or modify files until I approve changes.

### WHAT TO CHECK
1. **Dependencies & Supply Chain:**
   - Run the ecosystem audit command if available (`npm audit`, `pnpm audit`, `pip-audit`, `cargo audit`, `govulncheck`) without auto-fixing.
   - Check for missing lockfiles, unpinned git/URL dependencies, or suspicious `postinstall`/`setup.py` lifecycle scripts in third-party packages.
2. **Configuration & Permissions:**
   - Check CORS wildcards, debug mode left on, missing auth checks on sensitive routes, overly broad IAM/Docker permissions (`privileged: true`, root containers), and unsafe file/shell execution (`eval`, unsanitized shell interpolation).
3. **Repo Hygiene:**
   - Verify `.gitignore` covers `.env*`, keys, logs, and local DBs.

### OUTPUT FORMAT
- **Risk Summary:** Critical / High / Medium / Low counts.
- **Prioritized Remediation Table:** `Severity | Location / Package | Risk | Concrete Safe Fix`.
- Distinguish clearly between **real exploitable risks in this app's context** vs. **theoretical dev-only scanner noise**.
```

## What It Checks / Key Guardrails
- Separates real production risks from noisy dev-dependency false positives so you fix what actually matters first.

## Expected Output
- Risk summary, context-aware remediation table, and approval-gated upgrade/fix suggestions.
