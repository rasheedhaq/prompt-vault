---
title: "Disk Space & Safe Cache Cleanup"
category: "01-system-and-network"
subcategory: "os-and-hardware"
tags: [disk, storage, cleanup, cache, docker, node_modules, windows, macos, linux, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Disk Space & Safe Cache Cleanup

## Why & When to Use
- Use when your SSD is nearly full and you need to reclaim gigabytes quickly without accidentally deleting project source files, photos, or active databases.
- Targets regenerable developer and OS caches (`node_modules`, Python/uv/pip caches, Docker dangling images, package manager caches, temp installers).

## Copy-Paste Prompt

```markdown
Help me safely diagnose what is eating disk space on `<DRIVE_OR_PATH>` and reclaim space without risking personal files or active projects. Do NOT delete, purge, or move anything until I explicitly approve the exact list.

### SAFETY RULES
- Read-only discovery first. Never run destructive cleanup commands automatically.
- Never delete files inside personal Documents/Desktop/Photos/source code folders—only target regenerable caches, temp files, or items I explicitly confirm.
- Distinguish clearly between **100% safe regenerable caches** and **review-needed large files** (e.g., old ISOs, VM images, Downloads, Docker volumes).

### STEP 1: STORAGE BREAKDOWN
1. Report total, used, and free space on the target drive/volume.
2. Scan top-level space consumers and find the largest folders/files (`> 500 MB`).
3. Specifically check common silent space hogs:
   - Package & build caches (`npm`, `pnpm`, `yarn`, `pip`, `uv`, `cargo`, `gradle`, `maven`, `.cache`)
   - Stale `node_modules` or `.venv` directories in inactive projects (include last-modified date!)
   - Docker images, build cache, and unused containers (warn clearly before touching volumes!)
   - OS temp files, update caches, crash dumps, and Recycle Bin / Trash

### STEP 2: RANKED CLEANUP TABLE
4. Present a table with: `# | Target Path / Scope | Est. Reclaimable GB | Risk (Safe / Review) | Side Effect of Deleting`.
5. Ask me which numbered items I want to clean, run only the approved cleanup commands, and report exact GB reclaimed.
```

## What It Checks / Key Guardrails
- Separates regenerable build caches from stateful data like Docker volumes or active Downloads.
- Includes last-modified timestamps on stale `node_modules` / `.venv` folders so you don't nuke an active workspace mid-build.

## Expected Output
- A ranked storage table showing reclaimable GB, risk level, and side effects, followed by exact GB freed after approved execution.
