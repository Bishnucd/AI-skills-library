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
- **Reference:** `@RicksClips3000` (3 screenshots provided)
- **Renderer:** Hybrid (`Three.js` 3D perspective environment + `HTML5 2D Canvas` character & caption overlay)

## Visual & Character Rules
1. **Head:**
   - Slightly wide cream-white oval (`width ≈ 1.1 × height`), thick dark outline (`4–5px`, `#141010`).
   - Subtle warm shading/blush near cheeks or lower edge.
   - Hand-drawn brown/black hair cap with sketchy ink highlight strokes, plus scene-specific headgear (helmets, caps, headbands, turbans).
2. **Facial Expressions:**
   - Minimalist, high-contrast ink strokes: happy `^ ^` arcs, skeptical half-lids, angry angled brows, bold `D` or `o` mouths.
3. **Torso ("Bean Body"):**
   - Rounded pill/capsule torso (NOT a single stick line) with thick dark outline (`4–5px`).
   - Filled with bright, saturated costume colors (e.g., `#f4c430` yellow, `#e87a24` orange, `#66c79a` mint green) + simple hand-drawn details (buttons, collars, name tags, sashes, belts).
4. **Limbs & Grounding:**
   - Thin black stick arms and legs (`7–9px` round-capped strokes), small round mitten hands, L-bent stick feet.
   - Soft dark oval drop shadow directly under the character's feet on the 3D ground plane.

## Environment & Lighting
- **3D Perspective Scenes (Three.js):** Strong perspective floors (checkered tiles, concrete cells, dirt paths), atmospheric fog/sky, and dramatic **volumetric-style light shafts** + **cast shadows** so the 2D stickman feels anchored in 3D space.

## Captions
- **1–2 word pop-in captions** centered in the lower third (`y ≈ 70–75%`).
- **Font:** Extra-bold white sans-serif (`Arial Black` / `Impact` / `Montserrat ExtraBold`, ~64–76px at 1080×1920) with a **thick solid black outline** (`12px` stroke) and subtle drop shadow.

## Recommended Sound Scenarios (`sound_library/sound.js`)
- **Character pop-ins / expression shifts:** `pop`, `swish`
- **Props / impacts / digging / doors:** `thud`, `impact`, `tock`
- **Scene transitions / reveals:** `whoosh`, `riser`, `ding`
- **Caption emphasis:** `tick` / `pop` (marked `{ minor: true }` under voiceover)
