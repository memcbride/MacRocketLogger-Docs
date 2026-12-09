# Launch Locations

The **Locations** section tracks your launch fields with GPS coordinates, ground elevation, interactive Apple Maps previews, and total flight counts.

---

## Adding or Editing a Location

Click **+** (New Location) to add a launch site. You can set coordinates either visually on Apple Maps or manually.

### Option 1: Search & Pick on Apple Maps (Recommended)
Click **Search & Pick on Apple Maps…** (or tap the mini map preview when editing):
1. **Search** by park name, address, city, or launch site—select a match from the dropdown to center the map and drop the launch pin.
2. **Fine-tune the pin:** Click or tap anywhere on the map to place or move the orange launch pin to the exact pad area.
3. **Switch Map Styles:** Toggle between **Hybrid** (satellite + roads), **Standard**, and **Satellite** views.
4. **Automatic Elevation Lookup:** As soon as you place a pin, MacRocketLogger queries the **USGS 3DEP Elevation Point Query Service** (falling back automatically to **Open-Meteo DEM** for sites outside US 3DEP coverage or if USGS is unavailable) and displays ground elevation in feet above sea level.
5. Edit the **Field Name** if desired and click **Use Location**.

### Option 2: Manual GPS Coordinates & Elevation
- Type coordinates into **GPS Coordinates** using decimal degrees, with or without `N`/`S`/`E`/`W` compass suffixes or degree symbols (for example: `40.1164, -83.1490` or `40.1164N, 83.1490W`).
- Once valid coordinates are entered, click **Look Up USGS Elevation** to auto-fill elevation in feet—or type an elevation manually.

---

## Location Detail View

Selecting a location shows:
- **Field Map:** Interactive Apple Map centered on the launch site with compass, scale bar, and a **Hybrid / Standard / Satellite** switcher.
- **Field Details:** Name, copyable GPS coordinates, elevation in feet, and live **Total Flights** count.
- **Refresh USGS Elevation:** Re-query ground elevation for the saved coordinates at any time.
- **Open in Apple Maps:** Opens the launch site pin directly in Apple Maps for driving directions.
- **Flights at This Field:** Lists all launches linked to this site (newest first). Click any row to open that launch, or click **Schedule** / **Log Launch Here** to create a new launch pre-filled with this location.

---

## Deleting a Location

Deleting a location removes the saved field from your Locations list while keeping all existing launch records intact.
