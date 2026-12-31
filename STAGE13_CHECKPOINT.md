# Stage 13 — continuous skirt foundation

## Geometry
- Added `RNV_Skirt_Foundation_Mesh` under the original `Body` root.
- 20 profile rings × 32 circumferential segments = **640 shared vertices and 608 quad faces**.
- Smooth-shaded skirt volume tapers beneath the waist and gently flares toward the hem, with restrained pleat variation.
- It is a continuous base layer. Existing skirt front/back pieces, side panels, pleats, tiers, lining, hem bands, chain and silver accents are retained.

## Texture and UV
- Added `Ronova_Skirt_Foundation_2048_Stage13.png`, a fourth independent **2048×2048** indexed pixel-art PNG.
- Dedicated UV region: x=128–1920, y=220–1920. The mesh uses texture slot 3.
- Dark charcoal folds transition to muted burgundy lining near the lower hem.
- The existing three 2048×2048 maps remain untouched and byte-identical to Stage12.
- Chain hardware remains mapped to its original detail atlas region.

## Compatibility and static checks
- Six original Figura root group UUIDs and origins preserved.
- Original arm and leg pivots preserved.
- No embedded animation data added, removed or modified; external movement and Punch setup are not edited.
- 640 vertices and 608 quads.
- Face normals: 608 outward, 0 inward, 0 degenerate.
- New faces: 0 missing UV assignments, 0 out-of-bounds UVs, 0 invalid texture slots.
- Total model elements: 95.

## Not yet verified
This checkpoint has not been opened in a genuine Blockbench Figura renderer, exported by Figura, or tested in Minecraft. Skirt occlusion, z-fighting, mesh import/export, idle/walk/Punch remain unverified. It is not marked visually final.