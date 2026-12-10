# Altimeters & Telemetry

The **Altimeters** section catalogs your flight computers and altimeters—and lets you record both direct-entry display readouts and imported telemetry reports with interactive flight charts on every launch.

---

## Supported Devices (Stage 1)

| Device | Data Input Method | Key Capabilities |
| :--- | :--- | :--- |
| **PerfectFlite FireFly** | Direct display entry | Peak Altitude (`ft`), Maximum Speed (`ft/s`), Time to Apogee (`s`), Total Flight Time (`s`), and Descent Rate (`ft/s`) |
| **Jolly Logic AltimeterThree** | `.xlsx` report import + `.png` graph attachment | Automatic import of Info summary metrics & full time-series data for interactive **Swift Charts** (Altitude & Total Acceleration), plus attachable `.png` flight profile image with full-size viewer |
| **Blue Raven**, **Eggtimer**, **Other** | Direct summary entry & optional graph attachment | Catalog your units and log summary metrics today; dedicated Blue Raven and Eggtimer CSV auto-importers are planned for Stage 2 |

---

## Managing Your Altimeters

Open **Altimeters** in the sidebar to maintain an inventory of your physical units:
- Click **+** (New Altimeter) to add a unit with its **Device Type**, **Unit Name** (e.g., *FireFly #1*, *AltimeterThree*), **Manufacturer**, **Model**, optional **Serial Number**, **Firmware Version**, and **Notes**.
- Use the toolbar **Filter** menu to filter by device type, or search by name, brand, serial number, or firmware.
- Select any unit to view its **Performance Summary** (**Flights Logged**, **Highest Recorded Altitude**, **Fastest Recorded Speed**) and clickable **Flight Telemetry History**.
- Deleting an altimeter removes it from your Altimeters list while preserving all existing flight telemetry records on your launches.

---

## Logging Telemetry on a Launch

Open any flight in **[Launches](launches.md)** and click **Add Flight Telemetry** (or the gauge button in the toolbar). You can attach **multiple altimeters to the same launch**—ideal for dual-altimeter or redundant flights.

### PerfectFlite FireFly (Direct Entry)
1. Pick your **PerfectFlite FireFly** unit (or choose *PerfectFlite FireFly* under Device Type).
2. Enter the five values read from the FireFly display:
   - **Peak Altitude** (`ft`)
   - **Maximum Speed** (`ft/s`)
   - **Time to Apogee** (`s`)
   - **Total Flight Time** (`s`)
   - **Descent Rate** (`ft/s`)
3. Add optional notes or a chart image and click **Save**.

### Jolly Logic AltimeterThree (`.xlsx` Import + `.png` Chart)
1. Pick your **AltimeterThree** unit (or choose *AltimeterThree* under Device Type).
2. Click **Import AltimeterThree Report (.xlsx)…** and select the `.xlsx` workbook exported from the Jolly Logic app.
   - MacRocketLogger parses both the **Info** and **Data** worksheets directly—automatically filling Peak Altitude, Max Speed, Time to Apogee, Total Flight Time, Descent Rate, Burn/Thrust Time, Peak & Average Acceleration (`G`), Ejection Altitude & Delay, Landing Speed, Ground Pressure, firmware version, and the full time-series data.
   - Metric exports (`meters`, `kph`, `m/s`) are converted automatically to standard display units (`ft`, `mph`, `ft/s`).
3. *(Optional)* Click **Attach Flight Graph (.png)…** to attach the exported `.png` graph image alongside the interactive Swift Charts plot.
4. Review or edit any field and click **Save**.

---

## Interactive Flight Profiles & Graphs

Inside **Launch Detail → Flight Telemetry**, each attached altimeter card displays:
- A structured **metric grid** of all recorded flight statistics.
- An **Interactive Flight Profile** chart powered by **Swift Charts** (whenever time-series data is imported), with an **Altitude (ft)** view marking apogee and an **Acceleration (G)** view.
- Any attached **`.png` flight graph** with one-click full-size expansion.
- **Additional Telemetry Details** for device-specific metadata (such as Coast to Apogee, Apogee to Eject, GPS coordinates, and firmware/app versions).
