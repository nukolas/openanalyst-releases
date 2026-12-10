<p align="center"><img src="screenshots/logo.png" width="200" alt="OpenAnalyst-beta's icon: a rock face of folded beds cut by three faults"></p>

# OpenAnalyst-beta

A 3D viewer and analysis app for geoscience data. It reads and writes `.geoh5` projects and runs on macOS, Windows and Linux,
on Intel/AMD and ARM.

**[Download the latest version](https://github.com/nukolas/openanalyst-releases/releases/latest)** · Install on
[macOS](INSTALL-macOS.md), [Windows](INSTALL-Windows.md) or [Linux](INSTALL-Linux.md) · [Licence](LICENCE.txt)

![A joint inversion's density model with its high-density shell, drillholes coloured by geology and three seismic lines in one 3D view](screenshots/overview.png)

*The pictures show the Vulcan project in South Australia (a joint inversion, drillholes and seismic), apart from the Grand Canyon.*

## What it does

### Drillholes, models and sections

![Drillholes coloured by their logged geology over a slice of the density model, beside a section tile through both](screenshots/drillholes.png)

- Drillholes from collar, survey and interval CSVs, with checks before the import: tubes coloured by any column, logs beside
  the hole, labels, filters, queries, composites and intercepts.
- Tensor and octree block models: slices you drag by their label, class shells, masks and thresholds.
- Sections drawn on a map: a live tile showing holes, models and surfaces along the line.

### Geological models from rules

![A geological model built from the logged holes: its history of units in the panel, the model cut open beside it](screenshots/geomodel.png)

- **Data › Geological models › New geological model…** suggests a model from what the project holds: the map's units,
  bedding measurements, logged drillholes, faults and the ground.
- You write the geological history, youngest at the top: series of units with eroding or onlapping bases, faults that move
  everything older (dip, throw, offset), and a weathering rule. The rules turn the labels into the constraints the model
  must honour.
- Each series is a smooth field fitted to its data by a small neural network; each fault's throw is fitted at the same
  time. Build runs in four steps (a prior, then the map, the events, then the drilling); each step adds one kind of data,
  so you can see what it changes.
- The result is a block model of units, a field per series and a surface for every boundary and fault, rebuilt in place.
  It says how many of the labelled points it honours. **Compare** checks two models cell by cell: the share of cells in
  the same unit, overall and for each unit.

### Deep time

![The Vulcan project's place on Müller et al. 2022's globe at 150 Ma, with seafloor age, plate boundaries and plate motion, beside its column and the time bar](screenshots/deeptime.png)

- **View › Deep time** shows where your project was at any age: a globe or world map of the plates, its plate, latitude,
  which way north pointed, the nearest plate boundary and how fast it was moving.
- A time bar in millions of years with the geological periods; play it, step it or drag it.
- Plate boundaries by type, with teeth on subduction zones, plate motion arrows (inside deforming zones too), seafloor age
  from Müller et al. 2022's age grids, and PALEOMAP's elevation maps of the time.
- Plate models: Müller et al. 2022 (the default), Müller et al. 2019, Merdith et al. 2021, Cao et al. 2024 and PALEOMAP,
  each downloaded once when you turn it on.
- **Show this age in the views** fades the project's mapped units by the clock: units laid down later are faint, those
  being laid down half faded, and the map's navigation box adds a north arrow for then.

### Grids, surfaces and points

![The Layers panel with a magnetics grid's colour settings open, the grid lifted by its values in 3D and its tilt on a map](screenshots/layers.png)

- Several linked 3D views, maps and sections at once. Each can show the same layer in its own way.
- Over 100 colour maps, histogram ranges, equal-area and log stretches, classes and categories.
- Grids lifted by their values, or by terrain; smoothing and upward continuation.
- Scattered points drawn as a surface: natural neighbour, inverse distance, triangles, Voronoi cells or hexagons.

### Seismic

![Three 2D seismic lines in depth with drillholes, over a slice of the density model](screenshots/seismic.png)

- SEG-Y 2D lines and 3D volumes, including volumes larger than memory. The app guesses where each header value is and
  shows its guesses for you to check before the import.
- Gain, clip, polarity and wiggles; inline, crossline and time slices; depth conversion by a velocity model.

### Maps, imagery and terrain from the web

![Satellite imagery draped on the Grand Canyon's terrain](screenshots/web.png)

- Terrain, satellite imagery, geological maps, magnetics, gravity, earthquakes and published 3D models from open sources, each
  shown with its licence and credit.
- Live geology maps you can click to ask what is there.
- Large georeferenced pictures, draped on terrain, sections and models.

### Also

- **Uncertainty:** posterior draws of a model played as an animation, with averages, spreads, probabilities and their boundaries.
- **Lighting:** studio or torch light, shadows and fog, so the shape of surfaces and models is easy to see.
- **Formats:** `.geoh5`, CSV, GeoTIFF, ASCII grids, shapefile, GeoPackage, GeoJSON, KML, DXF, OBJ, UBC meshes and models, GOCAD,
  SEG-Y, and QGIS projects with their styles. Many can be saved back out.
- **Coordinates:** data in another system is converted as it is imported; a whole project can be reprojected.
- **Agents:** an AI agent can drive the window you have open, if you allow it, and every change can be undone.
- **Private:** no account and no telemetry. It uses the internet for maps you ask for and to look for updates, which can be
  turned off.
- **Updates itself:** it looks for a newer signed version, downloads it, and restarts into it when you choose.

## It is a beta

Keep copies of projects you can't make again, and check results before relying on them. It isn't signed with an Apple or Microsoft
certificate, so the first open takes an extra step, described in the install pages. It needs a graphics driver with Metal, Vulkan or
DirectX 12.

**Problems and ideas:** open an [issue](https://github.com/nukolas/openanalyst-releases/issues). Don't attach confidential data.

This repository holds builds only, not the source ("Source code" on a release is only this page's files). Using the app means you
agree to its [licence](LICENCE.txt).

<sub>Terrain in the Grand Canyon picture: produced using Copernicus WorldDEM-30 © DLR e.V. 2010-2014 and © Airbus Defence and Space
GmbH 2014-2018, provided under COPERNICUS by the European Union and ESA; all rights reserved. Imagery:
[EOxCloudless](https://cloudless.eox.at) by EOX IT Services GmbH (contains modified Copernicus Sentinel data 2016),
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Deep time: plates and seafloor age, Müller et al. 2022
([CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)); timescale, ICS International Chronostratigraphic Chart
v2023/09.</sub>
