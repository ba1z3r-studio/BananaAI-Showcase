[<- Back to BananaAI Overview](../README.md) | **Live App Screen Tour** | [Architecture, Security & Buyout](desktop-architecture-and-security.md)

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="../assets/brand/ba1z3r-logo-horizontal-dark.svg">
    <source media="(prefers-color-scheme: light)" srcset="../assets/brand/ba1z3r-logo-horizontal-light.svg">
    <img alt="BA1Z3R Digital Studio" src="../assets/brand/ba1z3r-logo-horizontal-light.svg" width="340">
  </picture>
</p>

<h1 align="center">Live Application Screen Tour (9 Real Views)</h1>

<p align="center">
  <strong>Every screenshot below comes directly from the running .NET 10 Windows desktop application, walking from sign-in through AI classification, batch tracking, and farm reports.</strong>
</p>

<p align="center">
  <img alt="Varieties: Cavendish, Lakatan, Latundan, Saba" src="https://img.shields.io/badge/Varieties-Cavendish%20%7C%20Lakatan%20%7C%20Latundan%20%7C%20Saba-15803D?style=for-the-badge">
  <img alt="Availability: Source-Code Buyout (AS-IS)" src="https://img.shields.io/badge/Availability-Source--Code%20Buyout%20(AS--IS)-EA580C?style=for-the-badge">
</p>

> **Public Showcase Only:** Source code and compiled binaries are proprietary and are not publicly distributed.

---

## Screen-by-Screen Tour

### 1. Sign In
Split-pane local authentication screen with password visibility toggle and lockout protection, backed by local SQLite credentials.

![BananaAI Live Sign In](../assets/screens/01-sign-in.png)

### 2. Create Account
Onboarding screen with password strength enforcement, optional farm or organization name, user role selection, and privacy notice acknowledgement.

![BananaAI Live Create Account](../assets/screens/02-create-account.png)

### 3. Harvest Dashboard
Gives quality managers an immediate snapshot on launch: total images analyzed, tracked batches, quality concerns, a live ripeness distribution donut chart, and batches approaching target ripeness.

![BananaAI Live Dashboard](../assets/screens/03-dashboard.png)

### 4. Analyze Image (3-Step Photo Analysis)
Guides operators through uploading a banana photo (JPG/PNG up to 10 MB) for structured AI estimation of Philippine variety (`Cavendish`, `Lakatan`, `Latundan`, `Saba`), current peel ripeness, and visible surface defects, while keeping AI estimates explicitly distinct from physical observations.

![BananaAI Live Analyze Image](../assets/screens/04-analyze-image.png)

### 5. Banana Records & Batch Filtering
Search and filter every tracked batch by variety, ripeness stage, visible quality, tracking status, or sort order, with pagination and direct CSV export.

![BananaAI Live Banana Records](../assets/screens/05-banana-records.png)

### 6. Ripeness Tracking
Focuses on ripeness progression across active batches with confidence percentages, quality flags, and quick detail inspection so growers spot overripe lots early.

![BananaAI Live Ripeness Tracking](../assets/screens/06-ripeness-tracking.png)

### 7. Analysis History
Chronological log of every analyzed image with photo thumbnails, sortable columns, variety and quality filters, and one-click CSV export.

![BananaAI Live Analysis History](../assets/screens/07-analysis-history.png)

### 8. Farm Quality Reports
Summarizes total analyses across quality tiers (`Good`, `Fair`, `Poor`), counts per banana variety, recent quality alerts, and highest-confidence classifications with CSV export.

![BananaAI Live Reports](../assets/screens/08-reports.png)

### 9. Settings, Theme & Local DPAPI Security
Lets each operator switch between Light, Dark, and System appearance, manage their AI configuration and account, and view local SQLite and Windows DPAPI credential protections.

![BananaAI Live Settings](../assets/screens/09-settings.png)

*(All screenshots are captured from the running Windows desktop application using sample data.)*

---

## Next

- [Review Desktop Architecture, Security & Buyout Package ->](desktop-architecture-and-security.md)
- [<- Back to BananaAI Overview](../README.md)
- Interested in acquiring the codebase? Open an inquiry in [GitHub Issues](https://github.com/ba1z3r-studio/BananaAI-Showcase/issues).

---

<p align="center">
  <sub>© 2026 BA1Z3R Digital Studio. All rights reserved.</sub>
</p>
