# Stage 12 — smooth torso mesh refinement

- Replaced the cuboid body base, six torso profile cubes, four side contour cubes and two rectangular bodice base shells with one smooth-shaded Figura mesh under the existing Body group.
- Mesh now uses 24 shared circumferential vertices and 37 Catmull–Rom interpolated profile rings: 888 shared vertices and 864 quad faces. The geometry was refined from the earlier 16×13 blockout to reduce visible horizontal profile steps.
- The front profile transitions smoothly through shoulder/chest, under-chest, waist and hips; the mesh shares vertex keys across all rings so smooth normals are continuous.
- Main UV pack includes all mesh faces and remaining clothing faces. Hair/hardware remains a separate detail atlas and the face remains a dedicated third 2048 atlas.
- Hair texture has a muted silver-lilac ramp, broader irregular locks and sparse highlights; the earlier repetitive thin stripe pattern was toned down.
- Root Figura groups/pivots and arm/leg pivots preserved; no animation clips changed.
- Mesh faces are quads, all UVs are mapped, bounds valid and UV rectangles non-overlapping. Chain UVs remain in the reserved lower detail region.

## Compatibility status
Official Figura Model Format declares mesh support and Blockbench mesh supports smooth shading. This version still requires genuine opening in the target Blockbench/Figura setup and an in-game check before visual approval.