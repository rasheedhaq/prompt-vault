# Prompt Vault

A personal, battle-tested collection of practical prompts covering **coding**, **laptop & system skills**, and **everyday life skills**—designed to work cleanly across **Antigravity**, **OpenAI Codex**, and **Claude Code**.

Every prompt in this repository is:
- **Tested & Practical:** Refined around real failure modes, edge cases, and clear deliverables.
- **Sanitized:** Zero personal data, credentials, private IPs, or machine-specific paths.
- **Safety-First:** Read-only diagnostics and explicit user approval before any system, router, or file mutation.
- **Multi-Agent Ready:** Plain Markdown with structured tags so humans and coding agents can search, copy, or automate them easily.

---

## Top-Level Categories (6 Categories)

| # | Category | Subcategories | Focus |
| :- | :--- | :--- | :--- |
| **01** | [**System & Network**](./01-system-and-network/README.md) | `network-diagnostics` · `os-and-hardware` · `local-devices-and-iot` | Laptop slowdowns, disk cleanup, Bluetooth/USB fixes, Wi-Fi & router audits |
| **02** | [**Coding & Architecture**](./02-coding-and-architecture/README.md) | `debugging-and-root-cause` · `code-review-and-refactoring` · `system-design-and-planning` | Root-cause debugging, senior PR reviews, practical specs & trade-offs |
| **03** | [**Automation & Workflows**](./03-automation-and-workflows/README.md) | `cli-and-scripting` · `git-and-ci-cd` · `prompt-ops` | Dry-run file scripts, Git rescue workflows, prompt-vault maintenance |
| **04** | [**Research & Learning**](./04-research-and-learning/README.md) | `codebase-exploration` · `tech-comparisons-and-decisions` · `learning-and-explainers` | Fast repo onboarding, tool comparisons, first-principles explainers |
| **05** | [**Security & Safety**](./05-security-and-safety/README.md) | `credential-and-secret-hygiene` · `repo-and-dependency-audits` · `safe-change-protocols` | Pre-push secret scans, dependency audits, verified backup & rollback plans |
| **06** | [**Life Skills**](./06-life-skills/README.md) | `decision-and-planning` · `communication-and-writing` · `personal-ops-and-habits` | Decision matrices, high-stakes emails/negotiation, habits, budget/subscription audits |

---

## Searchable Prompt Index

| Prompt | Category / Subcategory | Tags | Compatible With | Summary |
| :--- | :--- | :--- | :--- | :--- |
| [**Wi-Fi Speed, Channel & Security Audit**](./01-system-and-network/network-diagnostics/wifi-speed-and-security-audit.md) | `01-system-and-network` / `network-diagnostics` | `wifi`, `router`, `dns`, `latency`, `security` | Antigravity, Codex, Claude Code | Diagnose slow Wi-Fi (band flapping, WMM, DNS, hogs, connected devices) with zero unapproved changes. |
| [**Laptop Slowdown, Startup & Resource Audit**](./01-system-and-network/os-and-hardware/laptop-slowdown-and-startup-audit.md) | `01-system-and-network` / `os-and-hardware` | `laptop`, `performance`, `cpu`, `ram`, `battery`, `startup` | Antigravity, Codex, Claude Code | Diagnose CPU/RAM/battery drain and startup bloat safely before touching services. |
| [**Disk Space & Safe Cache Cleanup**](./01-system-and-network/os-and-hardware/disk-space-and-cache-cleanup.md) | `01-system-and-network` / `os-and-hardware` | `disk`, `storage`, `cleanup`, `cache`, `docker` | Antigravity, Codex, Claude Code | Find largest folders and regenerable dev/OS caches with approval-gated cleanup. |
| [**Bluetooth, Audio & Peripheral Troubleshooter**](./01-system-and-network/local-devices-and-iot/bluetooth-audio-and-peripheral-fix.md) | `01-system-and-network` / `local-devices-and-iot` | `bluetooth`, `audio`, `usb`, `dock`, `laptop` | Antigravity, Codex, Claude Code | Fix muffled headset call audio (HFP vs A2DP), mic drops, and USB/dock disconnects. |
| [**Root-Cause Bug Hunter**](./02-coding-and-architecture/debugging-and-root-cause/root-cause-bug-hunter.md) | `02-coding-and-architecture` / `debugging-and-root-cause` | `debugging`, `root-cause`, `reproduction`, `testing` | Antigravity, Codex, Claude Code | Reproduce first, trace call paths, fix root causes, and verify with a regression test. |
| [**Senior Code & Diff Review**](./02-coding-and-architecture/code-review-and-refactoring/senior-pr-and-diff-review.md) | `02-coding-and-architecture` / `code-review-and-refactoring` | `code-review`, `pr-review`, `refactoring`, `quality` | Antigravity, Codex, Claude Code | Severity-ranked review for bugs, security edge cases, complexity, and missing tests. |
| [**Practical Architecture & Implementation Spec**](./02-coding-and-architecture/system-design-and-planning/practical-architecture-and-spec.md) | `02-coding-and-architecture` / `system-design-and-planning` | `architecture`, `system-design`, `planning`, `trade-offs` | Antigravity, Codex, Claude Code | Turn an idea into a right-sized spec with non-goals, failure modes, and milestones. |
| [**Safe Batch File & Folder Automation**](./03-automation-and-workflows/cli-and-scripting/safe-batch-file-automation.md) | `03-automation-and-workflows` / `cli-and-scripting` | `scripting`, `batch`, `powershell`, `bash`, `dry-run` | Antigravity, Codex, Claude Code | Build bulk rename/sort/dedupe scripts with mandatory dry-run and undo manifest. |
| [**Git Rescue & Clean Branch Audit**](./03-automation-and-workflows/git-and-ci-cd/git-rescue-and-clean-history.md) | `03-automation-and-workflows` / `git-and-ci-cd` | `git`, `recovery`, `rebase`, `branch` | Antigravity, Codex, Claude Code | Safely untangle detached HEAD, conflicts, or messy history with a backup branch first. |
| [**Save Prompt to Git Repo**](./03-automation-and-workflows/prompt-ops/save-prompt-to-repo.md) | `03-automation-and-workflows` / `prompt-ops` | `git`, `prompts`, `sanitization`, `meta-prompt` | Antigravity, Codex, Claude Code | Extract a reusable prompt from any chat, strip all PII/secrets, categorize it, and push to Git. |
| [**New Codebase Rapid Onboarding**](./04-research-and-learning/codebase-exploration/new-repo-rapid-onboarding.md) | `04-research-and-learning` / `codebase-exploration` | `onboarding`, `architecture`, `codebase`, `exploration` | Antigravity, Codex, Claude Code | Map stack, entry points, data flow, and verified local run/test commands fast. |
| [**Evidence-Based Tech & Tool Comparison**](./04-research-and-learning/tech-comparisons-and-decisions/evidence-based-tech-comparison.md) | `04-research-and-learning` / `tech-comparisons-and-decisions` | `comparison`, `tools`, `trade-offs`, `research` | Antigravity, Codex, Claude Code | Compare options against your real constraints with a single winner and flip triggers. |
| [**First-Principles Concept Explainer**](./04-research-and-learning/learning-and-explainers/first-principles-concept-explainer.md) | `04-research-and-learning` / `learning-and-explainers` | `learning`, `explainer`, `mental-model`, `study` | Antigravity, Codex, Claude Code | Learn any topic from problem → analogy → worked example → misconceptions → quiz. |
| [**Pre-Push Secret & PII Leak Audit**](./05-security-and-safety/credential-and-secret-hygiene/pre-push-secret-and-pii-scan.md) | `05-security-and-safety` / `credential-and-secret-hygiene` | `security`, `secrets`, `pii`, `git`, `pre-push` | Antigravity, Codex, Claude Code | Scan working tree and Git history for leaked keys, tokens, or personal info before pushing. |
| [**Repo & Dependency Security Audit**](./05-security-and-safety/repo-and-dependency-audits/repo-and-dependency-security-audit.md) | `05-security-and-safety` / `repo-and-dependency-audits` | `security`, `dependencies`, `audit`, `cve`, `supply-chain` | Antigravity, Codex, Claude Code | Audit lockfiles, CVEs, lifecycle scripts, and risky defaults in read-only mode. |
| [**Pre-Flight Backup & Rollback Playbook**](./05-security-and-safety/safe-change-protocols/pre-flight-backup-and-rollback.md) | `05-security-and-safety` / `safe-change-protocols` | `backup`, `rollback`, `safety`, `ops`, `migration` | Antigravity, Codex, Claude Code | Build a verified backup, smoke test, and instant rollback plan before risky changes. |
| [**Clear-Headed Decision Matrix**](./06-life-skills/decision-and-planning/clear-headed-decision-matrix.md) | `06-life-skills` / `decision-and-planning` | `decisions`, `life-skills`, `priorities`, `planning` | Antigravity, Codex, Claude Code | Weigh life or career choices with criteria, reversibility, and pre-mortem checks. |
| [**High-Stakes Email, Feedback & Negotiation Drafter**](./06-life-skills/communication-and-writing/high-stakes-message-and-negotiation.md) | `06-life-skills` / `communication-and-writing` | `communication`, `negotiation`, `writing`, `life-skills` | Antigravity, Codex, Claude Code | Draft clear, calm, effective messages with 3 tone options and zero fluff. |
| [**Sustainable Habit & Weekly Reset Planner**](./06-life-skills/personal-ops-and-habits/sustainable-habit-and-weekly-reset.md) | `06-life-skills` / `personal-ops-and-habits` | `habits`, `productivity`, `planning`, `life-skills` | Antigravity, Codex, Claude Code | Build realistic routines around energy levels and minimum viable daily reps. |
| [**Subscription, Bill & Budget Leak Audit**](./06-life-skills/personal-ops-and-habits/subscription-and-budget-leak-audit.md) | `06-life-skills` / `personal-ops-and-habits` | `finance`, `budget`, `subscriptions`, `life-skills` | Antigravity, Codex, Claude Code | Spot silent recurring leaks and high-ROI cuts from an anonymized expense list. |
| [**Office Work Inventory & Safe Summary (Microsoft 365 Copilot)**](./06-life-skills/personal-ops-and-habits/office-work-inventory-copilot.md) | `06-life-skills` / `personal-ops-and-habits` | `copilot`, `work-summary`, `inventory`, `resume`, `privacy`, `life-skills` | Microsoft 365 Copilot | Build a private, source-backed work inventory and a public-safe draft from records you select, with no publication. |

---

## How to Search This Repo

- **By Category / Subcategory:** Browse the `01-*` through `06-*` folders above.
- **By Tag or Keyword (CLI):**
  ```bash
  rg -n "tags:|laptop|debugging|life-skills|security" .
  ```
- **On GitHub:** Press `/` in the repo view to jump to any file, or use GitHub search with `path:06-life-skills/` or keyword tags like `laptop`, `debugging`, `habits`, `security`.

---

## How to Use Prompts Across Tools

| Tool | Best Way to Run a Prompt |
| :--- | :--- |
| **Antigravity** | Paste the prompt block into chat, or reference the file path directly (e.g., *"Run the prompt in `laptop-slowdown-and-startup-audit.md`"*). |
| **OpenAI Codex** | Paste the prompt block in Codex CLI/IDE chat, or pass it with workspace context so Codex can run read-only CLI checks first. |
| **Claude Code** | Paste into Claude Code, or save favorite prompts under `.claude/commands/` as custom slash commands. |

---

## Adding a New Prompt

1. Pick the best fit among the **6 categories** (`01-system-and-network` through `06-life-skills`) and an existing subcategory (or create a focused subcategory only when needed).
2. Copy [`TEMPLATE.md`](./TEMPLATE.md).
3. Strip **all** personal data (usernames, local paths, SSIDs, MAC addresses, passwords, tokens, serial numbers, account IDs).
4. Add a row to the **Searchable Prompt Index** above and in the category's `README.md`.
