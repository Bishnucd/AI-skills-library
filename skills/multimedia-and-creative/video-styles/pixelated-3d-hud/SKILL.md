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
- **Reference:** `@ENGINEEREDWITHIN1` (4 screenshots provided: Drill, Toothbrush, Controller, Hair Clipper)
- **Renderer:** `Three.js` (rendered to low-res `270×480` WebGL target) or low-res `HTML5 2D Canvas` (`imageSmoothingEnabled = false`) with ordered Bayer dithering + crisp `4×` nearest-neighbor upscale to `1080×1920`.

## Visual & Shading Rules
1. **Pixelated 3D Shading:**
   - Render 3D objects/scenes at low internal resolution (`~270×480`) and upscale with `imageSmoothingEnabled = false` for razor-sharp square pixels.
   - Use **ordered dithering** (checkerboard/Bayer pixel patterns) for gradients, shadows, and curved cylindrical shading (tools, skin, metal).
   - Crisp `1px` dark pixel outlines around foreground subjects and props.
2. **Signature Top HUD Bar:**
   - **Left Pill:** Status/speed tag (e.g., `REAL SPEED`) in a beveled pixel box (red/gold/white).
   - **Center Gauge:** Segmented pixel progress meter, dial, or row of blocks tracking story/action progress.
   - **Right Counter:** Live numeric readout in a dark or mint-cyan LCD pixel box (`RPM`, `COUNT`, `YEAR`, etc.).
3. **Signature Title Marquee & Sub-Banner:**
   - Cream-white pixel signboard with **hazard-stripe, barber-stripe, or marquee-bulb** side borders.
   - Bold dark pixel/slab headline with a **crimson/orange-red highlight word** (e.g., `THE CURSED [MARK]`).
   - Hanging **crimson sub-banner** directly beneath the main plaque.
4. **Particles & Motion:**
   - Single-pixel & 2×2-pixel flying sparks, dust, droplets, or debris bursts.

## Captions & Typography
- **Font:** Crisp pixel-art or bold retro slab-serif/monospace (`"Courier New"`, bitmap-style uppercase) inside beveled pixel banners or clean dark-outlined pop-ins.

## Recommended Sound Scenarios (`sound_library/sound.js`)
- **Live counters & HUD gauges:** `count`, `tick`, `blip`, `select`
- **Title marquee / sub-banner:** `text`, `typing`, `crtOn`
- **Mechanical action / sparks / reveals:** `buzz`, `roller`, `sparkle`, `powerup`, `impact`
