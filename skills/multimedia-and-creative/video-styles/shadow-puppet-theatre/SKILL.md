---
name: shadow-puppet-theatre
description: "Backlit flickering oil-lamp cloth screen with dark cut-work silhouettes, colored acetate gels, pivot pins, and control rods. Use when creating or animating videos in the Shadow Puppet Theatre (Backlit Cut-Work) style (HTML5 2D Canvas (procedural silhouettes, gels, cloth weave, rods))."
license: MIT
metadata:
  renderer: "HTML5 2D Canvas (procedural silhouettes, gels, cloth weave, rods)"
  caption_style: "IM Fell English hook title + cream/amber highlighted captions below stage"
---

# Style 11: Shadow Puppet Theatre (Backlit Cut-Work Silhouettes)

- **ID:** `shadow_puppet_theatre`
- **Reference:** `Shadow-Puppet-Kit.zip` (`Grow With AST` backlit cloth theatre)
- **Renderer:** `HTML5 2D Canvas` (pure procedural silhouettes, punched cut-work via `destination-out`, colored gels via `multiply`, oil lamp flicker, cloth weave, and rod/pin rigs)

## Visual & Stage Rules
1. **Lighting & Cloth Screen:**
   - Warm flickering **backlit oil lamp** radial gradient (`#ffe8a8` → `#ffc868` → `#ee842e` → `#541809`) with subtle organic noise flicker.
   - Woven cloth texture overlay + soft light diffusion + 12 fps film grain + deep vignette.
   - Top **lace valance** and bottom **filigree grass/fern** stage border.
2. **Puppets & Cut-Work:**
   - Deep ink-black silhouettes (`rgb(20,8,4)`) with **punched cut-out holes/slits** (`destination-out`) for eyes, patterns, and lettering.
   - **Colored Acetate Gels** (`multiply` layer) behind punched holes: `RED` (`rgb(240,60,46)`), `GOLD` (`rgb(255,214,96)`), `SKY` (`rgb(140,200,230)`).
   - **Articulated Pivot Pins & Control Rods** running down out of frame; off-screen depth simulated with soft Gaussian blur (`filter: blur(...)`).
3. **9:16 Reel Layout:**
   - Top dark hide surround with **Hook Title** (`IM Fell English`), centered `1080×608` 16:9 stage, and bottom **amber-highlighted captions**.

## Captions & Typography
- **Stage Titles/Stamps:** `IM Fell English` & `Libre Baskerville` cut-out lettering on hanging cards, tags, and red-gel stamps.
- **9:16 Captions:** Bold cream (`#fff4e2`) & amber (`#ffb347`) highlighted phrases with dark outline below the stage.

## Recommended Sound Scenarios (`sound_library/sound.js`)
- **Puppet rods & hide:** `tock` (wooden rod taps), `paper` (hide rustle), `stroke` (`brush`)
- **Scene changes & impacts:** `stamp`, `thud`, `whoosh`, plus synthesized bronze gamelan/gong `tone` hits
- **Text & counters:** `typing`, `tick`
