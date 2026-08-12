MAPBOX → MAPLIBRE: REPRODUCING JONNIWALKER'S FOG/LIGHTING STYLES
=================================================================
Goal: repro the 3 mapbox styles in input.txt (Taranaki black-fog spotlight,
Castle Valley, Baker) in MapLibre GL JS, full layer stacks incl. their custom
raster tilesets. Result: index.html (~30 layers), homemade texture tiles via
GDAL, headless-tested (Chrome). Serve: node serve.js [port] → currently http://localhost:8001 (8000 taken by music_box server.py)
(must be http, not file:// — see gotchas; python http.server RESETS under
maplibre's 128-way parallel tile fetch, hence the node server).

PROPERTY MAPPING (the core knowledge)
---------------------------------------
mapbox `fog`                      → maplibre `sky` (root prop or map.setSky())
  fog.color                       →   fog-color (+ horizon-color); needs terrain on
  fog.high-color                  →   sky-color
  fog.space-color                 →   sky-color / atmosphere on globe
  fog.range [a,b]                 →   no direct equiv; tune fog-ground-blend +
                                      horizon-fog-blend
  fog.horizon-blend               →   sky-horizon-blend
  atmosphere on globe             →   atmosphere-blend (zoom-interpolable)
mapbox terrain                    → identical: terrain:{source, exaggeration}
mapbox projection:'globe'         → projection:{type:'globe'} (v5+), GlobeControl
mapbox pitch cap 85               → maplibre maxPitch up to 180 (their 115.8°
                                      views are EASIER in maplibre)
raster-opacity/contrast/saturation/
 hue-rotate/brightness-min/max    → identical
mapbox raster-color               → NOT in maplibre; fake w/ hue-rotate combos or
                                      pre-tinted tiles. Their "red @41%": hue-rotate
                                      ~250 on green satellite + low opacity
hillshade                         → yes; hillshade-illumination-direction is a
                                      PAINT prop in maplibre (layout = validation err)

THE LOOK = LAYER STACKING (all in index.html)
1. background near-black (#010101/#171717/#2b2b2b per style)
2. satellite base (desaturated) + darkened duplicate (≈multiply → moody shadows)
   + hue-rotated duplicate (their "red @41%" layer)
3. GDAL texture stack (≙ their custom jonniwalker.* raster tilesets):
   tex-hypso (hypsometric tint), tex-aspect (warm NW light / cool SE shadow),
   tex-slope (slope darkening), tex-rough (TRI grain), then hillshade,
   tex-shade (igor shadows), tex-light (multidirectional white highlights)
4. OSM vectors (OpenFreeMap): glacier/agri/residential fills, water fill +
   white outline + glow overlay (Baker), waterways, roads w/ offset purple/black
   shadow dup (their translate trick), state/county dashed boundaries
5. contours from gdal_contour (100m + 500m index + labels)
6. mask vignette: world polygon w/ circular hole + feather ring (geojson,
   rebuilt per preset) — their "Map Mask" layers
7. labels: place circles w/ purple stroke, names, peaks w/ elevation (italic)
8. sky/fog near-black + terrain 1.2–1.5x = spotlight
Presets (Taranaki/Castle Valley/Baker/Six Rivers) swap palette+groups+mask+cam.
CONTROLS: global sliders (fog blends, exaggeration, hillshade shadow) + per
layer group: on/off checkbox, blend select (raster groups), opacity slider.
Slider handlers are rAF-coalesced + style transition {duration:0} — instant,
no easing lag. GL has NO true blend modes (mapbox neither) — multiply/screen/
overlay are emulated on raster layers via contrast/brightness-min/max deltas
against captured base values; presets reset controls and re-capture bases.
Collapsible verbose console. UI: ochre (#cc7722) accents, compact thumbs.

GDAL TEXTURE PIPELINE (build_textures.sh, scratchpad — copy kept simple)
1. fetch AWS terrarium DEM pngs z12 for 3 regions, georef each
   (gdal_translate -a_ullr, EPSG:3857), gdalbuildvrt mosaic
2. decode terrarium: (R*256+G+B/256)-32768 via gdal_calc → dem.tif
3. gdaldem: hillshade -igor, hillshade -multidirectional, slope, TRI -alg
   Riley, aspect, color-relief (hypso + aspect ramps w/ -alpha)
4. gray → RGBA: igor as black w/ alpha=255-v; multi as white w/
   alpha=(v-140)*2.2; slope alpha=slope*3; TRI alpha=v*8 (gdalbuildvrt -separate)
5. gdal_contour -i 100 → ogr2ogr 4326 geojson → tippecanoe -e (raw pbf, -pC)
6. gdal2tiles --xyz -z 7-13 → tiles/tex-{shade,light,slope,rough,hypso,aspect}/
Used miniforge GDAL 3.10 (/Users/good_mbp/miniforge3/bin) — macports gdal 3.12
is a debug build MISSING PNG+WMS drivers, unusable here.

MORE TILES AT ONCE
- maplibregl.setMaxParallelImageRequests(128)  (default 16)
- maplibregl.setWorkerCount(cores-2)
- Map opts: maxTileCacheSize:4096, maxTileCacheZoomLevels:10,
  cancelPendingTileRequestsWhileZooming:false

KEYLESS SOURCES
- DEM live terrain: https://tiles.mapterhorn.com/tilejson.json (raster-dem;
  maplibre wants SEPARATE source objects for terrain vs hillshade)
- DEM for baking: s3.amazonaws.com/elevation-tiles-prod/terrarium/{z}/{x}/{y}.png
- Satellite: Esri World_Imagery tile/{z}/{y}/{x}
- OSM vectors+glyphs: tiles.openfreemap.org/planet, .../fonts/{fontstack}/{range}.pbf
  (fonts: Noto Sans Regular/Bold/Italic)

GOTCHAS
- maplibre v6 (6.2.0) dropped UMD — ESM only. Single-file <script src> page →
  use v5.x (vendored 5.24.0 in vendor/).
- file:// + CDN script → Chrome ORB-blocks (ERR_BLOCKED_BY_ORB). Vendored + http.
- Texture tilesets are sparse (3 regions only) → 404s outside them are normal;
  console logs them as warnings. ERR_ABORTED tile fails = maplibre canceling
  stale requests; harmless.
- OpenMapTiles schema names: landcover class ice/farmland/grass, landuse class
  residential/…, transportation class trunk/primary/…, boundary admin_level 4/6,
  place class city/town/village, mountain_peak (name, ele).

SIX RIVERS EXPERIMENT (build_sixrivers.sh)
20x20mi patch centered on Preston Peak (-123.6119, 41.8352), Siskiyou
Wilderness / Six Rivers NF. 4th preset button.
- DEM: USGS 3DEP exportImage, 6000px = 7.2 m/px. Server 504s on big requests
  → fetched as 16x 1500px chunks w/ retries, gdalbuildvrt mosaic.
- NLCD: MRLC WMS GetMap (CONUS_Land_Cover, CONUS_Canopy), 2048px, pre-styled
  PNG, -expand rgba when paletted.
- Terrain-toolbox products (all gdaldem): igor hillshade, multidirectional
  highlights, slope, aspect tint, TPI (edge/ridge highlighting: ridges white,
  ravines blue), roughness, hypso 0-2300m, residual relief "texture shade"
  (dem minus 200m cubicspline smooth = high-pass), 40m contours (200m index).
- Tiled z8-14 into tiles/sr-* (10 rasters + 1 vector contour set), 13 layers
  in-map, all opacity-scaled by the texture strength slider.

VOLUMETRIC CLOUDS (@takram/three-clouds overlay)
Drifting clouds over the maplibre map. Separate transparent WebGL2 canvas
(vendor/clouds-overlay.js, esbuild IIFE of three + postprocessing + takram);
maplibre has NO getFreeCameraOptions — camera lng/lat comes exact from
transform.getCameraLngLat(); altitude derived (D = (h/2)/tan(fov/2) * m-per-px,
alt = centerElev + D*cos(pitch)) because transform.getCameraAltitude() returns
NaN in maplibre 5.24 w/ terrain. ECEF via Geodetic.toECEF + ENU basis.
LAG FIX: overlay renders inside map.on('render') — same rAF tick, same
transform, no one-frame lag; an idle rAF loop (only when the map hasn't
painted for >100ms) keeps the drift animation alive.
CRITICAL WIRING (vanilla, no react):
- CloudsEffect defaults skipRendering=TRUE (AerialPerspective normally
  composites it). Standalone: clouds.skipRendering = false or NOTHING renders.
- Atmosphere LUTs required or radiance samples black: generate at runtime w/
  PrecomputedTexturesGenerator(renderer).update() → assign all textures onto
  the effect. No asset downloads (procedural LocalWeather/CloudShape/
  CloudShapeDetail/Turbulence; only vendor/stbn.bin is fetched).
- clouds.haze=false (haze washes the near-black fog), clouds.clouds
  .maxRayDistance capped (view distance slider) to keep sky black.
Sliders: on/off, quality, coverage, altitude, thickness, density, high cirrus,
wind speed/direction, render scale, view distance km.
ONE LIGHT (terrain; clouds now separate — see CLOUD LIGHT below): az/el sliders drive
(a) hillshade-illumination-direction + -altitude (paint, works in 5.24; layout
fallback guarded) on both hillshade layers, (b) shadow alpha, relief
exaggeration (0.3..0.75) and highlight warmth/intensity all scaled by
elevation (low sun = deeper/warmer), (c) 'sun-dim' world fill (#000308,
opacity=(1-sin el)^1.5*0.4) dims satellite/textures/vectors globally, labels
stay lit, (d) clouds.sunDirection as an ECEF vector from az/el in the ENU
frame at map center, refreshed every frame. Baked gdal texture tiles keep
their frozen light — everything live relights.
DEM OCCLUSION: peaks occlude clouds. vendor/terrain/{region}.bin = 320x320
Int16 heightmaps (gdalwarp of each region's dem.tif to EPSG:4326) + meta.json.
Overlay builds an ECEF grid mesh (MeshBasicMaterial colorWrite:false —
depth-only) in the clouds scene; the raymarch consumes scene depth so terrain
clips clouds. Rebuilt on preset switch (region) + exaggeration slider (elev *
exag matches maplibre's rendered terrain). Drop cloud altitude below the peaks
to see clouds weave between ridges.
Known quirks: overlay camera is re-derived (not shared) so occlusion edges can
drift a few px vs the map's own terrain; faint far-cloud band near horizon.
PAN-UNSTICK FIX (2026-08): during a drag maplibre FREEZES transform.elevation
(camera altitude const) but queryTerrainElevation(center) keeps tracking the
terrain under the moving center (~200m swings) — overlay used the latter, so
its camera bobbed vs the map's and clouds swam, snapping back on release.
Bundle patched (vendor/clouds-overlay.js, .bak = pre-patch) to prefer
transform.elevation for center elev, queryTerrainElevation only as fallback.
Verified: scripted 200px drag at z13.9/pitch52, clouds stay pinned mid-drag.
RELEASE-SNAP: even fixed, the MAP itself jumps on drag release — maplibre
freezes center elevation during drag then recalculateZoomAndCenter(terrain)
reconciles in one frame (~200m/drag in steep terrain). 'no pan-release
snap' tickbox (default ON) → map.setCenterClampedToGround(false), kills
the recalc entirely; elevation verified constant through drag+release.
Trade-off: camera altitude doesn't ride terrain on long pans.
clouds-test.html = standalone repro page (no occluder).
CLOUDS ↔ SCENE COUPLING (fix for "decouples at z9.5"): NOT a camera bug —
camera tracks continuously through 9.5 (globe→mercator morph is z11-12).
Two real causes: (1) below ~z10 cloud shape detail (100s of m) is sub-pixel
from the 80km+ camera; raymarch blue-noise dither renders as gray static
pasted over the map. (2) clouds were physically-lit daylight gray on a
near-black spotlight scene — shared sun DIRECTION but not tone. Fix in
index.html applyCloudMood(): overlay canvas opacity smoothsteps 0→1 over
z8.7→10.5 (cloudsApi.enabled=false when fully faded, saves GPU).
CLOUD LIGHT (separate from terrain, per client): cl-saz/cl-sel sliders →
clouds.sunDirection only (terrain applyLight no longer touches clouds);
cl-bri/cl-sat sliders → CSS brightness()/saturate() on #clouds-canvas
(filter 'none' at 1/1). rAF-coalesced on map 'move' + sliders.
NB the earlier auto-darken (brightness tied to terrain sun-el) made clouds
flat gray even at el 88 — that coupling is removed, tone is manual now.
Cloud tint picker (cl-tint, white=off): CSS sepia(sat)→hue-rotate(hue-38°)
→saturate colorize chain appended to the canvas filter.
DEFAULTS (client-tuned, 2026-08): exag 0.9, hillshade shadow 1, terrain
light az 113 el 13; clouds high/cov .27/alt 1050/den .02/wind 60; cloud
light az 61 el 18, brightness 1.5, saturation .63. Cloud params init FROM
the HTML slider values (single source of truth). c-tint wash default
#5711c0 (style layer paints match: tint-fill fill + sat-tint hue-rotate
144). sixrivers preset: contours+tint on, parks off, and new per-preset
fx:{group:[blend,opacity]} applied after captureBases — sixrivers
screen/.22, contours multiply/1, tint multiply/.8, texture normal/1.26,
labels normal/.5 (opacities eyeballed from client screenshot thumbs).
BLEND MODES (all emulated — GL has none): normal/multiply/darken/overlay/
soft-light/screen/luminosity/color-burn. Raster = contrast/brightness/
saturation deltas (raster-saturation added to RASTER_FX for luminosity);
vector = color transforms (luminosity→luma gray, color-burn→gamma 2).
High cirrus tickbox (cl-cir-on): off→highClouds 0, on→slider value.
Wind speed slider max 150.
Terrain brightness slider (lbr, 0-5, 1=neutral, light section): scales
sun-dim + hillshade shadow alpha by (2-bri), highlight alpha by bri;
bri 2 = no dim/no shadow/2x highlights; bri>2 flips sun-dim layer to a
WHITE lift fill, opacity (bri-2)*0.13 (0.39 at 5). Applied in applyLight.
MATTE tickbox (default on, light section): hillshade-method 'igor'
(diffuse; supported in 5.24, try/catch guarded) + highlight alpha x0.25 +
shadow x0.85 — kills the warm specular sheen that read plasticky.
Off = 'standard' + full highlights.
EXPORT/LOAD VALUES buttons (preset row): dumps every #panel input/select
(68 controls) + camera to maplab-values.json; load re-applies by setting
each control and dispatching its input/change event (all handlers refire).
PRESET BUTTONS = LOCATION ONLY (2026-08): fly cam + move mask + featured
pins + swap cloud occluder region. NO style reset — sky/paints/groups/fx/
sliders (incl. loaded values) untouched. Full looks still in PRESETS{},
applied once at startup (sixrivers). Castle Valley button removed.
SITE DEFAULTS: maplab-values.json in top dir is fetched at map load and
applied over the built-ins (re-export via the button + overwrite the file
to change defaults). Camera from the file applies only when the URL has
no #hash at page open (HAD_HASH const — maplibre hash:true writes one on
first render, so check happens pre-Map()).
DEPLOY: github.com/evanapplegate/magnificent-slippy-map (public), GH
Pages from main branch root → evanapplegate.github.io/magnificent-slippy-map
git ignores the screen-rec mp4. Tiles are in the repo (355MB, 20k files).
Occluder .bin only covers the preset region; outside it clouds float over
peaks — moot at default 2800m altitude + the zoom fade.

FILES
- index.html — the demo (52 layers, 4 presets)
- serve.js — static server (handles parallel tile load, pbf mime)
- vendor/ — maplibre-gl 5.24.0 UMD js+css
- tiles/tex-*/ — baked texture tiles (z7-13, 3 regions)
- tiles/sr-*/ — Six Rivers 3DEP/NLCD stack (z8-14) + sr-contours vector
- tiles/contours/ — tippecanoe vector tiles of 100m contours (z7-13)
- vendor/clouds-overlay.js + stbn.bin — clouds bundle (src: scratchpad
  cloudsrc/entry.js; rebuild: esbuild entry.js --bundle --format=iife
  --global-name=CloudsOverlay --minify)
- clouds-test.html + vendor/clouds-test.js — minimal standalone clouds page
- input.txt — original mapbox style breakdowns
