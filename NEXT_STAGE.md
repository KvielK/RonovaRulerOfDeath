# Stage 20 — UV, texture graphics and final integration

## Baseline
Use `Ronova_Figura_Slim_Stage19.bbmodel`. It adds 34 dedicated 3D detail elements to the existing hair and costume while preserving the six Figura roots. Keep Stage 18 as the rollback candidate.

## Work order
1. Inspect the new geometry in Blockbench from front, 3/4, side, rear, top and underside.
2. Check hair locks for overlaps with the head and one another; inspect skirt seams and hem accents for intersections with the skirt foundation and tier pieces.
3. Build a deliberate UV allocation for the added details. Avoid accidental overlap; intentional shared UVs must be documented.
4. Paint/refine native 2048×2048 graphics against the canonical `Ronovarefbest.png`: pale lavender/white hair accents; dark black/red dress materials; restrained red trim and silver/cross accents. Do not introduce unrelated colors or generic decorative clutter.
5. Inspect the complete texture atlas at native resolution and on the model. Preserve all previous texture sources as rollback.
6. Confirm six original Figura roots, UUIDs, origins, pivots and child membership.
7. Import/export with Figura plugin; resolve actual importer warnings.
8. Test idle, walk and Punch in Minecraft. Record screenshots/logs for front, 3/4, side and rear.
9. Correct only observed issues, rerun static checks, then create a final candidate and changelog.

## Static baseline after Stage 19
- 129 elements, including 34 added 3D details.
- 912/888 torso mesh and 640/608 skirt foundation mesh.
- Unique element UUIDs; all elements referenced by exactly one existing root.
- No missing outliner references, invalid cube bounds or out-of-range UV coordinates.
- Existing texture sources retained unchanged.

## Acceptance boundary
Stage 19 has passed static structural checks only. Do not call Stage 20 or the project final until the target Blockbench Figura import and in-game idle/walk/Punch tests have actually been completed. If the runtime is unavailable, request the resulting screenshots/logs instead of claiming visual acceptance.
