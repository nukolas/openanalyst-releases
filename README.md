<p align="center"><img src="screenshots/logo.png" width="160" alt="OpenAnalyst-beta's icon: a rock face of folded beds cut by three faults"></p>

<h1 align="center">OpenAnalyst-beta</h1>

<p align="center">A 3D viewer and analysis app for geoscience data: drillholes, block models, seismic, grids, surfaces and maps
in one project. It reads and writes <code>.geoh5</code> and runs on macOS, Windows and Linux.</p>

<p align="center"><b><a href="https://github.com/nukolas/openanalyst-releases/releases/latest">Download the latest version</a></b>
· Install on <a href="INSTALL-macOS.md">macOS</a>, <a href="INSTALL-Windows.md">Windows</a> or <a href="INSTALL-Linux.md">Linux</a>
· <a href="WHATS-NEW.md">What's new in 0.2.18</a></p>

![A tour of the app: the 3D viewer turning round drillholes, models and seismic; Studio, Torch and Flat lighting; four linked views turning together and resized; a 3D view beside a map and a section; the Geology and geophysics browser, a live geology map and a downloaded magnetics grid; the zone check on a globe; and the project's place on the plates back to 600 million years ago](screenshots/tour.webp)

*The Vulcan project in South Australia: a joint inversion, drillholes, seismic lines and a geological model.*

## The window

- **Views** fill the window: 3D views, maps, sections, deep time and the zone check, side by side. Drag a view's label
  to move it, drag the edges between views to resize them, or pop a view out into its own window. Each view shows its
  own layers in its own colours.
- **The dock** along the top of each view holds that view's Layers list, Lighting, Grid, Link view (move its camera
  with the others), Link slices, Pop out, New (another view beside it) and Close.
- **The Layers panel** on the left (P) lists every object in the project, by type or by group. A badge for each view
  shows and hides the object there. Click an object to open its settings beside the list.
- **In a view**, drag to orbit, scroll to zoom towards the pointer, double-click an object for its settings, and
  right-click it for its menu. Each slice has a handle you drag to move it.
- **The top bar** has Open, Save, Undo, the menus and one search field (⌘K or Ctrl+K) that finds a layer or runs any
  command. **The status bar** shows the coordinate system (click it to change it) and the value under the pointer.
- **File › Settings** holds every value you can tune, each with its explanation and a reset.

## What it does

| | |
|---|---|
| **Drillholes** | Collar, survey and interval CSVs, checked before the import. Tubes coloured by any column, logs, labels, filters, queries, composites and intercepts. |
| **Block models** | Tensor and octree models, UBC and GOCAD. Slices, class shells, masks and thresholds; sections cut through them. |
| **Geological models** | Built from your geological history, the map, the drilling and the seismic. A block model of units and a surface for every boundary and fault. |
| **Seismic** | 2D lines and 3D volumes from SEG-Y, larger than memory. Gain, clip, wiggles, slices and depth conversion. |
| **Grids, surfaces, points** | Over 100 colour maps, lifted grids, smoothing, trend removal, moving onto a terrain, and scattered points drawn as surfaces. |
| **Web data** | Basemaps, terrain, imagery, geological maps, magnetics, gravity, earthquakes and published 3D models from open sources, each with its licence and credit. |
| **Spectral images** | Satellite scenes from open sources and files: a cell's spectrum, mineral maps, indices and unmixing. |
| **Deep time** | Where the project was on the plates at any age, with plate boundaries, motion, seafloor age and the elevation of the time. |
| **Uncertainty** | Posterior draws of an inversion played as an animation, with spreads, probabilities and their boundaries. |
| **Formats** | `.geoh5`, CSV, GeoTIFF, ASCII grids, shapefile, GeoPackage, GeoJSON, KML, DXF, OBJ, UBC, GOCAD, SEG-Y and QGIS projects. |
| **Coordinates** | Imports are converted into the project's system; a project without one is asked for one. |
| **Claude Code** | With the app open, Claude Code can drive it: open projects, run tools, style the views and take pictures of them, each change an undo step. `oa-cli` is the same on the command line. |

<table>
<tr>
<td width="33%"><img src="screenshots/drillholes.png" alt="Drillholes coloured by their logged geology over a slice of the density model, beside a section tile through both"><br><sub>Drillholes, a model slice and a section</sub></td>
<td width="33%"><img src="screenshots/geomodel.png" alt="A geological model built from the logged holes: its history of units in the panel, the model cut open beside it"><br><sub>A geological model and its history</sub></td>
<td width="33%"><img src="screenshots/seismic.png" alt="Three 2D seismic lines in depth with drillholes, over a slice of the density model"><br><sub>Seismic lines in depth with the holes</sub></td>
</tr>
<tr>
<td><img src="screenshots/layers.png" alt="The Layers panel with a magnetics grid's colour settings open, the grid lifted by its values in 3D and its tilt on a map"><br><sub>The Layers panel and a grid's settings</sub></td>
<td><img src="screenshots/deeptime.png" alt="The Vulcan project's place on Müller et al. 2022's globe at 150 Ma, with seafloor age, plate boundaries and plate motion"><br><sub>Deep time at 150 million years ago</sub></td>
<td><img src="screenshots/web.png" alt="Satellite imagery draped on the Grand Canyon's terrain"><br><sub>Open terrain and imagery from the web</sub></td>
</tr>
</table>

The app needs no account and has no telemetry; a few of the web sources ask for their own free sign-in. The app uses the internet only for the maps and data you ask for and to look for updates,
which can be turned off. It updates itself from signed releases when you choose. An AI agent can drive the window if
you allow it, and every change can be undone.

## It is a beta

Keep copies of projects you can't make again, and check results before relying on them. The app isn't signed with an
Apple or Microsoft certificate, so the first open takes an extra step, described in the install pages. It needs a
graphics driver with Metal, Vulkan or DirectX 12.

**Problems and ideas:** open an [issue](https://github.com/nukolas/openanalyst-releases/issues). Don't attach confidential
data. This repository holds builds only, not the source. Using the app means you agree to its [licence](LICENCE.txt).

<sub>Grand Canyon terrain: produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space GmbH
2014-2018, provided under COPERNICUS by the European Union and ESA; all rights reserved. Imagery:
[EOxCloudless](https://cloudless.eox.at) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Deep time: plates and seafloor age, Müller et al. 2022; plates
in the animation, Cao et al. 2024 (both [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); timescale, ICS
International Chronostratigraphic Chart v2023/09. In the animation: surface geology and magnetics © Commonwealth of
Australia (Geoscience Australia), CC BY 4.0; zone check land, Natural Earth (public domain).</sub>
