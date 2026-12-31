# Stage 14 — Draped skirt sculpt

## Scope
Stage 14 applies a restrained cloth-drape sculpt to the existing continuous skirt foundation mesh. Eight broad, low-amplitude fold waves and a subtle hem rise variation are distributed through the lower skirt, fading smoothly toward the waist. The existing 20-ring / 32-segment topology and dedicated UV mapping are retained.

## Preserved
- Stage 13 model and all three earlier texture sources as the starting point.
- Four 2048×2048 texture slots and the skirt foundation's independent texture slot.
- Six original Figura root groups, UUIDs, origins and arm/leg pivots.
- Existing cube elements, outliner membership, and external Punch / movement setup.
- Stage 12 rollback branch remains untouched.

## Static checks
- Mesh topology remains 640 vertices and 608 quad faces.
- All face vertex references and UV references remain valid.
- UV coordinates and texture slot assignments are unchanged.
- Sculpt is radial and low amplitude, with a maximum radial displacement of 0.126 model units and maximum hem vertical variation of 0.110 units.

## Acceptance boundary
This is a geometry pass, not visual acceptance. Open the file in Blockbench Figura and inspect front, three-quarter, side, rear and underside views, especially the overlap with the existing skirt tiers. Then test idle, walk and Punch in Minecraft before merging this work.
