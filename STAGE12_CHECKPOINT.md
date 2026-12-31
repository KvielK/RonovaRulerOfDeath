# Stage 12 — smooth torso mesh refinement

- Current model embeds the exact base64 contents of all three standalone 2048×2048 texture PNG files.
- One smooth-shaded torso mesh replaces the cuboid body base/profile/contour stack: 24 shared circumferential vertices per ring, 37 Catmull–Rom interpolated profile rings, 888 vertices and 864 quad faces.
- The mesh is a child of the original Body group. All six Figura root UUIDs and pivots, and all arm/leg pivots, are preserved. No animations were added or changed.
- UVs: main 2048 body/clothing/mesh, detail 2048 hair/hardware with chain in its dedicated lower strip, face 2048 with a 1152×1152 front-face island.
- Static structural checks passed: all mesh faces are quads, vertex references and face UVs are complete, no UV intersections or out-of-bounds faces, all texture slots valid, all cube dimensions positive, group references complete, and the 96 chain faces remain in the dedicated detail strip.
- The textures are now byte-for-byte synchronized between model-embedded data URIs and standalone PNG files.

Visual approval still requires the target Blockbench Figura format and an in-game check.

## Latest authoritative refinement — smooth torso mesh
This section supersedes earlier Stage12 blockout counts and profile resolution.
- Current model is `Ronova_Figura_Slim_Stage12.bbmodel` in branch `ronova-figura-stage12-work`.
- Smooth torso mesh: 24 circumferential segments and 37 Catmull–Rom profile rings; 888 shared vertices, 864 quad faces, `shading: smooth`.
- Replaced old Body base cube, six torso profile cubes, four side contour cubes and two rectangular bodice base shells. Decorative corset panels, collar, sleeves, skirt, chain and other details remain layered over the smooth surface.
- Model: 94 elements = 93 cubes + 1 mesh; 1,422 UV surfaces; three independent 2048×2048 textures.
- Latest main UV density 28 px/unit, hair/detail density 44 px/unit, chain hardware 22 px/unit in reserved lower strip. Face front UV: 1152×1152.
- All embedded texture data URIs now match standalone PNG files exactly.
- Fresh GitHub read-back static validation: 0 missing UV, 0 bad bounds, 0 overlapping UV rectangles, 0 invalid texture slots, 0 malformed mesh quads, 0 invalid cube dimensions, 0 hierarchy errors, 0 ungrouped elements, all 96 chain faces in the dedicated hardware strip, six original root group UUIDs/pivots preserved, no embedded animations.
- This is not yet a final visual sign-off. The target Blockbench Figura format and an in-game movement/Punch test are still required.