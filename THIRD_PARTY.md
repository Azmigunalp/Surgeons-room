# Third-party material

| What | Where in this repo | Source | License |
|---|---|---|---|
| Lower Manhattan building footprints and heights, taxi trip paths | `data/nyc/buildings.json`, `data/nyc/trips.json`, derived `src/nyc-data.js` | https://github.com/visgl/deck.gl-data (examples/trips) | MIT, Copyright (c) 2017 Uber Technologies, Inc. (`data/nyc/LICENSE`) |
| Car models (sedan, taxi, police, suv, van, truck, hatchback-sports) and shop buildings (building-a..f) | `assets/kenney/`, converted into `src/assets.js` | Kenney Car Kit and City Kit (Commercial), https://kenney.nl | CC0 1.0 (public domain) |
| Mint vehicle models (sedan, hatchback, SUV, pickup, van, taxi, police, bus) | `assets/models/cars/` | Mint Modeler: [sedan](https://mint.gg/free-3d-models/blue-sedan-car), [hatchback](https://mint.gg/free-3d-models/blue-hatchback-car), [SUV](https://mint.gg/free-3d-models/black-crossover-suv), [pickup](https://mint.gg/free-3d-models/single-cab-pickup-truck), [van](https://mint.gg/free-3d-models/white-delivery-van), [taxi](https://mint.gg/free-3d-models/yellow-taxi-cab), [police](https://mint.gg/free-3d-models/black-and-white-police-car), [bus](https://mint.gg/free-3d-models/blue-city-bus) | CC0 1.0 (public domain) |
| Detail textures: Asphalt 02, Granular Concrete, Red Brick 03, White Sandstone Blocks 02, Forest Ground 01, Dry Ground Rocks, Rock Face 03, Weathered Brown Planks, Roof Slates 02, Bark Brown 02 (by Rob Tuytel, Dario Barresi, Michael Jenkins, Rico Cilliers, Dimitrios Savva) | `assets/tex/` (1024 px) and `assets/tex/s/` (512 px, phones), repacked by `tools/tex_prep.py` | Poly Haven, https://polyhaven.com/textures | CC0 1.0 (public domain) |
| Pixel art effect animations (explosions, lightning strike), rendered to flipbook atlases by `scripts/pixelfx.mjs` | `assets/fx/` | pixelfx by Patch, https://github.com/patch-gg/pixelfx (Copyright (c) 2026 Patch); the explosions adapt Sprite Fusion's open-source pixel art VFX, https://www.spritefusion.com/pixel-art-vfx (Copyright (c) 2026 Hugo Duprez) | MIT |
| Void inward spiral, airborne motion and accretion disc, adapted from Small Magic 2.2.1 `hole.js` and `air.js` | `src/game/0875-void.js` | Small Magic 2.2.1 by Patch | MIT |
| Directional warm sunlight and cool atmospheric haze, adapted from Small Magic 2.2.1 | `src/game/0155-atmo.js` | Small Magic 2.2.1 by Patch | MIT |
| Scattered grass distance fade, adapted from Small Magic 2.2.1 | `src/game/045-nature.js` | Small Magic 2.2.1 by Patch | MIT |
| Seeded foliage-clump distribution, informed by the tree generator | `src/game/04-city.js` | Vegetation Generator by mohamedachrefelouafi | MIT |
| Tree leaf-clump atlas and bark | `assets/tex/leaves.webp`, `assets/tex/tree_bark.webp` (sources in `assets/fx/src/`) | Generated for this project with OpenAI image generation, processed by `scripts/fxtex.py` | made for this project |
| Hover mist and soft air streaks, adapted from `src/fx.js` | `src/game/0668-hover.js` | Small Magic 2.2.1 by Patch | MIT |
| Painted effect textures (smoke and flame atlases, explosion sheet, lightning bolts, shock ring, void disk, damage marks, the crater's inside and lip) and surface textures of the texture loop (`assets/tex/shopfronts.webp`, `food_places.webp`, `window_rooms.webp`: shop, cafe and room interiors seen through glass) | `assets/fx/*.webp` (sources in the private repo) | generated for this project on 2026-12-05 with ChatGPT image generation (OpenAI Codex CLI, the owner's account), cut out by `scripts/fxtex.py` | made for this project |
| Pedestrian bodies, skins, hair and clothes (`assets/models/people/*.glb`) | made with MakeHuman's Blender add-on MPFB 2.0.18 from the MakeHuman system assets pack | CC0 (makehumancommunity.org; the add-on's code is GPL-3.0-or-later and is not shipped) |
| The blue-haired character (`assets/models/mavi.glb`) | the owner's own model, rigged with Mesh2Motion | used with the owner's permission |
| three.js 0.170 | npm dependency, bundled into `game.js` | https://threejs.org | MIT |
| Rapier 0.14 (`@dimforge/rapier3d-compat`) | npm dependency, bundled into `game.js` | https://rapier.rs | Apache-2.0 |

Everything else (characters, city generation, nature, effects, audio synthesis, One World Trade Center and Statue of Liberty models) is procedural code written for this project.
The Statue of Liberty (1886) is modelled from the public-domain monument.
# Bending Sandbox

The tsunami water swell in `src/game/0873-quake.js` is adapted from [AvatarCastingAbilitiesThreeJS](https://github.com/achrefelouafi/AvatarCastingAbilitiesThreeJS), copyright mohamedachrefelouafi, MIT license.

# Effekseer trial

Effekseer WebGL runtime 1.80.8 is MIT licensed. The explosion is adapted from FireBall.efkproj by Pierre, including its textures, CC0 (Effekseer sample pack).


# Clock tick

The tick and tock of the VR slow-motion clock (`src/game/0662-sound.js`, `CLOCK_WAV`) are cut from "clock ticking sound effect" (https://www.youtube.com/watch?v=XT0FLZymGE8), a free sound effect, used at the owner's request (2026-12-07).
