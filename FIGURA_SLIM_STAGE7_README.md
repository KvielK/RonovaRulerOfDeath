# Ronova Figura Slim — Stage 7: silhouette and garment fit

This pass returns to the approved Ronova reference: pale layered hair with crimson accents, an open neckline, a shaped black corset, a fitted waist, a short tiered black-and-wine skirt, and dark legwear with an exposed upper-thigh transition.

## Visual and geometry changes

- The core torso is narrowed and the outer waist shell shortened, making room for a deliberately shaped upper torso, waist, and hip silhouette.
- Added a volumetric upper-torso shell and a separate hip shell. Their dimensions bridge the shoulders, narrowed waist, and wider skirt line instead of leaving one flat rectangular torso.
- Added paired, layered corset cup panels with independent geometry, UVs, and texture; the center neckline remains open rather than being covered by a high closed bib.
- Reworked the waist belt and skirt length. The skirt now has four independent front/back tier panels layered over the main skirt shell, following the reference's short, flared silhouette.
- Shortened the outer legwear layers to reveal the upper-thigh transition and added a separate garter band on each leg.
- Extended rear hair volumes toward the waist and added separate ribbon bow loops beside the existing hair ornaments.
- Kept the horn segments, fringe panels, hair-tail structure, cuffs, and remaining signature details.

## Texture architecture

- `Ronova_Main_Shell_2048.png`: a fresh 2048×2048 base-shell atlas for the 12 standard base cubes.
- `Ronova_3D_Details_2048.png`: a separate 2048×2048 atlas for every additional geometry element, including all 14 new pieces.
- The two atlases use separate texture IDs. No decorative element shares a UV region with the standard shell atlas.
- The atlas is reference-guided and uses the approved ivory/silver, pale-skin, black, deep-wine, crimson, and cool-silver palette.

## Compatibility and validation

- Figura model format 4.10; both texture atlases are 2048×2048.
- All six original Figura root-group UUIDs are unchanged.
- All Stage 6 element UUIDs are retained; 14 new elements have unique UUIDs and are attached to the existing Head, Body, RightLeg, or LeftLeg root groups.
- No root pivots or animation data were added or rewritten. The existing Figura/Punch movement setup remains external to this model.
- All 68 elements have positive dimensions; each element is referenced exactly once in the outliner.
- All standard base-cube faces reference texture 0; every additional cube face references texture 1.
- All 408 UV rectangles are within the 2048×2048 atlas bounds.

## Required Blockbench review

Open `Ronova_Figura_Slim_Stage7.bbmodel` with Figura Format active. Verify front, side, and rear silhouettes. Pay particular attention to the chest-to-waist transition, corset cup clearance, skirt tier intersections, thigh visibility, and long rear hair. Static data validation does not substitute for a rendered Blockbench inspection.
