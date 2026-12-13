---
title: "Safe Batch File & Folder Automation"
category: "03-automation-and-workflows"
subcategory: "cli-and-scripting"
tags: [scripting, batch, powershell, bash, python, dry-run, files, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Safe Batch File & Folder Automation

## Why & When to Use
- Use when you need to rename, organize, deduplicate, convert, or clean up dozens/thousands of files on your laptop (Downloads, photos, PDFs, project assets).
- Enforces dry-run previews, filename collision checks, and an undo/mapping log before any file moves or edits happen.

## Copy-Paste Prompt

```markdown
Write a clean, cross-checkable `<POWERSHELL_BASH_OR_PYTHON>` script to automate this file task:

- **Target folder:** `<PATH_TO_FOLDER>`
- **Goal:** `<WHAT_TO_RENAME_SORT_DEDUPLICATE_OR_CONVERT>`

### MANDATORY SAFETY GUARDRAILS
1. **Dry-run by default:** The script MUST run in preview (`-WhatIf` / `--dry-run`) mode first and print exact `old_path -> new_path` (or delete) actions without modifying anything.
2. **Collision & edge-case safety:** Handle spaces/Unicode in filenames, duplicate target names, symlinks, hidden/system files, and read-only files cleanly without overwriting anything silently.
3. **Undo manifest:** Write a timestamped CSV/JSON mapping log (`source, destination, action`) when executing real changes so every move/rename can be reversed.
4. **No silent deletes:** If deduplicating or deleting, move candidates to a review folder (or print checksums) unless I explicitly approve permanent deletion.

### WORKFLOW
- Step 1: Write the script and run it in **dry-run** mode on `<PATH_TO_FOLDER>`.
- Step 2: Show me a sample of the planned changes + summary counts (moved, skipped, collisions).
- Step 3: Wait for my explicit approval before running in live mode.
```

## What It Checks / Key Guardrails
- Eliminates "oops, my rename script overwrote 400 photos into one filename" disasters via collision checks and dry-run defaults.

## Expected Output
- A readable script with dry-run flag, full preview summary, and reversible execution log.
