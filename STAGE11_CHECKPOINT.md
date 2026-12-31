# Stage 11 — independent geometry and UV checkpoint

- Canonical input: `Ronovarefbest.png` only.
- Removed six unsupported horn elements and four separate upper-bodice cup elements.
- Preserved six original root Figura groups, group UUIDs, pivots and external movement structure.
- Refit sleeve shells by overlapping the torso shell at the shoulder seam.
- Rebuilt all remaining UV faces from scratch into two independent 2048×2048 atlases.
- Main atlas covers skin, face, body and clothing. Detail atlas covers hair, bow, chains, skirt tiers and small clothing details.
- Padding is included between islands; UVs are non-overlapping and use two texture slots.
- No embedded animations were added or changed. Punch and base Figura movement remain external.

Technical checkpoint only. It still requires visual inspection in Blockbench before being marked visually approved.

## Latest verified state
- Latest model file: `Ronova_Figura_Slim_Stage11.bbmodel`.
- Latest standalone atlases: `Ronova_Main_Shell_2048_Stage11.png` and `Ronova_Details_2048_Stage11.png`; each PNG is 2048×2048, texture metadata in the model is 2048×2048 / UV 2048×2048.
- Model has 64 cubes and six original root groups. Remaining element UUIDs are inherited from Stage 10; six root UUIDs and pivots match the original.
- 384 faces assigned: 198 to main atlas, 186 to details atlas. Static rectangle intersection test: 0 overlapping UV pairs; bounds test: 0 invalid UVs; assignment test: 0 missing face textures; geometry test: 0 invalid cube dimensions.
- Two atlas images use palette-indexed PNG with alpha and are embedded in the `.bbmodel` as data URIs. Standalone PNGs are retained for inspection/editing.
- This is still a technical checkpoint. No genuine Blockbench visual/in-game review has yet been performed. Front/back/side/three-quarter inspection and export testing remain mandatory.

## New-reference Magnific material study
- Generated `reference_materials/Ronova_Texture_Sheet_Reconstruction_1k.jpg` from a direct crop of `Ronovarefbest.png`'s left texture/material panel.
- The 1K result retained the original arrangement and recognizable hair, face, black/burgundy clothing, metal chain and silver accents. It is a useful material reference, NOT a production texture atlas and NOT a replacement for the two independent 2048 UV atlases.
- The previous rejected Magnific experiments remain excluded; this material study is based only on the new canonical reference.


## Latest quality pass
- Current file has 68 cube elements and six original root groups.
- Torso profile: six overlapping sections, widths 5.4 / 5.0 / 4.4 / 3.4 / 3.5 / 4.7 units from upper torso to hips. This creates a clearer hourglass taper; bodice front panels and belt have been narrowed to match.
- Four experimental side-blend pieces were removed because they created unwanted flared protrusions in the front blockout projection.
- Chain-link UVs are isolated in a reserved hardware region (x 1536–2000, y 1536–1622) of the details atlas; they are not packed into the skirt UV region.
- The production 2048×2048 main and detail textures remain embedded in the `.bbmodel` and saved separately.
- A faithful 1K texture-sheet study derived from `Ronovarefbest.png` is stored in `reference_materials/` as a source for exact visual motifs only. It is not used as a substitute for the 2048 atlases.