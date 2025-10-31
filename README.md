# Task 8: Working with VPNs — Windscribe Chrome Extension

## 🔍 Objective
Hands-on experience using a VPN (Windscribe Chrome extension) to protect privacy and understand how VPNs change IP and route traffic.

## 🧰 Tools Used
- **Windscribe** (Chrome extension, Free plan)
- **windscribe.com/what-is-my-ip** for IP verification
- **Browser**: Google Chrome

## ⚙️ Files in this repository
- `commands.txt` — commands and steps used (this file)
- `vpn_report.md` — detailed report about VPN setup and findings
- `screenshots/`
  - `ip_before.png` — IP before VPN
  - `windscribe_connected.png` — Windscribe extension showing "Connected"
  - `ip_after.png` — IP after VPN
  - `ip_disconnected.png` — IP after disconnect

## 🪜 Steps Performed (summary)
1. Installed Windscribe Chrome extension from the Chrome Web Store.
2. Created and logged into a free Windscribe account.
3. Connected to a free server (Best Location / United States).
4. Verified the IP changed using `https://windscribe.com/what-is-my-ip`.
5. Took screenshots showing connected status and IP change.
6. Disconnected and verified original IP returned.
7. Wrote this report and `vpn_report.md` for details on encryption, protocols, benefits, and limitations.

## 📸 Screenshots
See `/screenshots/` for proof images of connection and IP verification.

## 📘 Short Summary
Using Windscribe’s Chrome extension successfully changed my public IP and routed browser traffic through the VPN. The VPN provides encryption for browser traffic (extension-level tunneling) and improves privacy, though it does not guarantee full anonymity across all apps.

## 🧾 How to reproduce
1. Install Windscribe Chrome extension.
2. Sign up / Sign in.
3. Click the extension icon → Select a free server → Connect.
4. Visit `https://windscribe.com/what-is-my-ip` to confirm IP change.
5. Save screenshots and push files to GitHub.

**Submitted by:** Aritra Adak  
**Task:** 8 — Working with VPNs
