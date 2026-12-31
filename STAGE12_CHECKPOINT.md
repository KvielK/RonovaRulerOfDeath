# Stage 12 — smooth torso mesh refinement

- Replaced the cuboid body base, six torso profile cubes, four side contour cubes and two rectangular bodice base shells with one smooth-shaded Figura mesh under the existing Body group.
- Mesh uses 16 shared circumferential vertices per ring across 13 profile levels; 192 quad faces, common vertex keys and `shading: smooth`.
- Mesh ring profile shapes upper torso, chest, under-chest, narrow waist and hips with gradual changes; the face UV islands are independent, padded and texture index 0.
- Existing arm/leg and root group UUIDs/pivots unchanged; mesh is a child of the original Body group. No animation clips added or modified.
- Main, detail and face textures remain independent 2048×2048 maps. Hair paint was rewritten with broad irregular lock highlights and dark separators; repeated fine barcode stripes were removed.
- Chain faces remain on a reserved bottom strip of the detail map and do not overlap skirt UV islands.
- Static checks passed before save: mesh faces are all quads with four vertex refs and four UV positions, all vertex keys exist, all UV bounds positive/in range, no overlapping UV rectangles, texture slots valid, all cube dimensions positive, groups fully referenced, original root UUIDs/pivots preserved.

## Compatibility status
The Blockbench Figura format definition supports meshes and the `smooth` shading mode. The model still needs genuine opening in the user's Blockbench/Figura setup and an in-game check before visual approval; this remote edit cannot substitute for that runtime inspection.