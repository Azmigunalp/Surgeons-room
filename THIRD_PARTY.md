# Third-party material

| What | Where in this repo | Source | License |
|---|---|---|---|
| Canvas neon and lightbox treatment, informed by sign drawing | `src/game/056-dress.js` | NEON//DISTRICT by mohamedachrefelouafi | MIT |
| Lower Manhattan building footprints and heights, taxi trip paths | `data/nyc/buildings.json`, `data/nyc/trips.json`, derived `src/nyc-data.js` | https://github.com/visgl/deck.gl-data (examples/trips) | MIT, Copyright (c) 2017 Uber Technologies, Inc. (`data/nyc/LICENSE`) |
| Car models (sedan, taxi, police, suv, van, truck, hatchback-sports) and shop buildings (building-a..f) | `assets/kenney/`, converted into `src/assets.js` and inlined in `game.js` (the cars still ship as data, though the traffic has used the procedural cars of `052-cars.js` since 2026-12-07) | Kenney Car Kit and City Kit (Commercial), https://kenney.nl | CC0 1.0 (public domain) |
| Detail textures: Asphalt 02, Granular Concrete, Red Brick 03, White Sandstone Blocks 02, Forest Ground 01, Dry Ground Rocks, Rock Face 03, Weathered Brown Planks, Roof Slates 02, Bark Brown 02 (by Rob Tuytel, Dario Barresi, Michael Jenkins, Rico Cilliers, Dimitrios Savva) | `assets/tex/` (1024 px) and `assets/tex/s/` (512 px, phones), repacked by `tools/tex_prep.py` | Poly Haven, https://polyhaven.com/textures | CC0 1.0 (public domain) |
| Pixel art effect animations (explosions, lightning strike), rendered to flipbook atlases by `scripts/pixelfx.mjs` | `assets/fx/` | pixelfx by Patch, https://github.com/patch-gg/pixelfx (Copyright (c) 2026 Patch); the explosions adapt Sprite Fusion's open-source pixel art VFX, https://www.spritefusion.com/pixel-art-vfx (Copyright (c) 2026 Hugo Duprez) | MIT |
| Void inward spiral, airborne motion and accretion disc, adapted from Small Magic 2.2.1 `hole.js` and `air.js` | `src/game/0875-void.js` | Small Magic 2.2.1 by Patch | MIT |
| Directional warm sunlight and cool atmospheric haze, adapted from Small Magic 2.2.1 | `src/game/0155-atmo.js` | Small Magic 2.2.1 by Patch | MIT |
| Scattered grass distance fade, adapted from Small Magic 2.2.1 | `src/game/045-nature.js` | Small Magic 2.2.1 by Patch | MIT |
| Seeded foliage-clump distribution, informed by the tree generator | `src/game/04-city.js` | Vegetation Generator by mohamedachrefelouafi | MIT |
| Tree leaf-clump atlas and bark | `assets/tex/leaves.webp`, `assets/tex/tree_bark.webp` (sources in `assets/fx/src/`) | Generated for this project with OpenAI image generation, processed by `scripts/fxtex.py` | made for this project |
| Hover mist and soft air streaks, adapted from `src/fx.js` | `src/game/0668-hover.js` | Small Magic 2.2.1 by Patch | MIT |
| Painted effect textures (smoke and flame atlases, explosion sheets, lightning bolts, shock ring, void disk, frost nova, ground slam, void implosion, damage marks, the crater's inside and lip, clouds) and the surface textures of the texture loop and later look tasks (`assets/tex/shopfronts.webp`, `food_places.webp`, `window_rooms.webp`, `room_floors.webp`, `room_walls.webp`, `sections.webp`, `ground_floor.webp`, `sign_bands.webp`, `roofs.webp`, `tower_floors.webp`, `murals.webp`, `ground_decals.webp`, `harbour-cover.webp`, `void-accretion.webp`, `tufts.webp`, `glove_backs.webp`, and the detail layers `meadow_new`, `forest_new`, `path_new`, `beach_new`, `sandstone`) | `assets/fx/*.webp`, `assets/tex/` (sources in the private repo) | generated for this project from 2026-12-05 on with ChatGPT image generation (OpenAI Codex CLI, the owner's account), cut out by `scripts/fxtex.py` | made for this project |
| Pedestrian bodies, skins, hair and clothes; the VR hands are cut from one of them | `assets/models/people/*.glb` (and `people/s/`) | made with MakeHuman's Blender add-on MPFB 2.0.18 from the MakeHuman system assets pack | CC0 (makehumancommunity.org; the add-on's code is GPL-3.0-or-later and is not shipped) |
| The blue-haired character | `assets/models/mavi.glb`, `mavi-s.glb` | the owner's own model, rigged with Mesh2Motion | used with the owner's permission |
| Animation clips of the people (walk, run, jump, melee, roll and the rest) | `src/anim-data.js`, inlined in `game.js` (`scripts/anims.mjs`) | Quaternius Universal Animation Library (https://quaternius.com), retargeted from a Mesh2Motion export | CC0 1.0 (public domain) |
| Fonts Bungee and Rubik | not stored here: `index.html` loads them from Google Fonts at run time | Google Fonts | SIL Open Font License 1.1 |
| three.js 0.170 | npm dependency, bundled into `game.js` | https://threejs.org | MIT |
| Rapier 0.21 (`@dimforge/rapier3d-compat`) | npm dependency, bundled into `game.js` | https://rapier.rs | Apache-2.0 |

Everything else (characters, city generation, nature, effects, audio synthesis, the One World Trade Center model) is procedural code written for this project.
# Bending Sandbox

The tsunami water swell in `src/game/0873-quake.js` is adapted from [AvatarCastingAbilitiesThreeJS](https://github.com/achrefelouafi/AvatarCastingAbilitiesThreeJS), copyright mohamedachrefelouafi, MIT license.

# Effekseer trial

Effekseer WebGL runtime 1.80.8 is MIT licensed. The explosion is adapted from FireBall.efkproj by Pierre, including its textures, CC0 (Effekseer sample pack).


# Clock tick

The tick and tock of the VR slow-motion clock (`src/game/0662-sound.js`, `CLOCK_WAV`) are cut from "clock ticking sound effect" (https://www.youtube.com/watch?v=XT0FLZymGE8), a free sound effect, used at the owner's request (2026-12-07).
