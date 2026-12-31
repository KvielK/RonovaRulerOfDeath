# Stage 19 — final integration and acceptance

## Baseline
Use `Ronova_Figura_Slim_Stage18.bbmodel` as the current near-final candidate. Do not restart from Stage 13/14/15. Canonical art reference remains `Ronovarefbest.png` on `main`.

## Stage 19 order of work
1. Import the Stage 18 file in the target Blockbench version with the Figura plugin enabled. Resolve any importer warnings before editing geometry.
2. Inspect front, three-quarter, side, rear, top and underside views at consistent scale. Compare the silhouette, hair fall, waist/bodice transition, sleeve taper, skirt flare and boot proportions to the canonical reference.
3. Check the skirt/body and hair/body overlaps at close range for clipping, visible gaps, z-fighting and unexpected hidden faces.
4. Check all six original Figura root groups and pivots after import. Confirm that the existing movement and Punch animation setup is unchanged.
5. Run idle, walk and Punch tests in Minecraft/Figura. Confirm that sleeves, hair, skirt tiers and boot layers do not intersect badly during motion.
6. Only make corrections supported by an observed issue. Avoid broad coordinate changes without a render and do not add geometry merely to increase element count.
7. If texture edits are required, edit the relevant atlas region at native 2048×2048 resolution, inspect the result in the model, and keep a separate backup of the previous texture source.
8. Run static structural checks again, then save a final candidate and a concise changelog.

## Acceptance criteria
- No importer errors or missing texture slots.
- All six original Figura roots, UUIDs, pivots and hierarchy membership remain intact.
- No missing mesh vertices, invalid UVs, degenerate faces or inverted winding.
- No visible clipping/gaps/z-fighting in the required static views.
- Idle, walk and Punch remain functional.
- The model reads as one coherent character and remains faithful to the reference rather than accumulating unrelated decoration.

## Important boundary
Stage 18 has passed static structural checks only. Do not mark Stage 19 or the project final until the actual Blockbench and in-game checks have been performed. If the target environment cannot be accessed by the assistant, ask for the resulting screenshots/logs instead of claiming a visual pass.
