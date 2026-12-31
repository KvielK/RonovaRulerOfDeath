# Ronova Figura Slim — Stage 9 Reference Lock

Stage 9 takes the exact user's canonical reference source, `Ronovaref.png`, as the authority and reconnects the standard shell to the high-resolution source texture stored in `Alice_Ronova.bbmodel`.

## What changed

- Restored the original high-resolution `Ronova_HD_2048.png` source atlas as the base-shell texture, retaining it as an embedded 2048×2048 PNG.
- Restored the exact original UV coordinates from `Alice_Ronova.bbmodel` for all 12 standard Figura Slim cubes, matched by element name.
- Renamed the main atlas consistently to `Ronova_Main_Shell_2048.png`.
- Kept the independent `Ronova_3D_Details_2048.png` atlas and its 3D-detail UV mapping unchanged.
- Kept all Stage 8 geometry, UUIDs, root groups, and outliner membership unchanged.

## Why this is a reference-lock pass

`Ronovaref.png` is the user-confirmed canonical reference sheet (304×96 preview). The repo also contains the source `Alice_Ronova.bbmodel` with its full 2048×2048 atlas and exact base-cube UV mapping. This stage restores that high-resolution source relationship rather than inventing a new base texture layout from scratch.

This is an alignment checkpoint, not yet a final texture repaint. Later texture improvement should preserve the reference's actual material placement and silhouette, rather than replacing them with generic patterns.

## Validation

- Figura format 4.10.
- 74 cube elements.
- 2 separate embedded 2048×2048 textures.
- All 72 faces of the 12 base cubes use texture 0 and their exact original UV rectangles.
- All 372 faces of the 62 add-on cubes continue to use texture 1.
- Every UV coordinate remains within 0–2048.
- No geometry, UUID, root-group pivot, or animation data was edited in this pass.
- The model's JSON parses after save.

## Required Blockbench review

Open `Ronova_Figura_Slim_Stage9.bbmodel` in Blockbench with Figura Format active. Compare the base hair, face and outfit panels against `Ronovaref.png`, then inspect the 3D overlays. The stage is statically validated; rendered inspection is still required.
