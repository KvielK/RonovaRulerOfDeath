# Ronova Figura Slim — Stage 22 work order

## Current checkpoint
Stage 21 is the latest direct-delivery candidate. It is based on the user's uploaded Stage 19 model and the completed Stage 20 texture integration.

Stage 21 corrections:
- Rebuilt UV rectangles on all six faces of the 34 added cubes (204 faces), using each face's real geometric aspect ratio.
- Corrected the five right layered hair locks so they mirror the left locks on the front hair plane.
- Preserved the six Figura root groups, UUIDs, hierarchy, all 129 elements, both mesh objects and all six embedded textures.
- Static checks passed; see `STAGE21_AUDIT_RU.md`.

## Next work order
1. Inspect full geometry from front, 3/4, side, rear, top and underside; use the canonical `Ronovarefbest.png` as the silhouette/style reference.
2. Review torso mesh and upper-body clothing as one coherent shape. Improve smooth transitions and layered garment fit without sexualization or exaggerated proportions.
3. Review skirt foundation and outer tiers for volume, hem continuity, intersections and balanced front/back silhouette.
4. Review hair volume, front bangs, side locks and rear hair continuity; remove accidental gaps, crossings and duplicate-looking strips.
5. Check sleeve/cuff, boot/sole and costume ornaments for floating pieces, clipping and symmetry.
6. Preserve the six original Figura roots, UUIDs, origins, pivots and child membership. Do not replace or rename the existing base elements.
7. Rebuild UV islands only where visual review shows a real issue. Do not make unverified atlas claims.
8. Run static checks, then request/perform Blockbench visual inspection and Figura import/export. Test idle, walk and Punch in Minecraft when the runtime is available.
9. Deliver only a coherent full candidate, with a consolidated audit of actual changes and checks.

## Acceptance boundary
Stage 21 is a statically validated model candidate, not yet visually accepted. Blockbench import, Figura export and in-game animation/Punch tests remain unverified. Do not mark the project final until those checks are performed.
