# Ronova Figura — Stage 19 3D Object Audit

Audit basis: `Ronova_Figura_Slim_Stage19.bbmodel` on `ronova-figura-stage13-work`.
This is a structural/UV audit of the saved project data. It is not a substitute for opening the model in Blockbench or testing Figura/Punch in Minecraft.

## Inventory

- 129 elements total: 127 cubes and 2 mesh elements.
- Six original root groups remain: Head (45 children), Body (68), RightArm (4), LeftArm (4), RightLeg (4), LeftLeg (4).
- The two mesh elements are `RNV_Torso_Smooth_Mesh` (912 vertices, 888 faces) and `RNV_Skirt_Foundation_Mesh` (640 vertices, 608 faces).
- The four embedded textures are still the previous Stage 12/13 2048×2048 atlases. The newly approved main character texture has not been applied yet.
- All six original root UUIDs are preserved.

## Structural checks passed

- No duplicate element UUIDs.
- Every element is referenced by exactly one outliner group; no dangling outliner references.
- Mesh face vertex references and per-vertex UV references resolve.
- Cube face UV coordinates are within the 2048×2048 texture bounds.
- No cube has zero or negative dimensions.
- No missing mesh vertex references were found.

## 34 Stage 19 additions

- 10 layered hair locks.
- 6 face-framing hair/ribbon locks.
- 4 bow ribbon tails.
- 8 raised skirt seam strips.
- 2 hem accents.
- 2 upper bodice seam accents.
- 2 sleeve cuff accents.

All 34 are assigned to existing Head or Body groups; no new root group was introduced.

## UV issues to fix before the new texture is applied

This is the main blocker identified by the audit.

- The 34 newly added objects contain 204 cube faces, but their faces resolve to only 12 distinct texture/UV rectangles.
- The 20 added hair-related objects reuse the same six UV rectangles as one another (and as the earlier front hair-tail object). Their visible sides therefore sample identical atlas regions instead of having individually allocated hair-lock/ribbon/bow-tail regions.
- The 14 added clothing accents reuse the same six UV rectangles across all pieces, including a very small region already used by corset piping. This is not a proper dedicated UV layout for skirt seams, hem, bodice seams and cuffs.
- Across all 127 cubes there are 762 cube faces but only 558 distinct texture/UV rectangles, so some UV sharing already exists in the baseline. Sharing can be intentional for mirrored/repeated parts, but the new additions are over-shared and need a deliberate per-part UV allocation.
- Existing texture 1 has hair detail artwork, but the current added parts do not each map to their own corresponding artwork. Existing texture 0 is also being reused for unrelated accent geometry.

## Geometry review / cautions

- The Stage 19 additions are all cube primitives. Their bounding dimensions are positive, but several details are thin strips (for example 0.15–0.20 units thick) and many chain/buckle pieces are sub-unit elements. These are intentional detail scales, but need a visual check for z-fighting, disappearing edges and pixel shimmer at normal gameplay distance.
- The paired left/right pieces are not all positioned in the same depth plane: the added right layered locks are on the back side while the left layered locks are on the front side. This may be intentional hair layering, but it needs a Blockbench multi-view inspection before acceptance.
- Bounding-box overlap alone cannot establish an error because layered clothing/hair intentionally intersects underlying surfaces. No claim of intersection-free geometry is made.
- The existing torso and skirt meshes were not modified by Stage 19.

## Decision

**Do not apply the new main character texture to Stage 19 yet.** First allocate dedicated UV regions for the 34 additions and inspect the geometry from front, side, back and three-quarter views. Then create a separate 2048×2048 accessory/detail atlas for the 3D additions, keeping the main character atlas separate. The raised/open neckline and separate 3D upper-bodice pieces belong to a later geometry pass; the base texture should remain suitable beneath them.

## Validation still outstanding

- Open/import in Blockbench and visually inspect all six views.
- Check hair/clothing intersections and thin-detail visibility.
- Verify Figura export/import.
- Test idle, walk and the user's Punch interaction in Minecraft.
