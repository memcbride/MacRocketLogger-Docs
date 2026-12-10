# Changelog

Notable user-facing updates to **MacRocketLogger** are tracked here as features are added or changed.

---

## 2026-12-09 (v0.9.0)
- **Live iCloud Sync & Status:**
  - Enabled CloudKit push sync across macOS and iOS with silent APNs registration and live sync status display in macOS Settings (`⌘,`) and iOS About.
- **Versioning & iOS About Screen:**
  - Established semantic beta versioning starting at **`0.9.0 (1)`** across macOS and iOS.
  - Added an **About** screen on iOS/iPadOS (in the sidebar footer and Tools menu) displaying the app version, build number, Beta badge, and one-tap **Copy Version Info**.
- **Altimeters & Telemetry (Stage 1):**
  - Added a new **Altimeters** section in the sidebar to catalog your telemetry units (*PerfectFlite FireFly*, *Jolly Logic AltimeterThree*, *Blue Raven*, *Eggtimer*, or custom), view peak altitude/speed records, and browse flight history per device.
  - Added **Flight Telemetry** logging inside Launch Detail supporting one or multiple altimeters per launch.
  - Added tailored direct display entry for **PerfectFlite FireFly** (`Peak Altitude (ft)`, `Maximum Speed (ft/s)`, `Time to Apogee (s)`, `Total Flight Time (s)`, `Descent Rate (ft/s)`).
  - Added native **Jolly Logic AltimeterThree `.xlsx` report import** (parsing both Info summary metrics and Data time-series) with interactive **Swift Charts** altitude and acceleration plots, plus **`.png` flight graph image attachment** with full-size viewer.
  - Extended JSON Import/Export and Sample Data to include Altimeters and launch telemetry summaries.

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
