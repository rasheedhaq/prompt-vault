---
title: "Save Prompt to Git Repo"
category: "03-automation-and-workflows"
subcategory: "prompt-ops"
tags: [git, prompts, sanitization, meta-prompt, documentation, workflow]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Save Prompt to Git Repo

## Why & When to Use
Use this short meta-prompt in **any** chat session (Antigravity, Codex, or Claude Code) whenever a prompt you just used or refined worked well and you want to archive it into your prompts Git repository—automatically generalized, stripped of personal data, categorized, and indexed.

---

## Copy-Paste Prompt

```markdown
Package the prompt from this session into my prompts git repo (`<PATH_TO_PROMPTS_REPO>`):
1. Refine the prompt using what worked and any edge cases/lessons we discovered.
2. Strip ALL personal info (names, emails, passwords, tokens, SSIDs, MACs, private IPs, serials, local machine paths) and replace specifics with `<PLACEHOLDERS>`.
3. Place it under the best-fitting category and subcategory (keeping the 6-category structure: `01-system-and-network` through `06-life-skills`), using `TEMPLATE.md`, and update `README.md` + the category `README.md` index.
4. Show me a privacy check confirming zero secrets/PII, then commit and push to Git (or give the exact push command if remote auth is needed).
```

---

## Expected Output
- A new `.md` prompt file following `TEMPLATE.md`
- Updated index tables in `README.md` and the matching category `README.md`
- Privacy scan verification and Git commit/push status
