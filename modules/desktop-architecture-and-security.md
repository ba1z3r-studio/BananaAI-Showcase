[<- Back to BananaAI Overview](../README.md) | [AI Analysis & Batch Tracking](ai-analysis-and-tracking.md) | **Architecture, Security & Buyout**

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="340">
  </picture>
</p>

<h1 align="center">Desktop Architecture, Local Security & Buyout Package</h1>

<p align="center">
  <strong>Technical due-diligence overview for buyers evaluating BananaAI for turnkey acquisition.</strong>
</p>

<p align="center">
  <img alt="Build: 0 Warnings / 0 Errors" src="https://img.shields.io/badge/Build-0%20Warnings%20%2F%200%20Errors-15803D?style=for-the-badge">
  <img alt="Tests: 114/114 Passing" src="https://img.shields.io/badge/Tests-114%2F114%20Passing-0A0A0A?style=for-the-badge">
  <img alt="Availability: Source-Code Buyout (AS-IS)" src="https://img.shields.io/badge/Availability-Source--Code%20Buyout%20(AS--IS)-EA580C?style=for-the-badge">
</p>

> **Public Showcase Only:** Source code and compiled binaries are proprietary and are not publicly distributed.

---

## Desktop Architecture & UX Craft

- **Target Runtime:** `.NET 10` (`net10.0-windows`) native WinForms application with custom-painted modern UI components.
- **Responsive Scaling:** Verified across windowed (`1440x900`) and maximized/full-screen (`1920x1080+`) viewports with DPI-aware rescaling and taskbar-aware maximize behavior.
- **Complete Interactive Shell:** Includes Light, Dark, and System theme switching, `Ctrl+K` Command Palette navigation, smooth 60fps UI transitions, toast notification host, and slide-over batch detail drawer.
- **Full Screen Coverage:** `Sign In`, `Create Account`, `Dashboard`, 5-state `Analyze Image` (empty, ready, analyzing, complete, recoverable error), `Banana Records`, `Ripeness Tracking`, `Analysis History`, `Reports`, `Batch Detail`, and 4-tab `Settings`.

---

## Local-First Storage & Security Controls

BananaAI is built to run on the user's own Windows workstation without requiring an external backend database server:

| Security / Storage Area | Implemented Behavior |
| :--- | :--- |
| **Account Authentication** | Versioned `600,000`-iteration PBKDF2 password hashing with legacy hash upgrade and login lockout protection. |
| **API Key Storage** | Per-user **Windows DPAPI** encryption (`gemini.<userId>.key.dpapi`) with explicit corruption detection and safe sign-out field resets. |
| **Local Database** | Embedded **SQLite** database (`%LocalAppData%\BananaAI\`) storing users, batches, observations, and analysis history. |
| **Image Upload Hardening** | Byte-derived MIME detection, strict image dimension/decode limits, safe error messaging, and hash-aware asset cleanup. |
| **Accessibility & UI Polish** | Sortable table header accessibility and verified color contrast checked by automated tests. |

---

## Verified Quality Baseline

Before being frozen for commercial handover, BananaAI passed full build and automated test checks:

- **Solution Build:** `0 Warning(s), 0 Error(s)`
- **Automated Test Suite (`BananaAI.Tests`):** **`114/114` passing** (`0` failed, `0` skipped) across both Debug and Release configurations
- **Visual Verification:** Inspected across windowed (`1440x900`) and full-screen (`1920x1080`) renders

---

## Complete Source-Code Buyout (AS-IS) Handover Flow

1. **Inquiry & Terms:** Contact us via [GitHub Issues](https://github.com/ba1z3r-studio/BananaAI-Showcase/issues) to choose either Exclusive Full Buyout or Non-Exclusive Source License terms.
2. **Agreement Signature:** Execute the Source Code Sale & IP Assignment Agreement (sold strictly on an **AS-IS** basis; buyer selects and clears their own commercial brand name).
3. **Payment & Clean Export Handover:** Upon cleared payment, receive the clean, secret-free `.NET 10` repository, full `114`-test suite, SQLite schema, and project documentation verified to build from scratch.

---

## Next

- [<- View AI Analysis & Batch Tracking Screens](ai-analysis-and-tracking.md)
- [<- Back to BananaAI Overview](../README.md)
- Ready to discuss buyout terms? Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/BananaAI-Showcase/issues).

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
