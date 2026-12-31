# Ronova Figura — continuation handoff after Stage 8

## Current checkpoint
- Repository: https://github.com/KvielK/RonovaRulerOfDeath
- Current working branch: `ronova-figura-stage8`
- Stage 8 model: `Ronova_Figura_Slim_Stage8.bbmodel`
- Stage 8 commit before this reference-pinning commit: `7c3c28c313081039793afbb38c4ac3c2238dfee6`
- Canonical reference image: `Ronovaref.png` (the user confirmed this exact file on 2026-12-31).
- Main-shell texture: `Ronova_Main_Shell_2048.png`
- 3D-detail texture: `Ronova_3D_Details_2048.png`

## Canonical reference — IMPORTANT CORRECTION
The user's actual main reference is **`Ronovaref.png`**, at the repository root. This file was added to `main` in commit `45c4712c65cfe1ffe5d73745a76de5baf6ff9704` and is copied into this working branch as the exact same Git blob.

Earlier work mistakenly treated `Ronova_UV_reference.png` / `Готический Minecraft-скин в алом свете.png` as the principal reference. Do not treat those as the canonical design. They may be secondary visual material only. The new `Ronovaref.png` overrides that assumption.

The image is a compact combined reference sheet: use its character views and texture layout as the primary source for the silhouette, garment shape, material placement, hair, horns and accessories. When a detail is too small to verify from the sheet, do not invent it; inspect the source image directly or ask the user for a larger crop at a natural checkpoint.

## Character and visual requirements
- Character: **female**, stylized Minecraft Figura Slim avatar.
- Keep the approved reference's actual silhouette and clothing design. Do not substitute a generic gothic/nun-like costume.
- The body must not read as flat or rectangular. Preserve a recognizably feminine, volumetric stylized shape within the Minecraft model constraints.
- Clothing must sit naturally against the body and respect volume, seams and layering. Avoid floating plates, gaps, intersections and box-like slabs.
- Keep the outfit open and characterful as shown in `Ronovaref.png`; do not close the neckline or cover the entire body in a robe.
- Preserve the colors, hair silhouette, horn form, ribbons and outfit proportions from the canonical reference rather than relying on a generic palette description.
- More cubes do not automatically mean better quality; prefer purposeful geometry.

## Technical state at Stage 8
- Figura format 4.10.
- 74 elements: 12 standard shell cubes and 62 additional geometry elements.
- Two separate embedded 2048×2048 atlases:
  - `Ronova_Main_Shell_2048.png` — first 12 standard cubes, texture 0.
  - `Ronova_3D_Details_2048.png` — all additional geometry, texture 1.
- Stage 8 adds four separate chain links and front/back crimson skirt lining.
- Six original Figura root group UUIDs and all earlier element UUIDs remain preserved.
- All Stage 8 faces reference a valid texture, all UV coordinates remain in 0–2048 bounds, all cube dimensions are positive, and each element is listed exactly once in the outliner.
- Static checks passed, but no Blockbench visual sign-off has been performed yet.

## Compatibility rules
- Keep all six original root Figura group UUIDs and pivots unchanged.
- Do not alter the base Figura Slim movement setup or Punch compatibility.
- The project does not carry embedded animation clips; the existing Figura/Punch movement setup is external.
- Keep new geometry inside the correct existing Head, Body, RightArm, LeftArm, RightLeg or LeftLeg group.

## Next task
1. Re-open `Ronovaref.png` as the source of truth before any further art changes.
2. Compare Stage 8 front/side/rear against the reference sheet. Identify silhouette mismatches before adding new details.
3. Correct the body, clothing fit and proportions against the reference; do not merely make texture changes.
4. Inspect intersections and movement in Blockbench with Figura Format active.
5. Preserve the two 2048×2048 texture split, and repack UVs carefully after geometry changes.
6. Save a major milestone to a dedicated GitHub branch and update this handoff with the latest branch and commit.

The user prefers larger meaningful updates rather than downloads after every small block. Be transparent about what is statically checked versus what still requires Blockbench inspection.
