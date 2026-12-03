---
name: bean-stickman-3d
description: "Thick-outlined cream-head, colorful capsule-torso stickman with expressive minimalist faces over lit 3D perspective environments. Use when creating or animating videos in the 2D Bean-Body Stickman in 3D World style (Three.js + HTML5 2D Canvas)."
license: MIT
metadata:
  renderer: "Three.js + HTML5 2D Canvas"
  caption_style: "1-2 word extra-bold white with thick black outline (lower third)"
---

# Style 01: 2D Bean-Body Stickman in 3D World

- **ID:** `bean_stickman_3d`
- **Global References:** `@RicksClips3000`, `Mixamo`/`Three.js` 2D-in-3D storytelling
- **Kit Stack:** `Three.js` + `postprocessing` (`BloomEffect`, `DepthOfFieldEffect`) + `n8ao` (`N8AOPostPass`) + `kits/common/textures_3d.js` + `kits/common/rig_2d.js`

## Visual, Lighting & Depth Rules
1. **Bean-Body Stickman Rig (`rig_2d.js`):**
   - Cream-white oval head (`width ≈ 1.1 × height`), thick dark outline (`4–5px`), warm cheek blush/shading, sketchy hair cap + role headgear.
   - Bright pill/capsule torso with collars, buttons, pockets, and name badges.
   - Thin black stick limbs (`7–9px` round caps), mitten hands, L-bent feet, **beat-synced expressions** (`^ ^` happy, half-lid skeptical, wide shocked, furrowed angry, blinks), **squash-and-stretch** on jumps/pops, and `swing()` follow-through.
2. **Shadows & Reflections:**
   - **3D Room:** `PCFSoftShadowMap` (`2048×2048`) + `N8AOPostPass` contact AO where walls, counters, and props meet the floor.
   - **Character Grounding:** `RIG2D.reflect()` soft vertical floor reflection (`14–18%` alpha) + `RIG2D.groundShadow()` contact AO + directional cast shadow.
3. **Rich Sunlight/Room-Lit Backgrounds (No Flat Blocks):**
   - Procedural `TEX3D` tiled floors, paneled walls, framed windows with glowing sky/Earth + `BloomEffect`, and warm/cool 3-point key + rim lights.
4. **Captions & SFX:**
   - 1–2 word extra-bold white (`Arial Black`, thick black outline) at `y ≈ 70–75%`. SFX: `pop`, `swish`, `whoosh`, `thud`, `impact`, `ding`.
