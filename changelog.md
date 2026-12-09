# Changelog

Notable user-facing updates to **MacRocketLogger** are tracked here as features are added or changed.

---

## 2026-12-08
- **Interactive ThrustCurve.org Motor Search Picker:** Added a full-screen searchable ThrustCurve.org motor browser inside the Motor form with live filtering by manufacturer (`Estes`, `AeroTech`, `Quest`, `CTI`), impulse class (`1/8A`–`O`), usage (`SU`/`RMS`), diameter (`13 mm`–`98 mm`), and out-of-production (`OOP`) availability, plus one-click delay selection and auto-fill of `N·s` impulse.
- **User Manual Wiki:** Created the searchable MacRocketLogger wiki manual covering Launches, Rockets, Motors, Locations, Checklist Templates, and JSON Import/Export.

## 2026-12-07
- **Initial Release of MacRocketLogger:**
  - Three-column macOS & iOS SwiftUI + SwiftData interface with CloudKit (`.automatic`) sync.
  - Rocket hangar with status lifecycle, Single/MultiStage/Cluster motor counts, launch guide & recovery types, and RockSim (`.rkt`) link opener.
  - Motor inventory with separate type/delay, `SU`/`RMS` tracking, stock level badges, quick restock buttons, and automatic launch completion deduction/reversal.
  - Launch Locations with interactive Apple Maps pin picker, Hybrid/Standard/Satellite maps, and automatic USGS 3DEP (+ Open-Meteo DEM fallback) elevation lookup.
  - Reusable Checklist Templates across 7 flight phases and Low/Mid/High-Power classifications with frozen snapshot copying onto launches.
  - Full and per-section JSON Import/Export with Auto-Detect, spreadsheet column aliases, interactive duplicate resolution, and bundled `ImportData` reset/load.
