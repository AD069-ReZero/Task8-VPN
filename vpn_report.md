# VPN Report — Windscribe Chrome Extension
**Submitted By:** Aritra Adak  
**Task:** 8 — Working with VPNs 

---

## 1. Objective
Understand the role of VPNs in protecting privacy and securing communication by using Windscribe's Chrome extension and documenting setup, connection verification, and a short analysis.

---

## 2. Tools & Resources
- Windscribe Chrome extension (Free plan)
- Google Chrome browser
- https://windscribe.com/what-is-my-ip — to check public IP and approximate location

---

## 3. Environment / Preconditions
- Windows 11 machine
- Active internet connection
- Windscribe account (free)

---

## 4. Steps Taken (Detailed)
1. **Install extension**
   - Open Chrome Web Store → search “Windscribe” → Add to Chrome → Add extension.

2. **Account setup**
   - Created a Windscribe free account at windscribe.com with email and password.
   - Confirmed account via email if prompted.

3. **Login**
   - Click Windscribe icon on Chrome toolbar → Sign in with account credentials.

4. **Connection**
   - Selected **Best Location** from the extension and clicked **Connect**.
   - Waited until the extension showed a **Connected** badge.

5. **Verification**
   - Before connection: visited `https://windscribe.com/what-is-my-ip` and saved `ip_before.png`.
   - After connection: revisited the site and saved `ip_after.png` showing a new IP and changed location.
   - Saved extension connected screenshot as `windscribe_connected.png`.

6. **Disconnect**
   - Click extension → Disconnect.
   - Optionally re-checked IP to ensure it returned to original (`ip_disconnected.png`).

---

## 5. Observations & Evidence
- **Before connection**
  - IP: saved as `ip_before.png`.
- **During connection**
  - Windscribe status: **Connected** — saved as `windscribe_connected.png`.
- **After connection**
  - IP changed to an address owned by the selected Windscribe exit node — saved as `ip_after.png`.

---

## 6. Technical Notes
- **Scope of protection:** Windscribe Chrome extension secures browser traffic and some extension-level features (adblocking, tracker blocking depending on plan). It does **not** automatically tunnel traffic for non-browser apps (desktop apps, OS-level services) unless the Windscribe desktop client (full VPN) is used.
- **Encryption & Protocols:** Windscribe uses secure VPN protocols (WireGuard or OpenVPN for desktop clients). Chrome extension typically creates an HTTPS-style proxy and tunnels browser traffic; encryption is applied between your browser and Windscribe servers.
- **DNS:** Windscribe uses its own DNS while connected to prevent DNS leaks. (Verify DNS using dnsleaktest.com if needed.)

---

## 7. Benefits Observed
- Public IP and apparent location changed, improving privacy.
- Browser-level tracking and some geo-restrictions bypassed.
- Quick and easy setup (extension-based).

---

## 8. Limitations
- **Browser-only protection:** Chrome extension protects browser traffic only. Other apps still use your real IP unless the desktop client is running.
- **Not absolute anonymity:** VPN hides your IP but the provider can log metadata (check provider privacy policy). Combine with secure practices for more privacy.
- **Performance:** Potential latency increase and slight speed reduction depending on server distance and load.
- **Free plan limits:** Windscribe free plan has data and server limitations (10 GB/month by verification, limited locations).

---

## 9. Security & Privacy Recommendations
- Use strong, unique passwords for your VPN account and enable multi-factor authentication if available.
- Prefer desktop VPN client if you want system-wide protection (not just the browser).
- Check your VPN's privacy policy and logging practices before trusting it for sensitive activities.
- Combine VPN with HTTPS-only browsing and privacy extensions (uBlock Origin, Privacy Badger) for stronger protection.

---

## 10. Conclusion
The Windscribe Chrome extension successfully completed the task objectives: it changed my public IP and routed browser traffic through the VPN, demonstrating practical VPN usage for privacy. The extension is suitable for quick browser-level privacy needs and assignments; for stronger system-wide privacy, use the Windscribe desktop client or a full VPN solution.

---

## 11. Evidence Files
- `screenshots/ip_before.png`
- `screenshots/windscribe_connected.png`
- `screenshots/ip_after.png`
- `screenshots/ip_disconnected.png`

---
