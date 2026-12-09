# Rockets

The **Rockets** section catalogs every rocket in your fleet—from unbuilt kits and design concepts to flight-ready rockets and retired airframes.

---

## Browsing & Filtering Rockets

- **Status Filter:** Click the **Filter** button in the toolbar to show **All Statuses** or filter by a specific build/fleet status.
- **Search:** Search by rocket name, kit/model number, manufacturer, status, propulsion type, launch guide type, or recovery method.
- **Row Overview:** Shows rocket name, build version (`v1`, `v2`, …), kit/model number badge, status pill, manufacturer, dry weight, Built/Unbuilt indicator, multi-motor badge (for MultiStage/Cluster rockets), and total flight count.

---

## Rocket Fields & Options

Click **+** (New Rocket) or edit an existing rocket to configure:

### Rocket Identity
- **Rocket Name** *(required)*
- **Manufacturer** (e.g., *Estes*, *LOC Precision*, *Apogee*)
- **Model / Kit Number** (alphanumeric, e.g., `EST-1948`)

### Build & Status
- **Built:** Toggle whether the airframe is built.
- **Version:** Version counter (`v1`–`v999`), useful when you rebuild or own multiple revisions of the same kit.
- **Status:**
  - **Designing**
  - **To Be Built**
  - **Building**
  - **Available**
  - **Needs Repair**
  - **Retired**

### Propulsion Configuration
- **Type:**
  - **Single** (locked to 1 motor)
  - **MultiStage** (2–12 motor slots, labeled *Stage 1 (Booster)* through *Stage N (Sustainer)*)
  - **Cluster** (2–12 motor slots, labeled *Motor 1*, *Motor 2*, …)
- **Number of Motors:** Automatically determines how many motor slots appear when scheduling a launch for this rocket.

### Launch & Recovery
- **Launch Type:** `Launch Lug`, `Rail`, `Tower`, or `Tube`
- **Recovery:** `Parachute`, `Streamer`, `Tumble`, or `Glide`
- **Dry Weight (grams):** Stored in grams (formatted cleanly as `g`).

### RockSim File Link
- Store a local file path (`file:///...` or `/path/to/rocket.rkt`), cloud URL (`https://...`), or custom app callback URL to your RockSim (`.rkt`) simulation file.
- On macOS, click **Choose Local .rkt File…** right in the form to pick a file via Finder.
- From **Rocket Detail**, click **Open RockSim File** to launch the linked file or URL directly. *(Local `file://` links open on macOS where the file exists; on iOS, use a cloud URL or open local files on your Mac.)*

### Notes
- Free-form notes for build logs, CG/CP measurements, finish details, or recommended motors.

---

## Flight History & Deletion

- **Launch History:** Rocket Detail lists every flight logged with that rocket (newest first). Click any row to jump directly to that launch, or click **Schedule** / **Log Launch** to create a new flight pre-filled with this rocket.
- **Deleting a Rocket:** Deleting a rocket cascades to its associated launch records (reversing any motor inventory deductions and updating location flight counts). A confirmation alert tells you how many launches will be removed before deleting.
