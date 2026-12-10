# Launches

The **Launches** section is your active flight log and launch-day checklist runner.

---

## Browsing & Filtering Launches

- **Status Filter:** Switch between **All**, **Planned**, and **Completed** using the segmented control at the top of the list.
- **Search:** Search across rocket name, motor designation, field location, and flight notes.
- **Row Overview:** Each launch row displays the rocket name, formatted motor badge (e.g., `C6-3`, `D12-0 → C6-5`, or `3× C6-3`), status pill, date/time, location name, peak recorded altitude (when telemetry is logged), and an inline checklist progress bar (`completed/total`).
- **Context Menu (Right-Click / Long-Press):** Quickly **Edit Launch**, **Mark Completed** / **Mark as Planned**, or **Delete Launch**.

---

## Scheduling a Launch

Click **+** (New Launch) in the Launches toolbar—or click **Log Launch** / **Schedule** directly from any Rocket, Motor, or Location detail view to pre-fill that item.

### 1. Rocket & Propulsion Slots
- Select a **Rocket** from your hangar (optional; you can save a launch without assigning a rocket and link it later).
- When you pick a **MultiStage** or **Cluster** rocket, MacRocketLogger automatically creates the configured number of motor slots with helpful default labels:
  - **Single:** `Motor`
  - **MultiStage:** `Stage 1 (Booster)`, `Stage 2`, …, `Stage N (Sustainer)`
  - **Cluster:** `Motor 1`, `Motor 2`, …
- You can also click **Add Motor Slot** to add extra motors or remove extra slots with the minus (`-`) button.

### 2. Choosing Motors for Each Slot
- Pick a motor from **Motor Inventory** to auto-fill its **Motor Type** and **Delay** and link it to stock tracking, or leave it as **Custom / Unlisted** and enter Motor Type and Delay manually.
- **Low-Stock Warnings:** If the launch requires more of a linked inventory motor than you currently have in stock (for example, a 3-motor cluster when only 2 are available), an orange warning banner appears immediately in the form.

### 3. Flight Details & Notes
- Set the **Launch Date** and time.
- Pick a **Saved Location** (which automatically populates **Field Location** and updates that site's flight count) or type a custom field location name.
- Set the **Status** (**Planned** or **Completed**) and enter any pre-flight or post-flight **Flight Notes**.

### 4. Copying Checklists (Frozen Snapshots)
- Filter available templates by **Power Class** (**All**, **Low**, **Mid**, **High**) and check the templates you want for this flight (or click **Select All** / **Select Shown**).
- Selected templates are **deep-copied as frozen snapshots** onto the launch. Future edits to master templates in [Checklist Templates](checklist-templates.md) will never alter a past or scheduled launch's checklist.

---

## Working Through a Launch

Select a launch in the list to open **Launch Detail**:

### Flight Overview
- Displays the rocket name and model number, date/time, launch status badge, formatted motor summary, total combined impulse in `N·s`, field location, site elevation, and notes.
- For multi-motor launches (staged or clustered), a **Motors Loaded** card lists each stage/slot with its designation and `SU`/`RMS` badge.
- Shows an **Overall Checklist Progress** bar across all attached checklists.

### Flight Telemetry
- Below Flight Overview, the **Flight Telemetry** section displays every altimeter record logged for that flight—supporting multiple altimeters on a single launch.
- Click **Add Flight Telemetry** (or the gauge icon in the toolbar) to enter PerfectFlite FireFly display metrics, import a Jolly Logic AltimeterThree `.xlsx` report (with interactive **Swift Charts** altitude and acceleration graphs), or attach a `.png` flight profile image. See [Altimeters & Telemetry](altimeters-telemetry.md) for details.

### Phase-Grouped Checklists
- Checklists are grouped automatically in flight-phase order (from *Pre-Launch* through *Post-Launch*), with per-phase and per-checklist completion counters (`completed/total`).
- Click or tap any checklist item to check it off—completed items strike through and record an exact **`Checked at HH:MM`** timestamp.
- Need another checklist mid-prep? Click **Add Checklist** in the toolbar to clone additional templates onto the launch.
- Right-click (or long-press) a checklist card to **Remove Checklist from Launch**.

---

## Completing, Reopening & Deleting Launches

- **Mark Launch Completed:** Click the green **Mark Launch Completed** button in Flight Overview (or use the list context menu). Every linked inventory motor slot automatically deducts its quantity from **Motors Available** and increments **Motors Used**.
- **Reopen:** Click **Reopen** (or **Mark as Planned**) to switch a completed launch back to Planned. Any motor inventory deductions from that launch are automatically reversed.
- **Delete Launch:** Deleting a launch permanently removes the launch and its checklist snapshots, reverses any active motor inventory deductions, and recalculates the linked location's total flight count.
