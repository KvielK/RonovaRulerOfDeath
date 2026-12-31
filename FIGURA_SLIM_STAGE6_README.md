# Ronova Figura Slim — Stage 6

Stage 6 separates the character's base shell from its 3D accessory geometry and gives each its own newly painted 2048×2048 atlas.

## Texture architecture

- `Ronova_Main_Shell_2048.png` — dedicated main-shell atlas for the 12 standard Figura Slim cubes (head, body, arms, legs and their vanilla outer layers). Repainted in the reference palette: silver-white hair, pale skin, red eyes, black/charcoal clothing, deep crimson details and cool silver trim.
- `Ronova_3D_Details_2048.png` — dedicated atlas for all 42 additional 3D elements. Each of the 252 cube faces receives a separately packed UV rectangle, so decorative geometry no longer borrows UV patches from the main shell.
- Both atlases are embedded in the Blockbench project and also included as standalone PNG files. Both are 2048×2048.

## Geometry and compatibility

- 54 cube elements total: 12 standard shell cubes and 42 additional 3D elements.
- Existing element UUIDs are preserved.
- All six root Figura groups retain their original UUIDs and hierarchy. Existing pivots, origins, rotations, visibility, and outliner membership are not changed.
- The 12 standard shell cubes retain their existing geometry and UV placement; their faces now use texture 0.
- The 42 additional 3D elements retain their geometry and rotations; only their UV rectangles and texture index are reassigned to texture 1.
- No animation clips, vanilla animation overrides, or Figura physics data were added or modified. The existing Figura/Punch movement setup remains external to this model.

## Static validation

- Figura model format 4.10.
- Model atlas resolution: 2048×2048 for both textures.
- All 12 base cubes reference texture 0.
- All 42 additional cubes reference texture 1.
- 252 unique accessory-face UV rectangles are packed without overlap and remain within 0–2048 bounds.
- Every element UUID and every root group UUID matches Stage 5.
- The resulting BBModel JSON parses successfully.

## Blockbench review

Open `Ronova_Figura_Slim_Stage6.bbmodel` with Figura Format active. Inspect front, side and rear projections, especially the hair silhouette, horn material, red-black skirt layering and the rear hair ornament. The atlas split and UV bounds are statically verified; final rendered-material approval still requires an in-Blockbench visual pass.
