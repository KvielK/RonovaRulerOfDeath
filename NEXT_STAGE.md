# Stage 15 — integrated character refinement

## Starting point
- Repository: `KvielK/RonovaRulerOfDeath`
- Working branch: `ronova-figura-stage13-work`
- Current model: `Ronova_Figura_Slim_Stage14.bbmodel`
- Canonical reference: `Ronovarefbest.png` on `main` only.

## Priorities
1. Audit the complete silhouette against the front, three-quarter, side and rear reference views.
2. Correct the skirt chain UV islands: the current chain pieces use tiny UV rectangles clustered at the left/bottom texture boundary. Move them into a deliberate, non-edge region with an appropriate dark-metal treatment; validate the actual texture appearance rather than merely shifting coordinates.
3. Improve the clothing transitions around waist, skirt tiers, sleeve cuffs, gloves and boots without adding decorative clutter.
4. Review the hair masses and tips for a coherent shape that matches the reference from front, side and rear.
5. Improve limb and boot silhouette only where it can be done without changing the six original Figura roots, UUIDs, pivots or external Punch/movement setup.
6. Keep the four texture maps at 2048×2048 and preserve genuinely authored detail. Do not upscale low-resolution art or recycle rejected texture drafts.

## Required checks
- JSON parses and Blockbench Figura format fields remain valid.
- Every mesh face references valid vertices and UVs; no degenerate faces or inverted normals.
- No UV coordinates outside their intended 2048×2048 maps.
- Original six root groups, UUIDs, origins and pivots remain unchanged.
- Existing texture sources and texture slots are audited before edits.
- Visual inspection in Blockbench and in-game idle/walk/Punch testing are required before acceptance.

## Quality boundary
Do not call a stage finished based on static checks alone. Preserve Stage 12 as a rollback point and keep all new work isolated on this branch.
