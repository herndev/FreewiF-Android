# FreewiF

**Peso WiFi Vulnerability Tester** — v2.0.3

A specialized Android application for testing Peso WiFi gateway vulnerabilities. Provides an integrated platform for bypassing authentication, creating admin accounts, and generating access vouchers on supported networks.

<img src="https://img.shields.io/badge/CODE-BY_HERNDEV-2ea44f?style=for-the-badge&logo=github" alt="HERNDEV">

<div style="display: flex; gap: 10px; flex-wrap: wrap;">
  <img src="assets/6e63976b-ea0d-4d17-94c2-ed4b3ecddaf2.jpeg" width="200"/>
  <img src="assets/bfe49431-b450-4838-94cf-590674a5fdbe.jpeg" width="200"/>
  <img src="assets/e7f045d1-1ab1-4e63-83ee-7cb313f40900.jpeg" width="200"/>
</div>

> **Disclaimer:** Use only on networks you own or have explicit permission to test. This tool is for authorized security testing and educational purposes only.
---

## Features

### Network Interaction
- **Built-in Browser** — Integrated WebView for navigating Peso WiFi gateways
- **Auto Login** — One-tap admin authentication bypass
- **Account Creation** — Generate new admin accounts on vulnerable portals
- **Voucher Generation** — Create free access vouchers for unlimited internet
- **Network Detection** — Identify supported Peso WiFi gateway versions

### Diagnostics
- IP Address Display
- Gateway Vulnerability Status
- Network Information Panel

---

## Tech Stack

| Layer | Technology |
|-------|------------|
| Platform | Android (Native) |
| Language | Java / Kotlin |
| Min SDK | Android 5.0 (API 21) |
| Architecture | MVVM |

---

## Installation

1. Download the latest **APK** from the [Releases](../../releases) page.
2. On your device, open **Settings → Apps → Special app access → Install unknown apps**.
3. Enable installation for your file manager or browser.
4. Open the downloaded APK and tap **Install**.
5. Open **FreewiF** from your app drawer.

> On first launch, grant **Location** and **WiFi** permissions for the app to function properly.

---

## Usage

1. **Connect** — Join any Peso WiFi hotspot from your phone's WiFi settings
2. **Launch** — Open FreewiF; the dashboard loads with a built-in browser pointed at the gateway
3. **Check** — Tap the network info icon to verify vulnerability status
4. **Act** — Use the action buttons:
   - **Login Admin** — Bypass admin authentication
   - **Create Account** — Add a new admin user
   - **Generate Voucher** — Create free access
   - **Open Portal** — View main portal page
   - **Refresh** — Reload current page

---

## Security Notice

FreewiF is intended for **authorized penetration testing only**. Only use these tools against systems you own or have explicit written permission to test. Unauthorized access to computer systems may violate computer fraud and abuse laws in your jurisdiction.
