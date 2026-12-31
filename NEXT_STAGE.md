# Stage 14 — renderer acceptance and full visual quality pass

## Active files
- Repository: `KvielK/RonovaRulerOfDeath`
- Active branch: `ronova-figura-stage13-work`
- Model: `Ronova_Figura_Slim_Stage13.bbmodel`
- Added map: `Ronova_Skirt_Foundation_2048_Stage13.png`
- Canonical visual authority: `Ronovarefbest.png` only.

## Stage13 contents
- Continuous smooth skirt underlayer: 20 rings, 32 segments, 640 vertices, 608 quad faces.
- Four independent 2048×2048 textures total; new skirt material lives on its own UV island and texture slot.
- Existing skirt panels, pleats, chains, trim and accessories remain.
- The six original Figura roots, UUIDs/origins, arm/leg pivots and external movement setup remain unchanged. No embedded animations added or modified.
- Stage12 rollback branch remains untouched.

## First actions
1. Open `Ronova_Figura_Slim_Stage13.bbmodel` in Blockbench using Figura Format.
2. Check the skirt underlayer in front, three-quarter, side, rear and underside views. Confirm it remains hidden where intended beneath the panels and does not create gaps, clipping or z-fighting at the hem.
3. Confirm the second smooth mesh imports and exports correctly in Figura.
4. Test idle, walk and Punch in Minecraft. Preserve the existing movement rig and external Punch workflow.
5. Only after these checks, continue with one substantial cohesive polish pass across face, hair and outfit, always matched to `Ronovarefbest.png`.

## Quality boundary
Do not claim visual acceptance based solely on JSON/UV checks or a generated texture preview. The current model has not yet been rendered by the user's actual Blockbench Figura environment or tested in-game.