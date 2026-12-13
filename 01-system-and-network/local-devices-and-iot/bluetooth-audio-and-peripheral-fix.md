---
title: "Bluetooth, Audio & Peripheral Troubleshooter"
category: "01-system-and-network"
subcategory: "local-devices-and-iot"
tags: [bluetooth, audio, usb, dock, drivers, laptop, hardware, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Bluetooth, Audio & Peripheral Troubleshooter

## Why & When to Use
- Use when Bluetooth headphones sound muffled on calls, mics stop working, USB-C docks/monitors flicker, or peripherals randomly sleep/disconnect.
- Pinpoints common traps like HFP/HSP hands-free profile switching, USB selective suspend, and duplicate audio endpoints.

## Copy-Paste Prompt

```markdown
Diagnose my issue with `<DEVICE_OR_SYMPTOM>` (e.g., Bluetooth headset audio dropping/sounding robotic, mic not detected, USB-C monitor/dock disconnecting) on `<OS_NAME_OR_AUTO_DETECT>`. Inspect in read-only mode first and ask before changing drivers, power settings, or Bluetooth pairings.

### STEP 1: HARDWARE & PROFILE INVENTORY
1. List active audio input/output devices, Bluetooth adapters/paired devices, and USB/display controllers relevant to `<DEVICE_OR_SYMPTOM>`.
2. Check for known traps:
   - Bluetooth headset switching between **A2DP (high-quality stereo)** and **HFP/HSP (low-bandwidth call mode)** when an app opens the microphone
   - Multiple virtual audio drivers or wrong default communications device
   - OS USB/PCIe power-saving settings putting the adapter or dock to sleep
   - Recent driver errors or disconnected/ghost device entries

### STEP 2: ROOT CAUSE & STEP-BY-STEP FIXES
3. Explain the most likely root cause in plain English.
4. Provide a ranked list of fixes from zero-risk (switching default input/output profile, disabling Hands-Free Telephony if using a separate mic) to driver/power-plan updates.
5. Apply only approved changes (or guide me through GUI toggles when cleaner) and verify the fix with a quick test.
```

## What It Checks / Key Guardrails
- Specifically catches the classic Bluetooth A2DP vs. HFP bandwidth cliff (why music turns to "AM radio" whenever Zoom/Discord/Meet opens the headset mic).
- Avoids blind driver uninstalls until read-only device state and power settings are checked.

## Expected Output
- Active device/profile inventory, root-cause explanation, and ranked reversible fixes.
