# Ronova Figura — Stage 9 handoff

## Current saved state
- Repository: https://github.com/KvielK/RonovaRulerOfDeath
- Active branch: `ronova-figura-stage9-reference-lock`
- Stage 9 model: `Ronova_Figura_Slim_Stage9.bbmodel`
- Main atlas: `Ronova_Main_Shell_2048.png`
- Separate add-on atlas: `Ronova_3D_Details_2048.png`
- Canonical reference: `Ronovaref.png` at the repository root.
- Previous milestone Stage 8 remains on `ronova-figura-stage8`.

## Canonical reference is non-negotiable
The user confirmed on 2026-12-31 that `Ronovaref.png` is the correct main reference. It is a 304×96 combined preview sheet. Use it as the primary design target; do not substitute other generated images or generic gothic interpretations.

The repository also contains `Alice_Ronova.bbmodel`, the original Bedrock base model with 12 standard cubes and its full-resolution 2048×2048 atlas. Stage 9 reconnects the base shell to that original atlas and restores the exact original UV coordinates for each of the 12 base cubes, matched by name. This is a source alignment step, not the final improved repaint.

## Character design requirements
- The character is female and must read as a feminine, volumetric stylized Minecraft Figura Slim avatar.
- Do not flatten the torso or rely on a pile of identical rectangular cubes.
- Clothing must sit correctly on the figure and follow its contours, with believable overlap and no floating or intersecting plates.
- The outfit must remain open and characterful as shown in the canonical reference. Do not turn it into a nun-like high-neck robe.
- Reproduce the actual hair, horns, accessories, palette, silhouette and clothing proportions from `Ronovaref.png`; don't invent details when the preview is too small to support them.
- Use purposeful geometry; element count is not a quality target.

## Stage 9 technical state
- Figura format 4.10.
- 74 cube elements: 12 standard shell cubes and 62 additional geometry elements.
- Both textures are separate, embedded and 2048×2048.
- The 12 standard cube faces use texture 0 and the original base UV coordinates from `Alice_Ronova.bbmodel`.
- The 62 add-on cube faces use texture 1; the separate add-on texture and UV layout are retained from Stage 8.
- Stage 9 makes no geometry changes relative to Stage 8.
- All six original root Figura group UUIDs and pivots remain unchanged.
- All original element UUIDs are preserved.
- Static checks pass: JSON parses, all UVs are within 0–2048, all face texture indices are valid, positive cube dimensions, every element appears exactly once in outliner.
- Stage 9 has not yet been visually approved in Blockbench.

## Compatibility
- Do not rename or replace the six root Figura groups.
- Do not modify the existing Figura Slim / Punch movement setup. The project itself has no embedded animation clips; movement is handled externally.
- Keep any new head/body/arm/leg geometry parented to the correct existing root.

## Next work
1. Open Stage 9 in Blockbench with Figura Format active and inspect front, side, and rear against `Ronovaref.png`.
2. Check the recovered original shell UV mapping looks correct with the narrowed/reshaped base geometry.
3. Compare the current 3D accessory atlas against the real reference; it is still a provisional custom texture and may need a new reference-driven repaint.
4. Refine torso volume, clothing fit, and the skirt silhouette according to the reference before adding further decorative geometry.
5. Preserve two separate 2048×2048 texture atlases.
6. Keep large meaningful checkpoints in GitHub and update this handoff whenever the active branch changes.

The user prefers substantial visual updates rather than frequent tiny file drops. Be explicit about what is statically validated and what still requires in-Blockbench visual inspection.
