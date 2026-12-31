# Stage 11 — organic geometry and 3D accessories

- Built on `Ronovarefbest.png` only. Earlier rejected Magnific atlases remain excluded.
- 100 Figura cubes across the original six root groups and unchanged pivots.
- Replaced the full rectangular sleeve shells with separate fitted upper-shoulder and forearm shells.
- Added narrow upper/lower torso contour pieces and three-piece fitted bodice front, retaining the existing taper and closed clothing silhouette.
- Split the rear hair curtain into layered inner locks and added a centre bang lock.
- Added four raised front skirt pleats and separate front/rear hem bands to give the skirt a layered, draped silhouette.
- Replaced the single buckle block with a five-piece 3D frame and centre pin.
- Replaced four flat chain blocks with four hollow 3D rectangular chain rings, each assembled from four small bars. They use 126 dedicated hardware UV faces in the reserved lower-right zone of the detail atlas.
- All faces were unwrapped from geometry into two new independent 2048×2048 texture atlases with padding and edge extrusion.
- Figure movement roots and pivots unchanged; no animation clips added.

## Status
Technical model and UV pass only. Actual Blockbench/Figura visual review remains necessary; do not mark as finished until front, side, rear and three-quarter views are inspected.

## Additional geometry details
- Added a central rear hair lock to close the gap between the two inner rear locks. It intentionally shares the same hair material UVs as the adjacent locks.
- Added raised silver cross insignia to both boot fronts. The 3D cross bars intentionally reuse the same silver-metal material islands as the chain bars.
- Tightened the four chain ring centres so adjacent hollow rectangular links touch and read as one draped chain.
- Standardized embedded texture names to match the Stage11 PNG filenames.


## Additional back-hair and footwear details
- Added a centre back-hair lock between the two inner rear locks so the rear curtain has no open centre gap. It shares the adjacent hair material UVs intentionally.
- Added raised silver cross insignia to both boot fronts. Each 3D cross is assembled from separate vertical/horizontal bars and uses the same silver-material UV islands as the chain bars.
- Four chain rings were tightened along the skirt edge so adjacent hollow links physically meet.
- Detail atlas repainted at 2048×2048 and embedded; texture names now match the Stage11 PNG filenames.


## Latest verified geometry checkpoint
- Stage11 model contains **105 Figura cube elements** and six preserved root groups/pivots.
- Upper/lower sleeve shells are individually shaped. Bodice has a centre and two side panels. Torso contour bevels follow the narrowed waist profile. Four skirt pleat panels and two hem bands add dimensional cloth layering.
- Rear hair curtain now has two inner locks plus a central lock; a separate central bang lock overlaps the fringe.
- Buckle is a five-part metal frame and centre pin. Chain consists of four hollow rectangular rings assembled from 16 individual bars. The rings have been moved closer to create a continuous drape. Both boots have raised silver cross insignia, each assembled from horizontal/vertical bars.
- Main and details atlases remain 2048×2048 and embedded texture names match the standalone PNGs.
- Latest validation: 630 faces, 0 missing UV, 0 out-of-bounds, 0 overlapping UV pairs, 0 ungrouped elements and 0 stale group references. Embedded PNG contents match their standalone files exactly.
- No animation clips changed or added. Actual Blockbench and in-game visual checks remain mandatory.

## Asymmetric hair accessory correction
- Removed the mirrored right hair-bow loop and right-side duplicate ornament to match the one-sided accessory visible in `Ronovarefbest.png`.
- Retained the left loop and central knot, adding one longer left ribbon tail as a separate UV-mapped 3D piece.
- The ribbon tail has its own six non-overlapping, long rectangular UV islands; it does not stretch a square bow texture.
- Details atlas repainted at 2048×2048 and re-embedded after the new UV assignment.


## Legwear and boot silhouette correction
- Extended both black legwear shell cubes continuously from ankle to skirt hem, removing the exposed-skin band above the previous short pants overlay.
- Added separate 3D boot sole bars beneath each foot; the silver crosses remain separate raised 3D overlays.
- Rebuilt all main-shell UV islands for the changed geometry and repainted the main 2048×2048 texture. Right/left legs and pants layers now use dark charcoal legwear material rather than skin tones.
- Six original Figura movement groups and pivots remain unchanged.


## Crown hair UV correction
- Moved `RNV_Hair_Crown_Cap` off the old HatLayer main-atlas strip and assigned six separate, non-overlapping hair islands in the details atlas. This removed hidden overlaps with repacked body/leg UVs.
- Repainted and re-embedded the detail atlas at 2048×2048. Main and detail textures remain separate and exact 2048×2048 maps.


## Latest continuation state — face, bow, legwear and 3D shoe detail
- Stage11 model now contains 106 cube elements in six preserved Figura root groups; root UUIDs and pivots remain unchanged.
- Removed the full head `HatLayer` overlay that hid the face; replaced it with a shallow crown cap. The face is exposed below the bangs.
- Hair ornament is one-sided as in `Ronovarefbest.png`: left bow loop and centre knot retained, right-side duplicate removed, one long left ribbon tail added with six dedicated UV faces.
- Extended the two black legwear shells continuously from ankle to skirt hem; added separate 3D boot soles. Raised silver boot crosses remain separate geometry.
- Four hollow chain rings have been shifted forward onto the front skirt surface. UVs remain reserved in the hardware region.
- Repacked the main-shell UV atlas for updated legwear/soles and moved the crown into dedicated detail UVs. Both embedded texture atlases remain 2048×2048 with matching standalone PNGs.
- `previews/Stage11_Organic_3D_Render_Approx.png` is a generated approximate projection only. It is not a real Blockbench/Figura render. Final visual inspection is still outstanding.

## Shoulder and sleeve refinement
- Widened only the upper torso profile to create a more natural shoulder line, while keeping chest, under-chest, waist and hip taper intact.
- Narrowed upper sleeve shells to 3.8 units and lower sleeves to 3.2 units, closer to the 3-unit Figura Slim arm width. Sleeve depth also reduced to avoid bulky box shoulders.
- Repacked main-shell UVs after the shoulder shape change and repainted the main 2048 atlas. Root arm pivots were not changed.


## Final geometry and UV pass — latest
- Current Stage11 model has 106 cubes across the original six root groups. Original pivots remain intact; no animation clips were added/changed.
- Shoulder transition refined: upper torso profile widened to 6.7 units, chest to 5.3, while under-chest / waist / lower waist / hip remain tapered. Upper sleeves are 3.8 units wide, lower sleeves 3.2, with reduced depth; arm root pivots unchanged.
- Black legwear reaches the skirt hem on both legs; two separate 3D boot soles are in place. Raised cross bars remain separate geometry.
- `HatLayer` was replaced with a shallow crown cap, exposing the face below the bangs. Hair bow remains asymmetric and has one left ribbon tail with separate UVs.
- Main and detail atlases are both 2048×2048; embedded PNG data exactly matches standalone PNG files. All 636 face UVs are assigned, in bounds and non-overlapping; six root groups, no stale references, no ungrouped cubes. All 24 chain face islands remain in the dedicated hardware area of the detail atlas.
- The 3D preview file is an approximate programmatic cube projection, not a Blockbench or in-game render. Visual inspection in the actual Figura/Blockbench renderer remains outstanding.


## Main material separation pass
- Repainted the 2048 main atlas to distinguish the reference's near-black garment, burgundy skirt lining, silver piping/collar edges, ruby belt insert, dark legwear and pale skin.
- Central bodice now has restrained crimson lace detail; side panels have separate seam shading. Sleeves/cuffs and skirt edge panels have distinct dark textile trims.
- The update is based on visible details from `Ronovarefbest.png`; no new motifs or costume parts were invented.
- Both production atlases remain 2048×2048 and embedded/standalone copies are kept in sync.


## Current authoritative checkpoint — 108-cube build
- Model: `Ronova_Figura_Slim_Stage11.bbmodel`, 108 cubes, 648 faces, six original root groups / UUIDs / pivots preserved.
- Continuous outfit coverage added via `RNV_Bodice_Base_Front` and `RNV_Bodice_Base_Waist`; under-body material is dark charcoal rather than pale skin.
- Smaller/thinner top hair cap; longer asymmetric left fringe and shorter right bang; center lock adjusted. Four skirt pleats widened.
- Two embedded and standalone 2048×2048 maps: main 348 faces at 20 px/unit; detail 204 non-chain faces at 24 px/unit plus 96 chain faces at 22 px/unit in a dedicated bottom strip.
- Verified from repository read-back: missing UV 0; invalid bounds 0; overlapping UV pairs 0; incorrect texture slots 0; invalid cube dimensions 0; invalid group child references 0; ungrouped elements 0; chain faces outside reserved strip 0; embedded PNG equality [true,true].
- Actual Blockbench/Figura rendered inspection is still pending. The current `previews/Stage11_*` files are older approximate previews and must not be treated as the latest geometry.

## Latest texture/UV density and material pass (2026-12-31)
- Main atlas now separates pale skin, near-black garment, burgundy skirt lining, sleeve/cuff trims, silver piping, ruby belt insert and charcoal legwear using the existing geometry-matched UV faces. No new motifs were added beyond details visible in `Ronovarefbest.png`.
- Secondary atlas was fully re-unwrapped: non-hardware detail surfaces use 44 px per model unit; chain, buckle and boot hardware use 52 px per model unit. Both retain 6 px padding/edge extrusion on a true 2048×2048 canvas.
- Hardware UV stays in the reserved lower-right region; chain remains on the left-front skirt and in front of the skirt surface. Crown cap and asymmetric ribbon tail use dedicated detail islands.
- No Alice UV or rejected Magnific experiments were reused. Both embedded texture data and separate PNGs are kept synchronized.
- The current model remains cube-based Figura geometry; no unsupported mesh primitives were introduced. True visual smoothing beyond overlapping, fitted and angled cube forms requires inspection in the Figura/Blockbench renderer before further geometry edits.
