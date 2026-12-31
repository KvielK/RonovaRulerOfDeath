# Ronova Figura Slim — Stage 8: reference accents and legwear

Stage 8 adds a small set of recognizable finishing pieces from the approved Ronova reference without expanding the geometry indiscriminately.

## Visual changes

- Four individually placed silver chain links create a short curved drape along the left waist/skirt attachment.
- A deep-crimson underlayer is added behind the front and rear skirt hem. It peeks below the black outer tiers as a lining accent.
- The separate 3D-detail atlas is repainted and repacked at 2048×2048. Existing hair, horns, corset, skirt, cuff, garter, and bow elements keep their dedicated face UVs.
- Boot/stocking texture panels receive silver cross motifs, restrained red bands, dark leather grain, and seam highlights.
- Main-shell atlas remains independent at 2048×2048.

## Model and compatibility

- 74 cube elements: 12 standard shell cubes and 62 additional 3D elements.
- Six original Figura root group UUIDs remain unchanged.
- All Stage 7 element UUIDs are preserved; six purposeful chain/lining cubes are appended to the existing Body group.
- The four chain links and two skirt lining parts have individual UVs in texture 1.
- Every base face uses texture 0; every additional face uses texture 1.
- No animation clips or root pivots were changed. Existing Figura/Punch movement remains external.

## Verification still required

Open `Ronova_Figura_Slim_Stage8.bbmodel` in Blockbench with Figura Format enabled. Inspect front, side, and rear, including the chain curve, skirt lining visibility, boot cross placement, and clearance through movement. Static UV and outliner validation does not replace visual verification.


## Canonical reference source correction

The principal reference is the exact repository image `Ronovaref.png` (the user confirmed its name on 2026-12-31). Earlier work incorrectly treated another generated artwork as the primary reference. For subsequent art passes, use the character views and texture layout in `Ronovaref.png` as the source of truth. Do not invent details that cannot be verified from the compact sheet; request a closer crop at a sensible milestone if necessary.
