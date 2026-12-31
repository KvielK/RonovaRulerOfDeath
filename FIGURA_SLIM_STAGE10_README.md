# Ronova Figura Slim — Stage 10: silhouette fit

Stage 10 is a focused geometry refinement based on the user-confirmed canonical reference, `Ronovaref.png`. It improves how the skirt meets the lower torso and how the skirt falls at the sides, without adding decorative cube clutter.

## Geometry changes

- `RNV_Torso_HipShell`: reduced slightly from 6.6 × 3.2 × 3.9 to 6.3 × 3.05 × 3.8 model units and tucked to a centered pivot at the waistline. This keeps the inner hip volume behind the skirt and waist band instead of pushing into the garment side seam.
- `RNV_Skirt_Left` and `RNV_Skirt_Right`: side walls are narrowed from 0.55 to 0.48 units, re-anchored at the upper seam, and rotated outward by 2.5° in mirrored directions. The lower edge moves outward by about 0.34 units, creating a restrained A-line fall rather than a straight vertical box.
- UV rectangles on these three elements were proportionally resized around their original centers to preserve approximate texel density and keep the existing material placement.

No new cubes were added. The existing skirt tiers, red lining, waist band, and corset elements are unchanged.

## Compatibility and preservation

- Figura format 4.10.
- 74 cube elements; no elements added or removed.
- All original element UUIDs are preserved.
- All six original root Figura group UUIDs, pivots, child ordering, and group membership are preserved.
- Both embedded 2048×2048 textures are byte-for-byte unchanged.
- No animation data was introduced or changed. Punch and the existing Figura Slim movement setup remain external and untouched.

## Static validation

- JSON parses successfully after the edit.
- All cube dimensions remain positive.
- All face UV coordinates remain within the 2048×2048 texture bounds.
- Every face still points to one of the two existing texture slots.
- Both embedded texture payloads are identical to Stage 9.
- Only the three named geometry elements and their corresponding face UV rectangles were changed.

## Required visual review

This stage is statically validated, not yet visually approved in Blockbench. Open `Ronova_Figura_Slim_Stage10.bbmodel` with Figura Format active and inspect front, three-quarter, side, and rear views. In particular, check the side-wall flare against the front/back skirt tiers and confirm there is no seam gap or intersection during movement. Do not treat the geometric estimate as a substitute for an in-Blockbench preview.
