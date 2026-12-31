# Stage 20 — 3D detail texture atlas preparation

## Prepared texture assets
- `Ronova_3D_Hair_Decor_Atlas_2048.png` — silver/lavender hair, charcoal shading, crimson ribbon accents, chains and silver ornament materials.
- `Ronova_3D_Costume_Detail_Atlas_2048.png` — black/crimson costume details, bows, collar, sleeves, skirt trims, chains and boot accents.
- `STAGE20_UV_ATLAS_MAP.json` — allocation for all 34 additional Stage 19 cubes.

## Resolution
Both generated source sheets were 1254×1254. They were enlarged to 2048×2048 using nearest-neighbor resampling to preserve pixel-art edges. The files are genuinely 2048×2048, but the upscale does not invent source detail beyond the 1254px originals.

## UV scope
- 16 hair and face-framing objects are assigned to the hair/decor atlas.
- 18 bow and costume-detail objects are assigned to the costume-detail atlas.
- The map reserves 4×4 tiles of 512×512 pixels per atlas.
- Every object still needs its own non-overlapping face islands inside its assigned tile before the model can be considered UV-complete.

## Important status
Stage 19 remains unchanged. The 2048 PNGs and UV manifest are prepared in the ChatGPT Library under `/Ronova/Stage20/`; they have not yet been embedded into a new `.bbmodel` or committed as binary assets to this GitHub branch. No Figura import or in-game visual test has been claimed.

## Next actions
1. Add the two 2048 PNGs as embedded Blockbench textures in Stage 20.
2. Apply the 34 per-object UV layouts from the manifest.
3. Run overlap/bounds checks and inspect front, rear, side and 3/4 views in Blockbench.
4. Verify Figura export, idle/walk, and Punch before acceptance.