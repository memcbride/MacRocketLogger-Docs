# JSON Import & Export

MacRocketLogger includes full JSON export and flexible JSON import—supporting both complete app backups and spreadsheet-converted JSON files.

---

## Exporting Data

Open **File → Export JSON** in the macOS menu bar, or open the sidebar **Tools (`•••`) → Export JSON** menu:

| Export Option | Default Filename | Contents |
| :--- | :--- | :--- |
| **Export All Data…** | `MacRocketLogger-Backup.json` | Rockets, Motors, Altimeters, Locations, Checklist Templates, and Launches (including launch telemetry summaries) |
| **Export Rockets…** | `MacRocketLogger-Rockets.json` | Rockets only |
| **Export Motors…** | `MacRocketLogger-Motors.json` | Motors only |
| **Export Altimeters…** | `MacRocketLogger-Altimeters.json` | Altimeters / telemetry devices only |
| **Export Locations…** | `MacRocketLogger-Locations.json` | Locations only |
| **Export Checklist Templates…** | `MacRocketLogger-ChecklistTemplates.json` | Checklist Templates & steps |
| **Export Launches…** | `MacRocketLogger-Launches.json` | Launches, motor slots, and checklist snapshots |

Exports are pretty-printed, key-sorted, ISO-8601-dated JSON bundles (`schemaVersion: 1`).

---

## Importing Data

Open **File → Import JSON** or **Tools (`•••`) → Import JSON**:
- **Import JSON (Auto-Detect)…** automatically detects both full/partial bundle objects (`{ "rockets": [...], "motors": [...] }`) and bare JSON arrays (`[ { ... }, ... ]`) exported from spreadsheets.
- Or choose a targeted option (**Import Rockets…**, **Import Motors…**, **Import Altimeters…**, **Import Locations…**, **Import Checklist Templates…**, or **Import Launches…**) if you want to import only one section.

Records are always imported in dependency order (**Rockets → Locations → Motors → Altimeters → Checklist Templates → Launches**) so launches automatically link to matching rockets, locations, motors, and altimeters.

### Spreadsheet-Friendly Column Names
MacRocketLogger normalizes keys case-insensitively (ignoring spaces, underscores, and hyphens) and recognizes common aliases:
- **Rockets:** `name` / `rocketName`, `manufacturer` / `mfg`, `modelNumber` / `kitNumber`, `weightGrams` / `weight`, `built`, `version`, `status`, `type` (`Single`, `MultiStage`, `Cluster`), `numberOfMotors`, `launchType`, `recovery`, `rocksimLink`, `notes`
- **Motors:** `mfg` / `manufacturer`, `motorType` / `motor` (combined values like `"C6-3"` split automatically into type + delay if `delay` is omitted), `delay`, `nSec` / `totalImpulse`, `usage` (`SU` / `RMS`), `motorsAvailable` / `stock`, `motorsUsed`
- **Altimeters:** `name` / `deviceName`, `deviceType` / `type`, `manufacturer` / `mfg`, `modelNumber` / `model`, `serialNumber` / `serial`, `firmwareVersion` / `firmware`, `notes`
- **Locations:** `name` / `location` / `fieldName`, `gpsCoordinates` / `gps`, `latitude` / `lat`, `longitude` / `lon`, `elevationFeet` / `elevation`, `flights`
- **Checklist Templates:** `title` / `name`, `phase` / `flightPhase`, `powerClasses` / `powerClass` (array or comma-separated string, e.g. `"Low-Power, Mid-Power"` or `"All"`), `items` / `steps`
- **Launches:** `date` / `launchDate`, `rocketName` / `rocket`, `rocketVersion`, `fieldLocation` / `location`, `motor`, `motorDelay`, `motorMfg`, `motors` (array of multi-motor slots), `status`, `notes`, `activeChecklists`, `telemetry` (array of flight telemetry summaries)

> **Tip for Motor Stock Updates:** If you import a motor JSON file that omits `nSec` or `motorsUsed` and choose **Overwrite**, MacRocketLogger updates `motorsAvailable` while preserving your existing `nSec` and `motorsUsed` values.

### Example Bare Array (Rockets)

```json
[
  {
    "name": "Big Bertha",
    "manufacturer": "Estes",
    "modelNumber": "EST-1948",
    "weightGrams": 62.4,
    "built": true,
    "version": 1,
    "status": "Available",
    "type": "Single",
    "numberOfMotors": 1,
    "launchType": "Launch Lug",
    "recovery": "Parachute",
    "notes": "Classic 18mm sport flyer."
  }
]
```

---

## Duplicate Conflict Resolution

Before writing imported data, MacRocketLogger checks every incoming record against your existing database:
- **Rockets** match by `name` + `version`
- **Motors** match by `mfg` + `motorType` + `delay` + `usage`
- **Altimeters** match by `name`
- **Locations** match by `name`
- **Checklist Templates** match by `title` + `phase`
- **Launches** match by timestamp (within 60 seconds) + rocket name + motor designation

If any duplicates are found, the **Resolve Import Duplicates** sheet appears:
- Compare **Existing** vs. **Incoming** summaries side by side for each duplicate.
- Choose **Skip** or **Overwrite** per record, or use **Skip All Duplicates** / **Overwrite All Duplicates** at the top.
- Click **Import** to apply your choices and see a summary of added, overwritten, and skipped records.

---

## Bundled `ImportData` Reset & Load

Selecting **Load Import Data** (from Quick Start, the Tools menu, or macOS Settings):
1. Prompts for confirmation and lists the `.json` files found in the bundled `ImportData` folder.
2. Permanently clears all existing records.
3. Merges and imports every bundled `.json` file in dependency order, overwriting duplicates within the bundle cleanly.
