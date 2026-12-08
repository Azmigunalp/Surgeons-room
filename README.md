# Surgeon's Room

An open-world browser game. Open a DOMAIN anywhere in **real Lower Manhattan** and cut anything inside it: skyscrapers, taxis, trees, people. Float the pieces, throw them where you aim, swap places with Teleport, steal hearts, and finish with a cinematic ult. A second character, Blaze, fights with fire.

**Play:** https://azmigunalp.github.io/Surgeons-room/

**VR (Meta Quest browser or PC VR):** https://azmigunalp.github.io/Surgeons-room/?vr

## Features
- 364 real Lower Manhattan buildings plus infill, a hand-built One World Trade Center, the Statue of Liberty and Battery Park
- Traffic on the real street network, police chases with an escape mechanic, pedestrians with anime faces
- Anime cel shading, outlines, painted sky, impact frames and zone ambience
- Nature zones around the city: golden fields, a cedar forest village, a red canyon and a wooden pier
- Six hidden fruits (Frost, Storm, Quake, Rubber, Void, Gravity): find one, eat it, gain its power set
- Hand-animated moves on 1-4 for every character (combo, kicks, dash strike, slam), a dodge roll and a superhero landing
- A VR mode: the sword is in your right hand, swing to cut everything along the blade's path
- Real physics: per-material density and friction, heavy chunks crush cars and people, landings boom by impulse, throws fly faster when light
- Story mode or free roam, pick a start zone, travel between zones any time (🗺 or M)
- Arena: a best-of-three duel against a rival fruit user, with any of the eight powers, cooldowns and a target lock
- People are jointed ragdolls: they tumble, can be cut or thrown mid-air, and get up again if they survive; heavy hits break buildings
- Missions for both characters, mobile touch controls and an automatic light preset for phones

## Controls
| | Keyboard and mouse | Touch |
|---|---|---|
| Move / run / jump | WASD, Shift, Space (tap = hop) | left joystick (edge = run), JUMP |
| Moves | 1 combo, 2 kicks, 3 dash strike, 4 slam (Surgeon: click with no DOMAIN = sword) | HIT, KICK, DASH, SLAM |
| Lock on a target | T or middle mouse | long-press the target |
| Roll | Q or Left Ctrl | double-tap the joystick |
| DOMAIN (hold = bigger) | R | DOMAIN |
| Cut | click | tap |
| Throw / Teleport / Spire / Extract | V / E / Z / C | buttons |
| Squeeze a heart / Ult | F / X | SQUEEZE / ULT |
| Switch power | Tab | ⇄ |
| Travel | M | 🗺 |
| Mouse | click locks the mouse to aim, Esc frees it | drag to look |

## VR controls
Open the VR link in the headset's browser, press Play and allow VR. Turn your left palm down, hold the rear trigger to charge, then release. The DOMAIN expands from your body. Charge up to 2.4 seconds for a 75 m radius. With left hand tracking, pinch and release in the same pose. Stay inside to use DOMAIN powers.

| | Left hand | Right hand |
|---|---|---|
| Stick | walk where you look (push all the way to run), click = ult | left / right = turn 30 degrees, up / down = move a grabbed piece away / closer, click = throw everything |
| Trigger | DOMAIN, palm down | swing the blade freely to cut inside the DOMAIN or strike within reach |
| Grip | point at floating debris and hold, reach forward or pull back to adjust distance, release to park it | grab what the sword points at, flick and let go to throw |
| Buttons | X Extract, palm-down trigger again to close DOMAIN, Y jump | A squeeze a stolen heart, B Teleport |


## Credits
See [THIRD_PARTY.md](THIRD_PARTY.md). Lower Manhattan building footprints and street paths come from [deck.gl-data](https://github.com/visgl/deck.gl-data) (MIT, Uber Technologies). Car and shop models are from Kenney.nl (CC0). Physics: Rapier (Apache-2.0). Rendering: three.js (MIT).

This repository holds the built game only; the source is private.

Copyright (c) 2026 Azmigunalp. All rights reserved, except the third-party parts listed in THIRD_PARTY.md, which keep their own licences. You may play the game at the links above; copying, modifying or redistributing its code or assets is not permitted.
