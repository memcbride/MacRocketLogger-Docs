<p align="center">
  <img src="assets/app-icon.png" alt="MacRocketLogger App Icon" width="110" style="border-radius: 24px; box-shadow: 0 4px 16px rgba(0,0,0,0.18);">
</p>

# MacRocketLogger User Manual

Welcome to the official manual for **MacRocketLogger**—a native macOS and iOS flight-logging app for model rocketry fleets, motor inventory, launch fields, and reusable flight-phase checklists.

---

## What MacRocketLogger Tracks

| Section | Purpose | Key Capabilities |
| :--- | :--- | :--- |
| **[Launches](launches.md)** | Plan and log every flight | Multi-motor (Single, MultiStage, Cluster) slots, phase-grouped checklist snapshots, completion timestamps, automatic motor stock deduction |
| **[Rockets](rockets.md)** | Manage your rocket hangar | Kit/model numbers, build versions, status lifecycle, launch guide & recovery types, direct RockSim (`.rkt`) file launcher, flight history |
| **[Motors & ThrustCurve](motors.md)** | Track motor inventory & specs | Built-in live ThrustCurve.org search and auto-fill, separate motor type & delay fields, SU/RMS tracking, quick restock controls |
| **[Altimeters & Telemetry](altimeters-telemetry.md)** | Catalog altimeters & log flight data | Direct PerfectFlite FireFly readout entry, Jolly Logic AltimeterThree `.xlsx` report import & `.png` graph attachment, interactive Swift Charts flight profiles |
| **[Launch Locations](locations.md)** | Catalog launch fields | Interactive Apple Maps pin picker, automatic USGS 3DEP elevation lookup, Hybrid/Standard/Satellite maps, live flight counts |
| **[Checklist Templates](checklist-templates.md)** | Standardize flight safety | 7 flight phases, Low/Mid/High-Power classifications, frozen snapshot copying so old flight logs never change |
| **[JSON Import & Export](json-import-export.md)** | Backup & spreadsheet import | Full or per-section JSON export, Auto-Detect import, spreadsheet-friendly column aliases, interactive duplicate conflict resolution |

---

## Typical Launch-Day Workflow

1. **Set up your hangar once:** Add your [Rockets](rockets.md), stock your [Motors](motors.md) via ThrustCurve.org, pin your [Launch Locations](locations.md) on Apple Maps, and organize your [Checklist Templates](checklist-templates.md).
2. **Schedule a flight:** Create a new launch in [Launches](launches.md), pick your rocket (motor slots configure automatically for Single, MultiStage, or Cluster rockets), choose motors and field location, and copy the checklist templates you want for that flight.
3. **Work through checklists at the field:** Check off steps across all 7 flight phases—each checked step records its exact timestamp.
4. **Mark Launch Completed:** Tap **Mark Launch Completed** when the flight is finished. Linked motor inventory deducts automatically (and reverses cleanly if you reopen or delete the launch).

---

## Quick Links

- New to the app? Start with **[Getting Started](getting-started.md)**.
- Migrating from a spreadsheet? See **[JSON Import & Export](json-import-export.md)**.
- Looking for recent updates? Check the **[Changelog](changelog.md)**.
