# Navigating the Metapolis map

This guide covers the Metapolis map view: how to open it, how to move around, how to read, select and filter the buildings it shows, and how to change what it displays.

The map is built from two ResearchSpace components:

- **`semantic-map-advanced`**: the map itself (OpenLayers), which draws the PostGIS building footprints over a basemap. It also holds the on-map buttons: basemap switcher, compass and measuring tool.
- **`semantic-map-controls`**: the toolbar on the left of the map, with the **Details**, **Layers** and **Style** panels, the visualization modes and the timeline.

For every attribute of both components, see the component's `USER_README.md` in ResearchSpace (`src/main/web/components/semantic/map-advanced/`).

---

## Contents

- [Open the map](#open-the-map)
- [Screen layout](#screen-layout)
- [Move around the map](#move-around-the-map)
- [Switch the basemap](#switch-the-basemap)
- [Select a building](#select-a-building)
- [Colour, label and filter buildings by function](#colour-label-and-filter-buildings-by-function)
- [Show, hide and fade the buildings layer](#show-hide-and-fade-the-buildings-layer)
- [Filter by year with the timeline](#filter-by-year-with-the-timeline)
- [Tools: measure, spyglass, swipe and 3D](#tools-measure-spyglass-swipe-and-3d)
- [The simple map page](#the-simple-map-page)
- [Customize the map](#customize-the-map)
- [Troubleshooting](#troubleshooting)

---

## Open the map

The map is a ResearchSpace template page with the IRI `https://metapolis.com/resource/map`. Open it at:

```
http://<your-researchspace-host>/resource/?uri=https%3A%2F%2Fmetapolis.com%2Fresource%2Fmap
```

The page source is `data/templates/https%3A%2F%2Fmetapolis.com%2Fresource%2Fmap.html`.

A loading overlay is shown while the query runs. Then the map **zooms to fit every building** returned by the `all_buildings` query (with the sample data, the historic centre of Florence). If the map stays empty, see [Troubleshooting](#troubleshooting).

## Screen layout

| Where | What |
|---|---|
| Left toolbar, top | **Details** (house icon), **Layers** (layers icon), **Style** (paint brush icon). Each opens a panel; click the icon again or the **✕** to close it |
| Left toolbar, below the divider | **Spyglass Mode**, **Swipe Mode**, **Toggle 3D View** |
| Bottom of the map | The **timeline** |
| Bottom-right corner | **Basemap switcher** |
| Top-right corner | **Compass** |
| Top-left, above the zoom buttons | **Measure distance** (ruler icon) |
| Top-left | **+** / **−** zoom buttons |

Hover a toolbar button to see its name.

## Move around the map

| Action | Mouse / trackpad | Keyboard / touch |
|---|---|---|
| Pan | Click and drag | Arrow keys (when the map has focus), or drag with one finger |
| Zoom in / out | Scroll wheel, or the **+** / **−** buttons | `+` / `-` keys, or pinch |
| Zoom in on a point | Double-click | Double-tap |
| Zoom to an area | `Shift` + drag a box | — |
| Rotate | Press and drag the **compass**, or `Alt` + `Shift` + drag | Two-finger twist |
| Reset to north | Click the **compass** | — |

The pointer turns into a hand when it is over a building.

## Switch the basemap

The basemap switcher in the bottom-right corner shows the current basemap. Hover it (or click it) to open the list, then click a basemap. The selected one has a check mark. The list closes when the pointer leaves it.

Three basemaps are configured as `<tiles-layer level="basemap">` elements in the template:

| Name | Identifier | Source |
|---|---|---|
| Google Roadmap | `GRoadmap` | Google |
| Light | `CartoLight` | Carto |
| OpenStreetMap | `OpenStreetMap` | OpenStreetMap |

Only one basemap is shown at a time. The building footprints are always drawn on top of it.

## Select a building

Click a footprint to select it. The map then:

1. zooms to the building, with a short flash,
2. highlights it in bright blue with a black, 2 px outline (`selected-feature-style`), and dims every other building,
3. opens the **Details** panel with:
   - **Name** and **Category** (the function)
   - **Building ID**: the `id` of the row in `metapolis.buildings`
   - **Time Period**: begin – end year, when available
   - **Subject URI**: the IRI of the feature in the SQL repository

Click an empty part of the map to clear the selection.

The Building ID is what connects the footprint to a Metapolis Building entity: the linked feature is stored as `http://metapolis.com/resource/feature/<building_id>` (see [Create a Building and link it to a PostGIS feature](README.md#create-a-building-and-link-it-to-a-postgis-feature)).

Clicks do not select buildings while the measuring tool, spyglass or swipe mode is on.

## Colour, label and filter buildings by function

When the page opens, every building is drawn in the same colour. Colouring by function is off by default. To turn it on:

1. Click **Style** (paint brush) in the left toolbar.
2. Switch on **Enable Feature Styling**.
3. Under **Color by**, choose **function**.

Buildings are then coloured with the template's palette:

| Function | Colour |
|---|---|
| Religious | green `rgba(46,125,50,0.9)` |
| Government | blue `rgba(21,101,192,0.9)` |
| Cultural | pink `rgba(194,24,91,0.9)` |
| Commercial | orange `rgba(239,108,0,0.9)` |

In the same panel:

- **Label by** writes a property (here **function**) on each building. **Show label background** adds a box behind the labels.
- The palette buttons generate a random palette, or reset every group to a single colour.

When a **Color by** option is selected, a **legend** appears on the map:

- Click a function's **name** to hide or show those buildings.
- Click a function's **colour dot** to pick another colour.
- **See all** / **Hide all** show or hide every group.
- The legend only lists the functions visible in the current view. Hover it to see all of them.

Switching **Enable Feature Styling** off resets **Label by** and **Color by**.

## Show, hide and fade the buildings layer

Click **Layers** in the left toolbar. The **Geometries** section lists the buildings layer, with:

- an **eye** icon to hide or show it,
- an **opacity** slider to fade it over the basemap.

## Filter by year with the timeline

The timeline at the bottom of the map hides the buildings that did not exist in the selected year (`year-filtering="true"` on the map). It is configured as:

| Setting | Value |
|---|---|
| Range | 1300 – 2025 |
| Default year | 1700 |
| Mode | `normal` (continuous slider) |
| Locked | no |

Drag the slider to change the year. A building is shown when `?bob` ≤ year ≤ `?eoe`:

- `?bob` (begin of begin) is the first year it existed. A building **without** `?bob` is never filtered.
- `?eoe` (end of end) is the last year. A building without `?eoe` is treated as still existing.
- Only the part before the first `-` is read, so `1450-03-01` counts as 1450. A value that cannot be read hides the building while the filter is on.

> **Note:** the current query does not read real dates yet. It binds `?bob` = 1300 and `?eoe` = 2025 to every building, so all buildings stay visible across the whole timeline. To filter by real dates, replace the `BIND` lines with values taken from PostGIS (for example the optional `start_year` / `end_year` columns) or from the Building's physical phase. Only columns mapped in `config/services/metapolis-ephedra.ttl` can be read from SPARQL.

Add `"tour": true` to the `timeline` setting to show a **play** button, which moves the year forward by 10 years at a time and loops back to the start.

## Tools: measure, spyglass, swipe and 3D

While a tool is on, a banner at the top of the map names it. Press `Esc` or click **✕** in the banner to leave it.

| Tool | How to use it |
|---|---|
| **Measure distance** (ruler, top-left) | Click on the map to add points along a line. The distance is shown on the map |
| **Spyglass Mode** (toolbar) | Shows the chosen layer (by default the buildings) only inside a circle that follows the pointer. Change the radius with the slider in the banner, or with right-click / `Ctrl` + click |
| **Swipe Mode** (toolbar) | Drag the vertical line to show the chosen layer on one side only |
| **Toggle 3D View** (toolbar) | Shows the map on a 3D globe. Metapolis has no 3D models yet, so this only tilts the 2D layers. In 3D, a sun panel on the right sets the light direction |

Spyglass and swipe are most useful with historical maps: add them as `<tiles-layer level="overlay">` and choose them in the banner's layer list.

## The simple map page

`https://metapolis.com/resource/map_base` is a lighter alternative that uses the basic `semantic-map` component, without a toolbar, styling or timeline:

```
http://<your-researchspace-host>/resource/?uri=https%3A%2F%2Fmetapolis.com%2Fresource%2Fmap_base
```

It queries through the `ephedra` federation and only shows features that are **linked to a Metapolis Building** (`metapolis_ontology:related_feature`). Use it to check which footprints have already been described in Metapolis. You can pan and zoom it the same way.

## Customize the map

All settings live in the template. Edit it in ResearchSpace (**Edit page**) or in `data/templates/` and reload.

| To change | Edit |
|---|---|
| Which buildings are shown | The SPARQL `query` on `semantic-map-advanced`. Swap `"all_buildings"` for another query ID from the [predefined SQL queries](README.md#reference-predefined-sql-queries). The map needs at least `?subject` and `?wkt` |
| Colours | `features-colors-palette` on `semantic-map-controls`. Keys must match `function` values exactly |
| Colour by function on load | Add `styling-enabled="true"` to `semantic-map-controls` |
| Selection highlight | `selected-feature-style` on `semantic-map-advanced` |
| Timeline range, start year, play button | `timeline` on `semantic-map-controls` (`min`, `max`, `default`, `tour`) |
| Details panel | The `<template id="feature-details">` block. Read a property with `{{selectedFeature.values_.<variable>.value}}`, where `<variable>` is a variable selected in the query |
| Basemaps | Add, remove or reorder `<tiles-layer level="basemap">` elements. `url` takes an XYZ tile template with `{x}`, `{y}`, `{z}`. `thumbnail` is the image shown in the basemap switcher |
| Historical maps | Add `<tiles-layer level="overlay">` elements with a `year`. They appear in the **Layers** panel, with filters to sync them with the timeline |
| Initial view | Use `fix-center` (`[lng, lat]`) and `fix-zoom-level`. See the note below |

> **Note:** `map-options` sets `"extent": [11.248, 43.764, 11.264, 43.775]`, but the current version of `semantic-map-advanced` ignores it (`getInputExtent()` never returns the value). The initial view always fits the loaded buildings. Only `crs` from `map-options` is used.

> Check the terms of use of each tile provider before publishing a public instance. The Google tile URL in the template is not an official API endpoint.

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| The map loads but shows no buildings | The `metapolis` repository cannot reach PostGIS. Run the test query in [Step 6 of the README](README.md#step-6-check-that-everything-works) |
| No buildings on `map_base` only | No Building has a linked feature yet, or the Ephedra federation is not configured ([Step 4](README.md#step-4-add-metapolis-to-the-ephedra-federation)) |
| Buildings appear in the wrong place, or not at all after an import | The geometry is not in EPSG:4326, or is invalid |
| All buildings have the same colour | Feature styling is off by default. Open **Style**, enable it and choose **Color by: function** |
| A building has an unexpected colour | Its `function` value is not a key of `features-colors-palette` (check spelling and case) |
| Clicking a building does nothing | A tool is on (measure, spyglass or swipe). Press `Esc` |
| The basemap is blank | The tile provider is unreachable or blocks the request. Switch basemap |
| The timeline does not hide anything | Expected with the current query (see the note in [Filter by year](#filter-by-year-with-the-timeline)) |
| The map does not open on the `extent` set in `map-options` | Known limitation (see the note in [Customize the map](#customize-the-map)) |
