---
name: shadow-puppet-theatre
description: "Backlit flickering oil-lamp cloth screen with dark cut-work silhouettes, colored acetate gels, pivot pins, and control rods. Use when creating or animating videos in the Shadow Puppet Theatre (Backlit Cut-Work) style (HTML5 2D Canvas (procedural silhouettes, gels, cloth weave, rods))."
license: MIT
metadata:
  renderer: "HTML5 2D Canvas (procedural silhouettes, gels, cloth weave, rods)"
  caption_style: "IM Fell English hook title + cream/amber highlighted captions below stage"
---

# Style 11: Shadow Puppet Theatre (Backlit Cut-Work)

- **ID:** `shadow_puppet_theatre`
- **Global References:** Traditional Javanese/Balinese *Wayang Kulit*, `Grow With AST` (`kits/shadow-puppet-kit`)
- **Kit Stack:** Full `kits/shadow-puppet-kit/` (`ref.js`, `harness.js`, `sound.js`, `vertical.js`, `player.js`, `render.mjs`)

## Visual, Lighting & Depth Rules (Full Kit Standard)
1. **Backlit Cloth & Lamp Pipeline (`ref.js`):**
   - Flickering **oil-lamp radial gradient** (`lamp()`) + baked **linen cloth `weave()`** (`multiply`) + **half-res `screen` light diffusion** + **12 fps film grain** + dark vignette.
   - Top lace **`valance()`** and bottom filigree **`ground()`** grass/ferns + soft near-lamp **`nearFern()`**.
2. **Cut-Work Silhouettes & Colored Gels:**
   - Deep ink puppets (`rgb(20,8,4)`) with **`cut()` punched holes (`destination-out`)**, **`tear()` flourishes**, and **`pin()` pivot rivets**.
   - **Colored Acetate Gels** (`multiply` layer: `RED`, `GOLD`, `SKY`) shining through punched holes.
   - **Proximity Depth:** Puppets held away from the cloth use Gaussian `blur()` + reduced alpha; **control rods** extend down out of frame.
3. **Spring Physics & Audio Lead:**
   - Use `H.ease.back`, damped `swing()` on hanging cards/heads, and `LEAD = 0.1s` visual anticipation.
4. **Captions & SFX:**
   - `IM Fell English` hook title + cream/amber highlighted captions below stage. SFX: `tock`, `paper`, `stamp`, `thud`, `stroke`, `typing`, `whoosh` + bronze gamelan/gong `tone` hits.
