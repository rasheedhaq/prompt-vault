---
title: "Wi-Fi Speed, Channel & Security Audit"
category: "01-system-and-network"
subcategory: "network-diagnostics"
tags: [wifi, router, dns, latency, jitter, bandwidth, security, mac-audit, approval-gated]
compatible_with: [Antigravity, Codex, Claude Code]
risk_level: "approval-gated"
---

# Wi-Fi Speed, Channel & Security Audit

## Why & When to Use
Use this prompt when your internet feels slow, video calls stutter, ping spikes unexpectedly, or you want to verify every device on your home/office Wi-Fi—**without** risking accidental disconnects or exposing router passwords in chat.

### Lessons Baked Into This Prompt
1. **Band flapping hurts more than raw speed:** Many dual-band routers share one SSID for 2.4 GHz and 5 GHz. If your laptop's Wi-Fi adapter has no band preference, it can drop to 2.4 GHz mid-session—causing 72 Mbps caps and 300–1,000 ms latency spikes.
2. **Check WMM (QoS) & secondary/guest SSIDs:** Some ISP routers disable WMM (`802.11e`) on the primary SSID while leaving it enabled on a secondary 5 GHz SSID, silently throttling 802.11n/ac speeds and causing RX packet errors.
3. **Never send partial `PUT` updates blindly to router APIs:** On many ISP router/ONT firmwares, `PUT` performs full-object replacement—omitting fields can wipe the SSID name or disable Wi-Fi. Always back up router settings first and prefer the router's web admin UI for radio edits.
4. **Keep a fallback Wi-Fi safe:** Never modify a secondary/backup SSID at the same time as your active one so you always have a working connection.
5. **Account for randomized MAC addresses:** Modern Android, iOS, and Windows devices use locally-administered (randomized) MACs by default—never auto-block an unknown MAC without checking the LAA bit and confirming with the owner.

---

## Copy-Paste Prompt

```markdown
Act as my local network diagnostic engineer and optimize my Wi-Fi speed and security in plain English. Do NOT modify any router, firewall, or system settings until I explicitly approve them.

### SAFETY RULES (CRITICAL)
- Never ask me to paste my router admin password or Wi-Fi passphrase into this chat.
- Read any local notes or config files in the workspace for context (e.g., gateway IP or known device names), but never print passwords, keys, or tokens in plain text.
- Before any router setting change, guide me to open the router admin URL (e.g., `https://<GATEWAY_IP>`) in my browser, type the password myself, and download a configuration backup first.
- Keep one working fallback Wi-Fi SSID/connection untouched during changes so I am never locked offline.
- Do not block any device until I confirm its identity; note that modern phones/laptops use randomized (locally administered) MAC addresses.

---

### STEP 1: ROUTER & NETWORK BASELINE
1. Detect my default gateway IP, active Wi-Fi interface, current SSID, frequency band (2.4 GHz vs. 5 GHz), channel, link rate (Rx/Tx Mbps), and signal strength/RSSI.
2. Run a baseline download speed, upload speed, and ping/latency + jitter test (to the router gateway and public endpoints like `1.1.1.1` / `8.8.8.8`) and record exact numbers.

### STEP 2: BACKGROUND BANDWIDTH HOG SCAN
3. Measure live idle adapter throughput and inspect active network connections and background processes on this computer (cloud sync like Dropbox/OneDrive/iCloud, OS updates, Delivery Optimization peering, heavy browser tabs, or media caches). Explain what each process is doing in plain English.

### STEP 3: WI-FI CHANNEL, DNS & ROUTER DIAGNOSTICS
4. Scan nearby Wi-Fi networks to check for channel overlap/congestion on my current channel (2.4 GHz vs. 5 GHz) and check if any secondary 5 GHz SSID on my router has cleaner signal/WMM settings.
5. Inspect my current IPv4/IPv6 DNS servers and benchmark DNS resolution latency against Cloudflare (`1.1.1.1`) and Google (`8.8.8.8`).
6. Inspect (read-only if local access exists, or guide me in the router admin panel after backing up config) channel selection, channel width (`20 MHz` vs `40/80 MHz`), band steering, WMM/QoS status, and firmware version.

### STEP 4: PRIORITIZED FIX CHECKLIST
7. Output a numbered, prioritized checklist of fixes ranked by expected speed/latency impact—covering:
   - Zero-risk client/SSID switches (e.g., moving to a clean 5 GHz SSID with WMM enabled)
   - Computer/OS fixes (Wi-Fi adapter `Preferred Band` / `Throughput Booster`, faster DNS, disabling Delivery Optimization peering, pausing heavy cloud sync during calls)
   - Router setting changes (enabling WMM via web UI after backup, narrowing 2.4 GHz width to `20 MHz`, moving off congested channels)
   - Physical placement or reboot guidance (only if uptime/signal warrants it)
   If any Windows/OS change requires Administrator (UAC) elevation, state so clearly and provide the exact commands for me to run.
   Ask me which numbered fixes I approve, apply only approved ones, and re-run the test to show a **Before vs. After** comparison table.

### STEP 5: CONNECTED DEVICE SECURITY AUDIT
8. List every device seen on my network (IP address, MAC address, hostname, OUI vendor lookup or randomized-MAC flag, band/signal, and status). Flag unrecognized devices clearly without blocking them until I confirm which ones I own.
```

---

## Customization Tips
- **Windows / macOS / Linux:** Works on all three OSes; agents automatically adapt CLI tools (`netsh wlan` + PowerShell on Windows, `airport`/`wdutil`/`networksetup` on macOS, `nmcli`/`iw` on Linux).
- **ISP Plan Verification:** If download speeds match across both wired Ethernet and 5 GHz Wi-Fi, you have likely hit your ISP plan ceiling—the prompt helps distinguish Wi-Fi bottlenecks from ISP plan limits.
