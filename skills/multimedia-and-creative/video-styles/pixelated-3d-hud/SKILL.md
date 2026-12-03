---
name: pixelated-3d-hud
description: "Crisp 16-bit pixelated 3D objects with ordered dithering, top speed/counter HUD bar, marquee title plaque, and pixel particle bursts. Use when creating or animating videos in the Pixelated 3D & Retro-Tech HUD style (Low-res WebGL/Canvas (270x480) nearest-neighbor upscaled to 1080x1920)."
license: MIT
metadata:
  renderer: "Low-res WebGL/Canvas (270x480) nearest-neighbor upscaled to 1080x1920"
  caption_style: "Beveled pixel marquee plaques, hanging red sub-banners, and live digital HUD counters"
---

# Style 02: Pixelated 3D & Retro-Tech HUD

- **ID:** `pixelated_3d_hud`
- **Global References:** `@ENGINEEREDWITHIN1`, Square Enix *HD-2D* (*Octopath Traveler*, *Triangle Strategy*)
- **Kit Stack:** Low-res `270×480` WebGL/Canvas (`imageSmoothingEnabled = false`) + `4×4` Bayer ordered dithering + `4×` nearest-neighbor upscale to `1080×1920`

## Visual, Lighting & Depth Rules
1. **HD-2D Pixelated 3D Shading:**
   - Render 3D objects/scenes at `270×480` with **ordered Bayer dithering** for curved metal, plastic, and skin gradients—never smooth muddied gradients on pixel edges.
   - Crisp `1px` dark pixel outlines on foreground subjects and mechanical parts.
2. **Shadows & Reflections:**
   - **Dithered Cast Shadows:** Crisp pixel-aligned cast shadows onto textured wood/tile/metal walls behind the subject.
   - **Metallic & Floor Reflections:** Bright `1–2px` white/gold specular streaks on steel bits, brass plates, and wet/polished pixel floors.
3. **Signature Top HUD & Marquee:**
   - Top bar: `REAL SPEED` bevel pill + segmented pixel progress gauge + live cyan/dark LCD counter (`RPM`, `STROKES`, `YEAR`).
   - Cream marquee plaque with hazard/barber-stripe borders, crimson accent word, and hanging red sub-banner.
4. **Fluid Mechanical Motion & Particles:**
   - High-speed vibration/rotation with **2×2 pixel sparks**, dust, or droplet bursts, plus `RIG2D.swing()` on hanging banners.
5. **Captions & SFX:**
   - Crisp monospace/pixel uppercase in beveled plaques. SFX: `count`, `tick`, `blip`, `text`, `buzz`, `roller`, `sparkle`, `powerup`.
