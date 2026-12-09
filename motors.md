# Motors & ThrustCurve

The **Motors** section manages your rocket motor inventory, impulse specifications, and stock counts—with live **ThrustCurve.org API v1** search and auto-fill built directly into the app.

---

## Inventory Summary & Filtering

At the top of the Motors list, a summary banner tracks your total **In Stock** and **Total Used** motors across your entire inventory.

Use the toolbar **Filter** menu to narrow the list by:
- **Manufacturer:** `Estes`, `AeroTech`, `Quest`, or `CTI` (Cesaroni)
- **Usage:** `SU (Single Use)` or `RMS (Reloadable)`
- **Inventory:** `All Stock`, `Available (> 0)`, or `Low / Out of Stock`

Stock level badges color-code each motor automatically:
- **In Stock** *(green)*: 3 or more available
- **Low Stock** *(orange)*: 1–2 available
- **Out of Stock** *(red)*: 0 available

---

## Adding a Motor with ThrustCurve.org Search

Click **+** (New Motor) to open the motor editor. MacRocketLogger stores **Motor Type** (e.g., `C6`, `D12`, `F42T`) and **Delay** (e.g., `3`, `5`, `0`, `P`) separately and displays their combined **Designation Preview** (e.g., `C6-3`).

### Option 1: Search & Pick on ThrustCurve.org (Recommended)
Click **Search & Pick on ThrustCurve.org…** (or click the **Motor** box) to open the interactive ThrustCurve browser:
- **Search Box:** Type a designation, common name, or propellant (e.g., `C6`, `F42T`, `White Lightning`).
- **Filter Pills:** Filter live results by **Manufacturer**, **Motor Class** (`1/8A` through `O`), **Type** (`SU` / `RMS`), **Diameter** (`13 mm` to `98 mm`), and **Regular Only** vs. **OOP: Included** (out-of-production motors).
- **Inspect & Pick:** Each result shows designation, manufacturer, `SU`/`RMS`, total impulse (`N·s`), diameter, burn time, propellant, case info, and available delays.
- Select a motor, choose its **Delay** in the footer picker (with `0 (Booster)` and `P (Plugged)` labels), and click **Use Motor** (or double-click a row). Manufacturer, Motor Type, Delay, Total Impulse (`N·s`), and `SU`/`RMS` usage auto-fill immediately.

### Option 2: Manual Entry with Live Auto-Lookup
Click **Manual** next to the Motor box to type a motor type directly:
- As you type (or press Return), MacRocketLogger automatically queries ThrustCurve.org in the background for the selected manufacturer and loads matching variants, available delays dropdown (plus **Custom…** if needed), and total impulse (`N·s`).
- If you are offline or entering an unlisted motor, you can enter **Delay**, **Total Impulse (N·s)**, and **Usage** manually at any time.

---

## Managing Stock & Consumption

From **Motor Detail** (or via right-click/long-press on any motor row):
- **Quick Restock:** Add stock with one click using **`+1`**, **`+3 Pack`**, **`+6 Pack`**, or **`Custom…`**.
- **Adjust -1:** Decrements **Motors Available** by 1 *without* incrementing **Motors Used** (useful for physical inventory corrections).
- **Use 1 Motor:** Decrements **Motors Available** by 1 and increments **Motors Used** by 1 (useful for ground tests or unlogged flights).
- **Look Up on ThrustCurve.org:** Opens the motor's search page directly on ThrustCurve.org in your web browser.

### Automatic Launch Deduction
When a launch with linked inventory motor slot(s) is marked **Completed**, MacRocketLogger automatically deducts the slot quantity from **Motors Available** (clamped at 0) and increments **Motors Used**. Reopening a launch back to **Planned** or deleting the launch automatically reverses those deductions.

---

## Flight History & Deletion

- **Launches Using This Motor:** Motor Detail shows every flight that used this motor (whether single-motor, staged, or clustered). Click any launch to inspect it, or click **Log Launch** / **Schedule** to create a flight pre-filled with this motor.
- **Deleting a Motor:** Removes the motor from inventory while keeping existing launch records intact.
