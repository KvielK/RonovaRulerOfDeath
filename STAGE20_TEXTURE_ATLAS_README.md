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
## User-uploaded replacement atlases and first-pass UV patch
The user added two further atlas files in commit 0ec7d08c505b411fe3362825f1d9742e5f3d73ee:
- Пиксельный атлас готических текстур1.png (1254×1254): silver/lavender hair, dark and crimson locks, bows, chains and ornaments.
- Готический атлас текстур воксельного наряда.png (1254×1254): packed black/crimson costume atlas with bodice, sleeves, skirt, trims and accessories.

A first-pass per-face UV patch is committed as STAGE20_UV_FACE_PATCH.json. It maps six separate face rectangles for each of the 34 additional Stage 19 cubes, using 16 hair/decor slots and 18 costume slots. Static checks confirm 34 unique element UUIDs, six faces per element, and all UV rectangles within the 1254×1254 source bounds.

## Important implementation boundary
A full .bbmodel with both embedded atlases was attempted, but the GitHub connector transport rejected the ~6.1 MB payload before it could be committed. Therefore no Stage 20 .bbmodel is claimed as saved yet. The UV patch is a separate integration artifact, not a finished Blockbench model. The source atlases are 1254×1254, not 2048×2048; resizing them is still outstanding. The costume atlas is densely packed and its grid allocation is provisional, requiring hand-adjustment after visual inspection.