# Bridge LTPBR Treatment Review

Leaflet web map of the 2026 as-built low-tech process-based restoration (LTPBR) structures on Bridge Creek, John Day Basin, Oregon, for end-of-season review by BLM and Trout Unlimited.

**For end-of-season review by BLM and Trout Unlimited only.** Field-recorded data; preliminary and subject to QA/QC.

## How it works
The page reads live from two public, query-only ArcGIS Online view layers every time it loads, so edits in AGOL show up on the next refresh. Nothing needs rebuilding.

| Layer | AGOL item | REST endpoint |
|---|---|---|
| As-built structures (with photo attachments) | `31278a129a8f4a3fa278629d075f0842` | `Bridge_Creek_As-Built_Structures_View/FeatureServer/0` |
| Design reach polygons | `e899cd8fa6f84dc6aff6581f6a168b58` | `Bridge_Design_Reach_Polygons_View/FeatureServer/0` |

Keep the site pointed at the **view** layers, never the editable parent layers. Both views must stay shared publicly for the map to load.

The Crosswhite Fire perimeter is a static file (`data/crosswhite_fire_perimeter.js`), converted from `Crosswhite_Fire_Per.geojson` in the As Built Report GIS data (reprojected to WGS84 and simplified to about 13 m).

The zones of influence are also static (`data/bridge_zoi_2026.js`), exported from `Bridge_AsBuilt_ZOI_2026_20261231.gpkg` in the As Built Report GIS data. They are hypothesized, not measured. Edits to the GeoPackage show up only after the file is exported again. Colors, labels and units are in `CFG.zoi`. `len_m` is meters of mapped channel (including side channels) inside each zone.

The zones of influence are also static (`data/bridge_zoi_2026.js`), exported from `Bridge_AsBuilt_ZOI_2026_20261231.gpkg` in the As Built Report GIS data. They are hypothesized, not measured. Edits to the GeoPackage show up only after the file is exported again. Colors, labels and units are in `CFG.zoi`. `len_m` is meters of mapped channel (including side channels) inside each zone.

The zones of influence are also static (`data/bridge_zoi_2026.js`), exported from `Bridge_AsBuilt_ZOI_2026_20261231.gpkg` in the As Built Report GIS data. They are hypothesized, not measured. Edits to the GeoPackage show up only after the file is exported again. Colors, labels and units are in `CFG.zoi`. `len_m` is meters of mapped channel (including side channels) inside each zone.

The zones of influence are also static (`data/bridge_zoi_2026.js`), exported from `Bridge_AsBuilt_ZOI_2026_20261231.gpkg` in the As Built Report GIS data. They are hypothesized, not measured. Edits to the GeoPackage show up only after the file is exported again. Colors, labels and units are in `CFG.zoi`. `len_m` is meters of mapped channel (including side channels) inside each zone.

## Files
- `index.html`: the whole app (map, photos, build stats). Settings are in the `CFG` block at the top of the script: service URLs, season dates and field days, structure and treatment colors, and reach status overrides (Meyers Canyon is shown as deferred).
- `data/crosswhite_fire_perimeter.js`: fire perimeter.
- `data/bridge_zoi_2026.js`: hypothesized zones of influence (static).
- `data/bridge_zoi_2026.js`: hypothesized zones of influence (static).
- `data/bridge_zoi_2026.js`: hypothesized zones of influence (static).
- `data/bridge_zoi_2026.js`: hypothesized zones of influence (static).

`data/bridge_asbuilt_2026.js` and `scripts/prep_data.py` belong to the first version, which used a static data snapshot. The new page doesn't use them.

## Fields used
Structures: `struct_id`, `reach`, `reach_src`, `struct_cls` (sets the color), `struct_typ`, `posts`, `reinforced`, `build_date`, `notes`, plus image attachments.
Reaches: `Reach_Name`, `Treatment_Type`, `Channel_Length`, `Valley_Length`, `Channel_Gradient`, `Confinement`, `Estimated_BDA`, `Estimated_PALS`, `Design_Narrative`, `Risk_Description`, `Reach_Description`.

A reach named on structure records but missing from the reach polygons (for example, Brummels Run 01) is listed as a field-added reach.

## Host on GitHub Pages
Push this folder to the repo. In Settings → Pages, deploy from the `main` branch, root folder.
