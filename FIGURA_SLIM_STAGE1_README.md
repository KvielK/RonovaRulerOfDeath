# Ronova Figura Slim — Stage 1

This is an additive first geometry pass built from the preserved Figura Slim base.

## Files
- `Alice_Ronova.bbmodel` — untouched original Bedrock source.
- `Ronova_Figura_Slim.bbmodel` — preserved technical Figura-format base.
- `Ronova_Figura_Slim_Stage1.bbmodel` — Stage 1 geometry additions.

## Stage 1 additions
- Three connected rear-hair sections and four side-lock sections for added hair volume.
- A raised collar and front waist band.
- Separate front, back, and side skirt panels for a layered silhouette.
- Wrist cuffs attached to the existing right and left arm groups.
- The original embedded 2048×2048 texture is reused; the texture atlas is not replaced or repacked.

## Rig and animation compatibility
- The six standard root groups remain named `Head`, `Body`, `RightArm`, `LeftArm`, `RightLeg`, and `LeftLeg`.
- Their original pivots are unchanged.
- New hair geometry is parented to `Head`; outfit geometry to `Body`; cuffs to the existing arm groups.
- No custom animation clips, vanilla-animation overrides, or physics are added. This is intended to leave the default Slim player movement in control.

## Status
This is a geometry/blockout pass, not final polish. Open it in Blockbench with the Figura Format plugin enabled and inspect front, side, and back views for intersections and silhouette. Keep the preserved base branch as the clean fallback.
