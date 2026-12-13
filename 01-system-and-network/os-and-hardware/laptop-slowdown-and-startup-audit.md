---
title: "Laptop Slowdown, Startup & Resource Audit"
category: "01-system-and-network"
subcategory: "os-and-hardware"
tags: [laptop, performance, cpu, ram, battery, startup, windows, macos, linux, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Laptop Slowdown, Startup & Resource Audit

## Why & When to Use
- Use when your laptop fan spins loudly, battery drains quickly, apps lag, or boot time slows to a crawl.
- Separates real hardware bottlenecks (RAM swapping, thermal throttling, failing SSD) from software bloat (startup apps, background updaters, runaway browser tabs) without blindly killing critical OS services.

## Copy-Paste Prompt

```markdown
Act as my systems performance engineer and diagnose why my laptop (<OS_NAME_OR_AUTO_DETECT>) feels slow, hot, or drains battery fast. Start strictly in read-only mode—do NOT kill processes, disable services, or change power/registry settings until I approve specific items.

### SAFETY RULES
- Never terminate core OS/security processes or delete user files without explicit confirmation.
- Never print environment variables, tokens, or personal usernames/paths if sharing diagnostics—mask `<USER>` where appropriate.
- If a fix requires elevated/admin privileges, clearly mark it `[ADMIN REQUIRED]` and provide the exact command for me to review.

### STEP 1: HARDWARE & SYSTEM SNAPSHOT
1. Check OS version, uptime, CPU model/load, thermal/power plan status, total vs. available RAM (and swap/pagefile pressure), and system drive free space (flag if free space is `< 15%`).
2. Check battery health (design capacity vs. full charge capacity, cycle count) if running on a laptop.

### STEP 2: TOP RESOURCE HOGS & STARTUP BLOAT
3. List the top 10 processes by CPU, top 10 by RAM, and top disk/network I/O consumers right now. Explain what each non-obvious process actually does in plain English.
4. List all login/startup items, scheduled background updaters, and heavy background services (cloud sync clients, Electron helpers, telemetry/updater daemons).

### STEP 3: PRIORITIZED OPTIMIZATION PLAN
5. Group findings into:
   - **Immediate Quick Wins** (safe to close/pause right now)
   - **Startup & Background Cleanup** (apps to disable from auto-start, keeping auto-update safety intact)
   - **Hardware / Storage Bottlenecks** (low disk space, RAM saturation, dust/thermals, aging battery)
6. Ask which numbered actions I approve, apply only approved ones, and show a **Before vs. After** resource snapshot.
```

## What It Checks / Key Guardrails
- Checks uptime (long uptimes without reboot often cause memory leaks), free disk headroom (SSDs slow down sharply above ~85–90% full), swap thrashing, and startup bloat.
- Enforces read-only inspection first and plain-English explanations before touching any service.

## Expected Output
- A clean hardware/resource health table, top CPU/RAM/startup offenders in plain English, and a ranked fix checklist awaiting approval.
