# 05 · Security & Safety

Prompts for secret hygiene, repository/dependency security audits, and safe rollback-first operational playbooks.

## Subcategories
- `credential-and-secret-hygiene/` — Scanning repos/configs for accidental keys, passwords, or PII leaks.
- `repo-and-dependency-audits/` — Checking permissions, lockfiles, CVEs, and supply-chain risks.
- `safe-change-protocols/` — Pre-flight backups, dry-run checks, and recovery runbooks.

## Prompts in This Category

| Prompt | Subcategory | Tags | Summary |
| :--- | :--- | :--- | :--- |
| [**Pre-Push Secret & PII Leak Audit**](./credential-and-secret-hygiene/pre-push-secret-and-pii-scan.md) | `credential-and-secret-hygiene` | `security`, `secrets`, `pii`, `git`, `pre-push` | Scan working tree and Git history for leaked keys, tokens, or personal info before pushing. |
| [**Repo & Dependency Security Audit**](./repo-and-dependency-audits/repo-and-dependency-security-audit.md) | `repo-and-dependency-audits` | `security`, `dependencies`, `audit`, `cve`, `supply-chain` | Audit lockfiles, CVEs, lifecycle scripts, and risky defaults in read-only mode. |
| [**Pre-Flight Backup & Rollback Playbook**](./safe-change-protocols/pre-flight-backup-and-rollback.md) | `safe-change-protocols` | `backup`, `rollback`, `safety`, `ops`, `migration` | Build a verified backup, smoke test, and instant rollback plan before risky changes. |
