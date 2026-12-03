---
name: roblox-3d
description: "Blocky R6/R15 3D avatars with 2D decal/emissive faces in vibrant 3D worlds with overhead counters and bold 1-word captions. Use when creating or animating videos in the Roblox 3D Storytelling style (Three.js (WebGL) + HTML5 2D Canvas overlay)."
license: MIT
metadata:
  renderer: "Three.js (WebGL) + HTML5 2D Canvas overlay"
  caption_style: "1-word extra-bold yellow/white with thick black outline (lower third)"
---

# Style 03: Roblox 3D Storytelling

- **ID:** `roblox_3d`
- **Reference:** 4 Roblox 3D Shorts screenshots (Festival Street, School Hallway, Fantasy Academy, Medieval Village)
- **Renderer:** `Three.js` (WebGL 3D scene) + `HTML5 2D Canvas` (for 2D decal faces, overhead counters, and pop-in captions)

## Visual & Character Rules
1. **Blocky R6/R15 Character Rig:**
   - Rounded-cylinder/beveled-box head, rectangular blocky torso, blocky arms, and blocky legs.
   - **2D Decal Faces (`CanvasTexture`):** Generate a `512×512` `THREE.CanvasTexture` mapped onto the front of the head (never bare 3D spheres) with crisp cartoon/anime eyebrows, eye catchlights, blush, and dynamic story-matched expressions (or **glowing emissive eyes** for supernatural beats).
   - **Outfits & Props:** Brightly colored tunics, hoodies, blazers with emblems, hats, hair meshes, and oversized props.
2. **Environment & Lighting:**
   - Clean, vibrant 3D worlds (medieval timber-framed houses, school hallways with lockers, festival streets with glowing string lanterns, cobblestone plazas).
   - Bright directional sunlight or warm night-lantern point lights with subtle floor specular reflections.
   - Optional floating **overhead numbers/counters** above characters.

## Captions & Typography
- **1-word centered pop-in captions** at `y ≈ 68–72%`.
- **Font:** Extra-bold sans-serif (`Arial Black` / `Montserrat ExtraBold`) in **bright yellow (`#ffd11a`) or pure white (`#ffffff`)** with a **thick black outline** (`10–12px`) and drop shadow.

## Recommended Sound Scenarios (`sound_library/sound.js`)
- **Character pops, jumps & movement:** `pop`, `jump`, `thud`, `whoosh`
- **Magic / glowing eyes / celebrations:** `sparkle`, `ding`, `powerup`
- **Overhead counters & UI:** `count`, `tick`, `select`
