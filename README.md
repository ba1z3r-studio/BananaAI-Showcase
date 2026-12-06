<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="assets/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="assets/ba1z3r-logo-horizontal-light.svg" width="380">
  </picture>
</p>

<h1 align="center">BananaAI — Desktop Banana Variety & Ripeness Intelligence</h1>

<p align="center">
  <strong>Standalone Windows desktop application for Philippine banana variety classification, ripeness tracking, and batch quality reporting.</strong>
</p>

<p align="center">
  <img alt="Status: Complete" src="https://img.shields.io/badge/Status-Complete%20%26%20Verified-15803D?style=for-the-badge">
  <img alt="Tests: 114/114 Passing" src="https://img.shields.io/badge/Automated%20Tests-114%2F114%20Passing-0A0A0A?style=for-the-badge">
  <img alt="Availability: Complete Source-Code Buyout" src="https://img.shields.io/badge/Availability-Source--Code%20Buyout%20(AS--IS)-EA580C?style=for-the-badge">
</p>

> **Public Showcase Only:** This repository presents the product overview and UI previews of **BananaAI**. Source code and compiled binaries are proprietary and are **not** publicly distributed.

---

## Overview

**BananaAI** is a completed `.NET 10` Windows desktop application engineered by **BA1Z3R Digital Studio** to help growers, quality managers, and agri-researchers classify Philippine banana varieties (**Cavendish, Lakatan, Latundan, Saba**), estimate peel ripeness and visible quality defects from photos, track harvest batches over time, and export structured reports.

---

## Technical Highlights

- **Platform & Runtime:** `.NET 10` (`net10.0-windows`) WinForms desktop application with responsive windowed (`1440×900`) and full-screen (`1920×1080+`) layouts.
- **Local-First Storage & Security:**
  - Embedded **SQLite** database (`%LocalAppData%\BananaAI\`) — zero cloud database required.
  - Per-user **Windows DPAPI** encryption for Gemini API credentials.
  - Versioned `600,000`-iteration PBKDF2 password hashing and login lockout protection.
- **Structured AI Analysis:** Multimodal banana photo classification returning variety probabilities, ripeness stage, visible surface quality observations (spots, bruising, discoloration), and clear separation between AI estimates and human-confirmed batch observations.
- **Complete Modern Desktop UX:** Light / Dark / System theme support, `Ctrl+K` Command Palette, 60fps smooth transitions, toast notifications, and full end-to-end screens (`Sign In`, `Create Account`, `Dashboard`, 5-state `Analyze Image`, `Banana Records`, `Ripeness Tracking`, `Analysis History`, `Reports`, `Batch Detail`, and 4-tab `Settings`).
- **Verified Quality:** Clean build (`0 warnings, 0 errors`) with **`114/114` passing automated tests**.

---

## UI Previews

### Dashboard — Harvest Overview & Ripeness Distribution
![BananaAI Dashboard](assets/bananaai-dashboard.png)

### Analyze Image — Variety, Ripeness & Surface Quality Estimates
![BananaAI Analyze Image](assets/bananaai-analyze.png)

### Ripeness Tracking — Batch Timeline & Target Windows
![BananaAI Ripeness Tracking](assets/bananaai-ripeness.png)

### Reports — Batch Activity & Quality Summary
![BananaAI Reports](assets/bananaai-reports.png)

*(All screenshots display illustrative sample data.)*

---

## Source-Code Buyout Availability

**BananaAI** is feature-complete, frozen, and available for **Complete Source-Code Buyout (AS-IS)** directly from **BA1Z3R Digital Studio**.

- Clean source handover with full test suite (`114/114` passing) and project documentation.
- Sold strictly on an **AS-IS** basis upon signed Source Code Sale & IP Assignment Agreement and cleared payment.
- Buyer brings their own commercial brand name and Gemini API key.

### Buyout Inquiries
Interested in acquiring the complete BananaAI codebase?
- Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/BananaAI-Showcase/issues) to request buyout terms.

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
