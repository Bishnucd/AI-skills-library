---
name: chalk-pavement-3d
description: "Powdery pastel chalk and rough charcoal outlines drawn on gritty asphalt/stone with 3D trompe-l'oeil pavement depth. Use when creating or animating videos in the Sidewalk Chalk & 3D Pavement Illusion style (image-generator chalk-on-asphalt art + HTML5 2D Canvas stroke/boil motion)."
license: MIT
metadata:
  renderer: "image-generator chalk-on-asphalt art + HTML5 2D Canvas stroke/boil motion"
  caption_style: "Chalk-style white/cream lettering with dark charcoal shadow"
---

# Style 08: Sidewalk Chalk & 3D Pavement Illusion

- **ID:** `chalk_pavement_3d`
- **Global References:** *Julian Beever* (anamorphic 3D pavement illusions), *David Zinn* (charcoal & pastel street creatures)
- **Kit Stack:** `image-generator` (chalk-on-asphalt art) + `roughjs` (sketchy chalk/charcoal strokes) + `kits/common/rig_2d.js`

## Visual, Lighting & Depth Rules
1. **Tactile Surface & Medium:**
   - Gritty **asphalt, concrete, or brick paver** ground with cracks, moss, and pebbles bleeding through powdery pastel chalk fills.
   - Rough **black charcoal outlines** (`2–4px`) with smudged pastel gradients.
2. **Shadows, Reflections & 3D Illusion:**
   - **Anamorphic Cast Shadows:** Strong directional sun shadows anchoring chalk creatures and rope bridges to real pavement cracks.
   - **Trompe-l'œil Depth:** Characters climbing out of brick holes or crossing chasm cracks with deep interior wall shading.
   - **Fluid Motion:** 12 fps organic chalk-boil + progressive stroke reveals + `RIG2D.squash` when creatures pop out.
3. **Captions & SFX:**
   - Bold chalk-textured cream lettering with dark charcoal shadow. SFX: `stroke` (`chalk`, `pencil`), `erase`, `pop`, `tock`, `thud`.
