---
name: lineless-flat-vector
description: "Clean lineless vector shapes with flat colors, soft cel-shaded shadows, hazy distant cityscapes, and smooth 2.5D motion. Use when creating or animating videos in the Lineless Flat Vector Illustration style (HTML5 2D Canvas / SVG vector or image-generator lineless vector + 2.5D parallax)."
license: MIT
metadata:
  renderer: "HTML5 2D Canvas / SVG vector or image-generator lineless vector + 2.5D parallax"
  caption_style: "Clean modern rounded sans-serif at bottom"
---

# Style 10: Lineless Flat Vector Illustration

- **ID:** `lineless_flat_vector`
- **Global References:** *Kurzgesagt – In a Nutshell* (layered flat-vector depth, atmospheric glow, glossy highlights)
- **Kit Stack:** `HTML5 2D Canvas` / `SVG` + `kits/common/rig_2d.js` (`swing`, `squash`, `groundShadow`, `reflect`)

## Visual, Lighting & Depth Rules
1. **Lineless Layered Geometry:**
   - Zero heavy black outlines—forms are separated by rich color contrast, **multi-stop sunlight gradients**, and crisp **cel-shaded shadow planes** on limbs, collars, and canopies.
2. **Shadows, Reflections & Kurzgesagt Depth:**
   - **Multi-Layer Drop Shadows:** Soft shadows separating foreground, midground, and hazy desaturated cityscapes.
   - **Water & Gloss Reflections:** Reflective ponds/rivers (`RIG2D.reflect()` + animated ripple lines) and glossy vector highlights on glass/metal.
   - **Fluid Bouncy Motion:** `H.ease.back` overshoot, `RIG2D.squash()` on steps/pops, swaying trees, and drifting birds/leaves.
3. **Captions & SFX:**
   - Clean modern rounded sans-serif (`Inter` / `Nunito`) in a dark translucent pill at bottom. SFX: `whoosh`, `swish`, `pop`, `ding`, `success`, `sparkle`.
