---
name: editorial-ink-graphic
description: "Crisp ink-outlined characters with hatch textures, coral-peach skin tones, soft-focus painterly backdrops, and bold yellow captions. Use when creating or animating videos in the Editorial Ink-Line Graphic Novel (Zelda Indie 2D) style (image-generator editorial 2D keyframes + HTML5 2D Canvas 2.5D motion)."
license: MIT
metadata:
  renderer: "image-generator editorial 2D keyframes + HTML5 2D Canvas 2.5D motion"
  caption_style: "2-3 word bold golden-yellow with black outline (lower area)"
---

# Style 06: Editorial Ink-Line Graphic Novel (Zelda Indie 2D)

- **ID:** `editorial_ink_graphic`
- **Global References:** *Hollow Knight* / *Cuphead* ink craft, European *Ligne Claire* & indie graphic-novel animation
- **Kit Stack:** `image-generator` (ink-line editorial keyframes) + `roughjs` (procedural sketchy ink overlays) + `kits/common/rig_2d.js`

## Visual, Lighting & Depth Rules
1. **Linework & Palette:**
   - Variable-weight **black ink outlines** (`2–4px`) with hand-drawn **cross-hatch/dash textures** on knitwear, hair, and stubble.
   - Signature **coral-rose / warm peach skin tones** with deeper coral nose/cheek blush and bold editorial flat/cel colors.
2. **Shadows, Reflections & Depth:**
   - Crisp **cel-shaded shadow planes** under chins, collars, and arms + `RIG2D.groundShadow()`.
   - Softly **blurred painterly backgrounds** (bridges, palaces, oceans) with golden-hour rim light and glass/water specular glints.
   - **Fluid Motion:** 2.5D parallax drift, gentle `swing()` sway, and floating shard/dust particles.
3. **Captions & SFX:**
   - 2–3 word bold golden-yellow (`#f5c518`) with thick black outline (`y ≈ 82–88%`). SFX: `stroke` (`pen`/`brush`), `paper`, `slap`, `whoosh`, `impact`, `riser`.
