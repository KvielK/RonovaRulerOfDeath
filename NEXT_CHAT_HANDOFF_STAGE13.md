# Ronova Figura Slim — Stage13 handoff

## Repository
- Repository: `KvielK/RonovaRulerOfDeath`
- Active branch: `ronova-figura-stage13-work`
- Parent Stage12 commit: `c99e53b307aa43ad384a532eb77adafba5f63bdb`
- Current model: `Ronova_Figura_Slim_Stage13.bbmodel`
- Added texture: `Ronova_Skirt_Foundation_2048_Stage13.png`
- Canonical art source: `Ronovarefbest.png` (old low-resolution reference is deprecated).

## What changed
A continuous smooth skirt underlayer was added below the existing layered skirt. It has 20 rings × 32 segments, 640 shared vertices and 608 quad faces. The mesh uses its own 2048×2048 texture and a dedicated UV region on texture slot 3. Existing skirt pieces, chains and accents remain.

## What stayed untouched
- Stage12 branch and commit.
- Six original Figura root groups, UUIDs and origins.
- Arm and leg pivots.
- Original three 2048 texture sources.
- Embedded animation data and the external movement/Punch setup.

## Static validation
- 608/608 mesh normals outward; no inward/degenerate faces.
- No missing UV assignments or out-of-range new UV coordinates.
- New mesh uses texture slot 3 on every face.
- Original first three texture data URIs unchanged.

## Next action
Open Stage13 in Blockbench Figura Format. Inspect front/three-quarter/side/rear/underside views, skirt overlap and hem; confirm mesh export, then test idle/walk/Punch in Minecraft. The model has not yet passed visual or in-game acceptance.