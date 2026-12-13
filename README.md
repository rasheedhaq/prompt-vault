# Agent Prompts Library

A curated, searchable collection of practical, battle-tested prompts designed to work across **Antigravity**, **OpenAI Codex**, and **Claude Code**.

Every prompt in this repository is:
- **Sanitized:** Zero personal data, credentials, private IPs, or machine-specific paths.
- **Safety-First:** Read-only diagnostics and explicit user approval before any system, router, or file mutation.
- **Multi-Agent Ready:** Plain Markdown with structured tags so humans and coding agents can search, copy, or automate them easily.

---

## Top-Level Categories (5 Base Categories)

| # | Category | Subcategories | Focus |
| :- | :--- | :--- | :--- |
| **01** | [**System & Network**](./01-system-and-network/README.md) | `network-diagnostics` · `os-and-hardware` · `local-devices-and-iot` | Wi-Fi tuning, router audits, OS cleanup, home-lab troubleshooting |
| **02** | [**Coding & Architecture**](./02-coding-and-architecture/README.md) | `debugging-and-root-cause` · `code-review-and-refactoring` · `system-design-and-planning` | Root-cause analysis, refactoring, specs, architecture trade-offs |
| **03** | [**Automation & Workflows**](./03-automation-and-workflows/README.md) | `cli-and-scripting` · `git-and-ci-cd` · `prompt-ops` | Shell automation, Git workflows, prompt-repo maintenance |
| **04** | [**Research & Learning**](./04-research-and-learning/README.md) | `codebase-exploration` · `tech-comparisons-and-decisions` · `learning-and-explainers` | Codebase mapping, tool comparisons, clear mental models |
| **05** | [**Security & Safety**](./05-security-and-safety/README.md) | `credential-and-secret-hygiene` · `repo-and-dependency-audits` · `safe-change-protocols` | Secret scanning, permission audits, rollback-safe playbooks |

---

## Searchable Prompt Index

| Prompt | Category / Subcategory | Tags | Compatible With | Summary |
| :--- | :--- | :--- | :--- | :--- |
| [**Wi-Fi Speed, Channel & Security Audit**](./01-system-and-network/network-diagnostics/wifi-speed-and-security-audit.md) | `01-system-and-network` / `network-diagnostics` | `wifi`, `router`, `dns`, `latency`, `security`, `windows`, `macos`, `linux` | Antigravity, Codex, Claude Code | Diagnose slow Wi-Fi (speed, jitter, band flapping, WMM, DNS, background hogs, connected devices) with zero unapproved changes. |
| [**Save Prompt to Git Repo**](./03-automation-and-workflows/prompt-ops/save-prompt-to-repo.md) | `03-automation-and-workflows` / `prompt-ops` | `git`, `prompts`, `sanitization`, `meta-prompt`, `workflow` | Antigravity, Codex, Claude Code | Extract a reusable prompt from any chat, strip all PII/secrets, categorize it, update indexes, and push to Git. |

---

## How to Search This Repo

- **By Category / Subcategory:** Browse the `01-*` through `05-*` folders above.
- **By Tag or Keyword (CLI):**
  ```bash
  rg -n "tags:|wifi|dns|security" .
  ```
- **On GitHub:** Press `/` in the repo view to jump to any file, or use GitHub search with `path:01-system-and-network/` or keyword tags like `wifi`, `debugging`, `security`.

---

## How to Use Prompts Across Tools

| Tool | Best Way to Run a Prompt |
| :--- | :--- |
| **Antigravity** | Paste the prompt block into chat, or reference the file path directly (e.g., *"Run the prompt in `wifi-speed-and-security-audit.md`"*). |
| **OpenAI Codex** | Paste the prompt block in Codex CLI/IDE chat, or pass it with workspace context so Codex can run read-only CLI checks first. |
| **Claude Code** | Paste into Claude Code, or save favorite prompts under `.claude/commands/` as custom slash commands. |

---

## Adding a New Prompt

1. Pick the best fit among the **5 base categories** and an existing subcategory (or create a focused subcategory only when needed).
2. Copy [`TEMPLATE.md`](./TEMPLATE.md).
3. Strip **all** personal data (usernames, local paths, SSIDs, MAC addresses, passwords, tokens, serial numbers).
4. Add a row to the **Searchable Prompt Index** above and in the category's `README.md`.
