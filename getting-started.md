# Getting Started

MacRocketLogger uses a three-column **Navigation Split View** designed for fast field use on macOS and iOS:

1. **Sidebar (Left):** Switch between the six core sections (**Launches**, **Rockets**, **Motors**, **Altimeters**, **Locations**, and **Checklist Templates**) with live record count badges, plus **Quick Start** data tools.
2. **Content List (Middle):** Search, filter, add, edit, or right-click/swipe to manage records in the active section.
3. **Detail Pane (Right):** Inspect full specifications, interactive maps, live motor inventory controls, and flight checklists.

---

## Quick Start Tools

You can access data setup and reset tools from three places:
- The **Quick Start** section at the bottom of the sidebar
- The **Tools** (`•••`) menu in the sidebar toolbar
- **MacRocketLogger → Settings…** (`⌘,`) on macOS

### Populate Sample Data
Adds a complete starter set so you can explore the full launch workflow right away:
- **1 Rocket:** Estes *Big Bertha* (`EST-1948`, 62.4 g, Single motor, Launch Lug, Parachute)
- **1 Motor:** Estes `C6-3` (8.82 N·s, SU, 3 available)
- **2 Altimeters:** *PerfectFlite FireFly* and *AltimeterThree*
- **1 Launch Location:** *Sod Farm Launch Site* (`40.1164, -83.1490`, 925 ft)
- **2 Checklist Templates:** *Motor & Recovery Prep* (*At Field Prep*) and *Pad Setup & Final Check* (*At Rocket Pad*)
- **1 Planned Launch:** Links the sample rocket, motor, location, and frozen snapshots of both checklists.

### Load Import Data
Deletes all existing records and imports every `.json` file bundled inside the app's `ImportData` folder in dependency order (Rockets → Locations → Motors → Checklist Templates → Launches). See [JSON Import & Export](json-import-export.md#bundled-importdata-reset--load) for details.

### Delete All Data
Permanently deletes all rockets, motors, locations, checklist templates, and launches in child-to-parent order so iCloud/CloudKit deletions sync cleanly without leaving orphaned records.

> **Warning:** **Delete All Data** and **Load Import Data** cannot be undone. Export a JSON backup first via **File → Export JSON → Export All Data…** (or the sidebar **Tools** menu).

---

## iCloud Sync

MacRocketLogger stores all records using **SwiftData** configured with **CloudKit (`.automatic`)** and registers for silent push notifications so changes sync live across your macOS and iOS devices signed into the same Apple Account. You can check the live iCloud sync status in **Settings… (`⌘,`)** on macOS or **About** on iOS/iPadOS.

---

## macOS Menu Bar & App Version

- **macOS:** Use **File → Import JSON**, **File → Export JSON**, or **MacRocketLogger → Settings… (`⌘,`)** to view the app version/build, iCloud sync info, and Sample Data / Reset tools.
- **iOS / iPadOS:** Tap **About** at the bottom of the sidebar (or in the **Tools (`•••`)** menu) to view the current version & build number and copy it for feedback or bug reports.
