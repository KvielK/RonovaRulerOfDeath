# Stage 12 — smooth torso mesh refinement

- Current model embeds the exact base64 contents of all three standalone 2048×2048 texture PNG files.
- One smooth-shaded torso mesh replaces the cuboid body base/profile/contour stack: 24 shared circumferential vertices per ring, 37 Catmull–Rom interpolated profile rings, 888 vertices and 864 quad faces.
- The mesh is a child of the original Body group. All six Figura root UUIDs and pivots, and all arm/leg pivots, are preserved. No animations were added or changed.
- UVs: main 2048 body/clothing/mesh, detail 2048 hair/hardware with chain in its dedicated lower strip, face 2048 with a 1152×1152 front-face island.
- Static structural checks passed: all mesh faces are quads, vertex references and face UVs are complete, no UV intersections or out-of-bounds faces, all texture slots valid, all cube dimensions positive, group references complete, and the 96 chain faces remain in the dedicated detail strip.
- The textures are now byte-for-byte synchronized between model-embedded data URIs and standalone PNG files.

Visual approval still requires the target Blockbench Figura format and an in-game check.