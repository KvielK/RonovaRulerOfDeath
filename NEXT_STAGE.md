# Stage 20 — UV, texture graphics and final integration

## Current preparation completed
- Inspected the three texture atlases uploaded by the user to the repository.
- Generated two additional 3D-detail texture sheets and enlarged them from 1254×1254 to native 2048×2048 PNG using nearest-neighbor resampling to preserve pixel-art edges.
- Prepared a 34-element atlas allocation: 16 hair/face-framing pieces and 18 bow/costume details.
- Saved `STAGE20_UV_ATLAS_MAP.json` and `STAGE20_TEXTURE_ATLAS_README.md` on this branch.
- Saved the two 2048 PNGs, manifest, README and ZIP pack in the ChatGPT Library at `/Ronova/Stage20/`.

## Baseline
Use `Ronova_Figura_Slim_Stage19.bbmodel`. It adds 34 dedicated 3D detail elements to the existing hair and costume while preserving the six Figura roots. Keep Stage 18 as the rollback candidate.

## Remaining work order
1. Add the two 2048 PNGs as embedded Blockbench textures in a new Stage 20 model.
2. Apply distinct, non-overlapping UV islands to every face of all 34 added objects using the Stage 20 allocation map. The map is a placement plan, not yet applied UV data.
3. Inspect the new geometry and UVs in Blockbench from front, 3/4, side, rear, top and underside.
4. Check hair locks for overlaps with the head and one another; inspect skirt seams and hem accents for intersections with the skirt foundation and tier pieces.
5. Preserve all six original Figura roots, UUIDs, origins, pivots and child membership.
6. Import/export with Figura plugin; resolve actual importer warnings.
7. Test idle, walk and Punch in Minecraft. Record screenshots/logs for front, 3/4, side and rear.
8. Correct only observed issues, rerun static checks, then create a final candidate and changelog.

## Static baseline after Stage 19
- 129 elements, including 34 added 3D details.
- 912/888 torso mesh and 640/608 skirt foundation mesh.
- Unique element UUIDs; all elements referenced by exactly one existing root.
- No missing outliner references, invalid cube bounds or out-of-range UV coordinates.
- Existing texture sources retained unchanged.

## Acceptance boundary
Stage 19 has passed static structural checks only. Stage 20 atlas preparation is complete, but texture embedding, UV application, Blockbench visual inspection, Figura import and in-game idle/walk/Punch tests remain. Do not call Stage 20 or the project final until those checks have actually been completed. If the runtime is unavailable, request the resulting screenshots/logs instead of claiming visual acceptance.
