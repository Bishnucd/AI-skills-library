---
name: lego-brickfilm-3d
description: "Glossy ABS-plastic minifigures with C-clamp hands, printed face decals, brick-built worlds, and macro shallow-DOF bokeh. Use when creating or animating videos in the LEGO Brickfilm & Toy-Scale 3D style (Three.js ABS-plastic 3D or image-generator LEGO keyframes + 15fps stepped motion)."
license: MIT
metadata:
  renderer: "Three.js ABS-plastic 3D or image-generator LEGO keyframes + 15fps stepped motion"
  caption_style: "Clean bold white/yellow sans-serif with black outline at bottom"
---

# Style 12: LEGO Brickfilm & Toy-Scale 3D

- **ID:** `lego_brickfilm_3d`
- **Reference:** 4 LEGO 3D Brickfilm screenshots (Forest Jump, Skeleton March, Glowing Core Minifig, Lab Minifig)
- **Renderer:** `Three.js` (glossy ABS-plastic PBR materials, stud-top minifigures, macro DOF) or `image-generator` LEGO-style keyframes + `HTML5 2D Canvas` 15 fps stepped brickfilm motion

## Visual & Toy-Scale Rules
1. **Minifigure & Brick Geometry:**
   - Cylindrical head with top stud, tapered trapezoidal torso, curved arms with **C-clamp hands**, and hinged block legs.
   - Molded glossy hairpieces and **printed 2D face decals (`512×512` `THREE.CanvasTexture`)** mapped onto the cylindrical head (never bare 3D spheres), featuring bold eyebrows, white-dot eye catchlights, and dynamic story-matched expressions.
   - Brick-built props, studded ground plates, and plastic foliage.
2. **Material & Macro Cinematography:**
   - **Glossy ABS plastic sheen** with crisp specular highlights.
   - **Macro / tilt-shift shallow depth-of-field** with strong background bokeh circles so the world feels genuinely miniature.
   - **Motion Cadence:** Optional **12–15 fps stepped stop-motion** feel for authentic brickfilm charm.

## Captions & Typography
- Clean bold white or yellow sans-serif with crisp black outline at the bottom edge.

## Recommended Sound Scenarios (`sound_library/sound.js`)
- **Plastic brick snaps & footsteps:** `click`, `tock`, `pop`
- **Action, falls & crashes:** `thud`, `impact`, `whoosh`
- **Glowing / sci-fi accents:** `sparkle`, `ding`, `blip`
