# What's new in OpenAnalyst-beta

[Back to the overview](README.md) · [Download the latest version](https://github.com/nukolas/openanalyst-releases/releases/latest)

- [0.2.18](#new-in-0218): satellite spectral images and mineral maps, geochemistry as numbers, drillholes and 3D models from surveys
- [0.2.17](#new-in-0217): structure layers with map symbols, a stereonet linked to the map
- [0.2.16](#new-in-0216): geological surveys and land cover, grid filters, watersheds, kriging, lay on and convert anything, a measuring tape
- [0.2.15](#new-in-0215): settings docked beside the layer list, the Project tab folds with filters on
- [0.2.14](#new-in-0214): remove a trend, move and edit objects, work on several layers at once, less memory
- [0.2.13](#new-in-0213): Claude Code drives the app
- [0.2.12](#new-in-0212): smoother on slower computers; asks for a missing coordinate system
- [0.2.11](#new-in-0211): slice pills stay put
- [0.2.10](#new-in-0210): release notes with demo clips
- [0.2.9](#new-in-029): relief basemaps, Link view and Link slices, the zone check, Colour by in each view

## New in 0.2.18

**Spectral images from satellites.** Search ASTER, Sentinel-2, Tanager, EMIT and Hyperion scenes over your project, and
download one cut to the area. Australia's Barest Earth image is there too. Hyperion, EnMAP, PRISMA and DESIS files come
from their publishers' sites: the app opens the page, then imports the file. *Data › Web data › Spectral image…*

![An invented hill altered in rings: a colour picture of three bands, one cell's spectrum with the minerals it is most like, and the map of its minerals](screenshots/demo_spectral.webp)

The EMIT download and the EMIT, Hyperion, EnMAP, PRISMA and DESIS imports are new and have only been tested on files we
made, so check their results. If one goes wrong, please open an issue.

**Spectrum and mineral maps.** Click a cell of a spectral image to see its spectrum, its absorptions and the minerals it is
most like. Map minerals over the whole image, measure absorptions, take out cloud, water and plants, make mineral indices,
and unmix cells. The spectra compared are 18 from the USGS Spectral Library. A match says which mineral is nearest; it
isn't proof of the mineral. *Data › Spectral*

**Geochemistry as numbers.** Rock, soil and stream sediment samples from geological surveys come in with a number for each
element and its unit. Each survey's codes for not analysed and below detection are read, so they no longer look like
assays. *Data › Web data › Geology and geophysics… › Surveys*

**Drillholes, 3D models and seismic from surveys.** Survey drillholes download as drillholes, with their directions, depths
and intervals where they are published. Published 3D models, fault networks and seismic surveys are in the lists with their
size, licence and how much of your project they reach. Every layer a survey lists is shown, and one that can't be
downloaded says why.

**Sign in when a layer needs it.** A download that needs a free NASA Earthdata sign-in asks for it, then carries on. Your
sign-in is kept in your computer's own password store and sent only to NASA.

Also: geological models can fold a series, keep one inside a shear zone, and give a granite its mapped outline with walls
that dip; a grid made from another goes just above it in the layer list; and downloads of survey polygons no longer lose
features on servers that send them in no fixed order.

## New in 0.2.17

**Structure layers.** Dips and strikes are now their own kind of layer. Maps draw the standard symbol for bedding,
overturned bedding, cleavage, faults, joints, veins and lineations, with the dip beside it, and thin them so none overlap.
In 3D each plane is a small tilted disc and each lineation an arrow. Sections draw each reading at its apparent dip.
*Right-click points › Make a structure layer*

![Invented readings of a fold as map symbols, as tilted discs in 3D, at their apparent dips on a section, and one limb picked on the stereonet](screenshots/demo_structure.webp)

**Stereonet.** Plot a structure layer on an equal-area stereonet. Draw round readings on it to pick them, and the map rings
them; click one on the map and the net marks it. It gives the mean plane, or the fold axis where the beds are folded.
*View › Stereonet…*

**Dips and strikes from files and surveys.** A CSV, a shapefile or a survey download with dip and azimuth columns comes in
as a structure layer. If the file doesn't say whether its azimuths are strikes or dip directions, OpenAnalyst asks.
Victoria's structure measurements, outcrop descriptions and faults are in the Surveys list.

Also: the coordinate grid reaches round everything shown; a geological model takes only the bedding from a structure layer;
text columns in a CSV come in; and surfaces, lifted grids, lines, drillholes and models convert to structure readings.

## New in 0.2.16

**Geological surveys and land cover.** Browse the layers of 36 geological surveys by country, state or province: geology,
geophysics, geochemistry, drillholes and groundwater. Tick several and download them over one area, or add them as live
layers. Land cover for the whole world is there too. Each layer shows its credit and licence, and says so where the
survey's terms aren't known. *Data › Web data › Geology and geophysics… › Surveys*

![The Surveys tab listing the Geological Survey of Queensland's layers, then Mount Isa's surface geology with land cover, and land cover under geological boundaries](screenshots/demo_surveys.webp)

**Filter grid.** Process magnetic and gravity grids with a live preview: derivatives, tilt and other edge maps, reduction
to the pole, upward and downward continuation, wavelength cuts and line noise. A chart shows how strong each wavelength is
and what the filter keeps. *Source depths*, under *Data › Grids*, estimates how deep the sources are. *Right-click a grid
layer › Filter grid…*

![An invented magnetic grid reduced to the pole, cut to a band of wavelengths, and with its line noise taken out](screenshots/demo_filters.webp)

**Watersheds.** Draw streams and catchments from any elevation grid: by stream reach, by sample site or as whole basins.
Give it geochemical samples and each catchment is coloured by what its samples say. *Slope, curvature, wetness…* beside it
makes terrain maps. *Data › Terrain › Watersheds…*

![Invented stream samples on open terrain, then the catchment of each coloured by its value](screenshots/demo_sheds.webp)

**Kriging and other gridding.** Make a grid or a block model from scattered values by kriging, minimum curvature or inverse
distance. The window fits the variogram, shows it, and tests every method on places left out so you can compare them.
*Data › Grids › Grid values…*

**Lay anything on anything, and convert between objects.** Lay points, lines, surfaces, grids, pictures, drillholes and
curtains on terrain, a surface or the top of a block model. Every kind of object now converts to every other kind that
makes sense. *Z offset*, in a layer's Display settings, draws it above or below its data. *Right-click a layer › Lay on,
or Convert to*

**Measuring tape.** Hold T and click to set the start, turn and zoom the view, then hold T and click again to set the end.
It shows the straight and level distances, the east, north and up parts, the bearing and the slope. *View › Measuring tape*

**Query cursor.** Press Q, then click anything to see its details without selecting it: a geology unit's name, age and
description, or a drillhole's rows at that depth. *View › Query cursor*

**A new coordinate grid.** In 3D the grid lies on the terrain, or is a light box where there is none. In maps and sections
it lies on the faces you see. Turning it off removes all of it. Right-click the dock's *Grid* button to choose a form.

Also:

- Projects with very large grids are much faster: 37 million cells now draw in 3 to 6 ms a frame, where they took 23 to
  29.
- Picking on a large lifted grid, and changing its settings, no longer freezes the app.
- A colour range you drag on the histogram stays where you put it.
- Vertical exaggeration belongs to the view, so everything in it is stretched alike. Hillshade has its own controls in
  Lighting.
- A flat geology map can be laid on terrain and follows it.
- Several web sources download at once, and their coverage shows on a globe.
- Points can be drawn up to 999 pixels wide.
- Online models whose longitudes are rounded in the file, such as CSEM2, now import.
- Ridges no longer show black specks behind them.

## New in 0.2.15

**Settings beside the layer list.** Double-clicking an object in a view now highlights it in the Layers panel's *In this
view* list, with its settings docked beside the list. *Undock* moves the settings to a floating card, and *Dock* moves them
back. The app remembers which you chose. Views in their own window and the clean view always use the card.

**The Project tab folds with filters on.** Headings and folders now fold and unfold while type filters are on. Before, a
filter held them all open. Double-clicking a folder's name folds it too, and the tab's titles, arrows and rows now match
*In this view*. *Layers panel › Project*

## New in 0.2.14

**Remove trend.** Turn velocities that rise with depth into an anomaly. It takes the background out of a block model,
points, a grid or a curtain: the average at each level, a pressure law for sediments or hard rock, a polynomial along X,
Y, Z or any direction, or a reference model or table. The views and a chart of value against depth follow each change,
and *Apply* adds the anomaly in per cent, as a difference or as a score. *Data › Remove trend…*

![An invented velocity model: the values rise with depth, the average at each depth and then a pressure law are taken out, and a fast and a slow body are left](screenshots/demo_trend.webp)

**Move and edit.** Shift objects by metres, lay points and lines on a terrain, set or multiply heights, or turn them; or
add to, multiply, limit or take the log of their values. It works on every selected object at once, blue dots show where
they will go, and *Apply* is one undo step. *Data › Move and edit…*

![A line and points at sea level laid on the terrain above them](screenshots/demo_move.webp)

**Several layers at once.** Cmd-click or Shift-click several layers, then hide them, remove them from the view or delete
them together. The right-click menu acts on all of them, not just the one under the pointer. The view's list also groups
layers by type.

Also:

- Projects take less memory: 32-bit values stay 32-bit, an object goes to the graphics card when a view first shows it,
  and undo keeps at most 1 GB of arrays (Settings › Performance).
- Linux without a graphics driver: a project with drillholes no longer crashes the app.
- A point kept from a map layer's card keeps its value after save and reopen.
- A section's slice stays on its line when its model is moved.
- Imports read more files as they come: Hartebeesthoek94, Cape and Cape's UTM zones, any ESRI name of a coordinate system,
  longitude and latitude with none named (as WGS 84), colour TIFFs (as images) and TIFFs with each band in its own plane.
- Drillhole imports guess common column headers, a shapefile point with no location is skipped and counted, and a
  failed import names its file.

## New in 0.2.13

**Claude Code drives the app.** With OpenAnalyst open, Claude Code can find it and drive it from any folder: open a
project, run tools, colour and slice models, move views and take pictures of them, as you would. Each change it makes is
one undo step marked "Agent:", and the status bar shows Agent while it is connected. The app adds itself to Claude
Code's servers when it starts, if Claude Code is installed; start Claude Code again once after that. *Settings ›
Interface › Agent control and Connect Claude Code.*

Also:

- `oa-cli`, the command-line tool, comes with the app (inside the app on a Mac, beside it elsewhere).
- Agent control is on at the start: the window listens on this computer only, with a key only you can read.
- On Windows and Linux, the update from 0.2.12 brings the app but not `oa-cli`: download this version's ZIP once.

## New in 0.2.12

**Smoother on slower computers.** When the graphics card can't keep up while a 3D view moves, shadows, occlusion and
the like drop out, and on a slow card the view draws fewer pixels, until it stops; then it draws in full again. A fast
computer never steps down. The level a computer settles at is remembered for its graphics card, so the next session
starts there. *File › Settings › Lighting › Quality.*

**Asks for a missing coordinate system.** A project with coordinates and no coordinate system now asks for one when it
opens or when something is added to it. It offers what the data suggests first: the system an object's file names,
WGS 84 for longitude and latitude, or the zone check on a globe when the coordinates look like a UTM zone. *Not now*
leaves it until the project is opened again.

![The question on three projects: an object's file names the system, coordinates in degrees, and a UTM-like zone to check on a globe](screenshots/demo_crs.webp)

Also:

- Help › Performance report shows what the graphics card is doing while views move, with Copy, to send when something
  feels slow.
- A playing animation stutters less while imports and builds run: they leave the window a processor core and run below it.
- Drillholes with depth ticks and a mask's range drag draw a frame faster.
- Picking on large models stays fast when several are open.

## New in 0.2.11

**Slice pills stay put.** Each slice's pill has one spot on its slice. Panning or turning the view carries it with its
slice; only a zoom that pushes it out of the view moves it, onto the part of the slice still in view, and zooming back out
brings it home. A pill shows just its letter until the pointer is on it, and only the pill under the pointer opens.

![A model's three slices with their pills: a pan carries them with the slices, a zoom in moves them onto the slices in view, and zooming out brings them home](screenshots/demo_pills.webp)

## New in 0.2.10

**Release notes with demo clips.** When an update is ready, the app lists each new feature with a short looping clip of
it, what it does and where to find it; click a clip to enlarge it. An update that skips versions lists what is new in each
of them, and the first start of a new version shows the same list as *What's new*.

![What's new in 0.2.10: each feature of 0.2.10 and 0.2.9 with its clip, one enlarged and made small again](screenshots/demo_update_panel.webp)

## New in 0.2.9

**Relief basemaps.** Add web layer now starts on *Relief*: the ground's heights drawn by the app in the deep time view's
sea and land colours, shaded from the north-west. *Colour heights* and *Quiet dark* colour the same heights another way.
OpenTopoMap, Geoscience Australia's National Base Map and NASA's Blue Marble relief are new too.

![The same project over Relief, Colour heights, Quiet dark, OpenTopoMap, the GA National Base Map and NASA Blue Marble relief](screenshots/demo_basemaps.webp)

**Deep time's elevation as relief.** Elevation then uses the same colours and shading, and blends smoothly between
PALEOMAP's maps as the clock moves, from Pangaea to today.

![The world map from 250 million years ago to today, the land's height and the sea's depth shaded, the project's path in blue](screenshots/demo_deep_time.webp)

**Link view and Link slices on every view.** Two buttons on each view's dock: Link view moves a view's camera with
the others, and Link slices moves every model's slices together. Slice labels are now small ring chips with the slice's
letter; point at one to see where it is.

![A model's three slices with ring chips; the level slice's chip opens when it is selected and reads its elevation as it moves down](screenshots/demo_chips.webp)

![Two block models in two views: a level slice dragged down in one, the other model's slice following; then both cameras turning together](screenshots/demo_links.webp)

**Zone check.** New ▾ › Zone check shows the UTM zones and latitude bands on a globe, with your project placed by each
zone of a datum, so you can see which zone puts the data in the right place, and set it in one click.

![The zone check: the project's footprint placed by zones 53, 54 and 55 of GDA2020 on the globe](screenshots/demo_zones.webp)

**Each view colours by its own dataset.** Show the same model by density in one view and by susceptibility in the next:
Colour by now changes only the view you opened the settings from, and the row says which. *Use in every view* copies it
to the rest.

![One density model in two views: view 2's settings change its Colour by to the density's uncertainty, view 1 keeps density, then Use in every view](screenshots/demo_colour_by.webp)

<sub>The animations on this page show invented projects. Basemaps: Terrain Tiles by Tilezen
(registry.opendata.aws/terrain-tiles; its sources include © Commonwealth of Australia (Geoscience Australia) 2017, SRTM and
GMTED2010 courtesy of the U.S. Geological Survey, and ETOPO1 courtesy of NOAA NCEI); map data © OpenStreetMap contributors,
SRTM, map style © OpenTopoMap (CC BY-SA); © Commonwealth of Australia (Geoscience Australia), CC BY 4.0; NASA Blue Marble,
served by NASA EOSDIS GIBS. Deep time: PALEOMAP plates (Scotese 2016) and PaleoDEMs (Scotese & Wright 2018), CC BY 4.0.
Zone check land: Natural Earth (public domain).</sub>
