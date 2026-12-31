# Ronova Figura — handoff для следующего чата

Продолжай проект с GitHub, не начинай модель заново и не проси пользователя повторять уже зафиксированные требования.

1. Открой `PROJECT_STATE.md`, `STAGE_HISTORY.md` и `NEXT_STAGE.md` в первую очередь.
2. Рабочая ветка: `ronova-figura-stage11-work`. Она создана от технической контрольной точки Stage 10.
3. Главный референс — `Ronovaref.png`.
4. Stage 10 пользователем визуально не принят: переходы выглядят как сборка из кубов; Alice UV и низкая фактическая детализация отвергнуты.
5. Не использовать `Alice_Ronova.bbmodel` ни как источник UV, ни как донора геометрии или текстурной обёртки. Создать независимую UV-развёртку и настоящую детализацию 2048×2048.
6. Не ломать Figura Slim rig, базовые движения или внешний Punch setup.
7. Не выдавать результат только по статическим проверкам: нужны качественные проекции и проверка в Blockbench.
8. Пользователь предпочитает крупные визуально законченные этапы, а не серию мелких файлов.

Сначала проверь текущую ветку и файлы, затем продолжай Stage 11 по `NEXT_STAGE.md`. Не делай коммит в `main` и не перезаписывай Stage 10.

## Magnific texture exploration already completed
- `Ronovaref.png` has been imported into Magnific Personal.
- Two visual drafts are stored in `texture_drafts/stage11/`: main body/clothing and accessory overlays.
- They are each 1024×1024, not mapped to UV, and explicitly not accepted as production textures. The main atlas needs rework; the accessory atlas may over-invent decorative shapes.
- Magnific Free cannot create 2K or upscale on this account. Do not pretend an interpolated 1K image is true 2K detail.
- Use these drafts only as a palette/material direction after the new independent UV layout is designed. Do not use Alice UV under any circumstances.


## Critical review update
The user rejected the Magnific main atlas after viewing it in Magnific: it does not match the canonical `Ronovaref.png` in quality or design fidelity. Both generated atlases are rejected experiments. Do not reuse their art direction, invented clothing details or panel layout for production. Start from a careful visual breakdown of `Ronovaref.png`; use only visible design features. If the reference is too small to resolve details, explicitly acknowledge that and ask for a higher-quality reference rather than inventing features.

## Updated canonical reference — important
- User added `Ronovarefbest.png` to the repository `main` branch. This is now the authoritative reference: 1774×887 px (verified from PNG header; 1,935,000 bytes).
- The old `Ronovaref.png` is only 192×96 px and is deprecated. Do not use it for future generation.
- The new image is a composite character/reference sheet: large character views to the right and detail/panel regions to the left. Crop relevant regions for precise Magnific generations; do not reinterpret the whole collage freely.
- The source now provides far more useful fidelity for silhouette, hair, face and clothes. It does not replace the need for a new model-specific UV layout.


## Latest Stage 11 work
- Read `STAGE11_REFERENCE_BREAKDOWN.md` first. It contains the feature-by-feature description of the new source and the audit of the old model.
- `Ronovarefbest.png` (1774×887) is the only authoritative visual source. `Ronovaref.png` and the rejected previous Magnific outputs are obsolete.
- Magnific character library contains `Ronova` based on the new reference and crops. Use this library asset for any future generation only if generation is actually necessary; don't invent details.
- Stage10 audit found 74 cubes, six root groups, no embedded animations, two 2048 textures. However the Head UV is still a 64×64-style layout scaled into the 2048 texture; all old UV coordinates are rejected.
- Remove unsupported horn geometry, consolidate the upper garment into a coherent bodice, close the shoulder seam, preserve six root groups/pivots and external Figura/Punch movement.
- Do not output Stage11 until its UV is rebuilt independently and its 2048 textures contain genuine detail; do not upscale the rejected old maps.

## Latest implementation checkpoint
- Current file: `Ronova_Figura_Slim_Stage11.bbmodel` in this branch.
- Textures: `Ronova_Main_Shell_2048_Stage11.png` and `Ronova_Details_2048_Stage11.png`, both 2048×2048 and embedded in the model.
- Model: 64 cube elements; six original root groups and pivots retained.
- Geometry change: removed six unsupported horn cubes and four split bodice cup cubes; adjusted sleeve shells inward to meet/overlap the torso shoulder shell.
- UV: 384 face islands rebuilt from scratch, 198 main and 186 details; 28 px/unit and 36 px/unit respectively. Static validation: no UV overlaps, no UV outside atlas, no missing faces, positive cube dimensions.
- Animations: none embedded or modified; preserve external Figura movement and Punch.
- Next work: visual inspection in Blockbench front/rear/side/three-quarter, verify face UV orientation, hair/bow silhouette, shoulder seams and garment clipping. Do not claim final until visually approved.

## Latest torso/texture decisions
- Current model contains 68 cubes and six original root groups.
- Torso silhouette uses six overlapping profiles: upper 5.4, chest 5.0, under-chest 4.4, waist 3.4, lower-waist 3.5, hips 4.7 units. Bodice panels, piping and belt are fitted to the narrow waist.
- Four side-blend test cubes were removed because their front projection showed unwanted flares. Do not reintroduce them.
- Chain geometry remains at the left-front skirt edge, but its 24 UV face islands are isolated in a reserved hardware block on the far-right of the detail atlas, away from skirt material.
- `reference_materials/Ronova_Texture_Sheet_Reconstruction_1k.jpg` is a faithful texture-study generated from the new reference. Use it for matching motifs, but keep the final atlases at 2048×2048.


## Latest material/UV validation
- Current texture pass adds small silver cross insignia to legwear/boot texture surfaces, matching the source panels.
- Chain_Link_01–04 UV faces are isolated in the far-right hardware strip of the detail atlas (x 1536–2000, y 1536–1622); all 24 faces stay there, with zero UV overlap against skirt faces.
- Latest model: 68 cubes, six original groups, two embedded 2048×2048 textures. Validation: 408 faces, no missing or out-of-bounds UVs, no overlaps, chain region check passes, no animation data added.


## Final structural check
The outliner was cleaned after detecting stale child UUID references from removed Stage10 shells. Latest verification confirms: every group child points to a live element, every element belongs to a root group, 6 original group UUIDs/pivots remain, 68 cubes / 408 faces, 0 missing or out-of-bounds UVs, 0 overlapping UV pairs, all 24 chain faces remain in the dedicated hardware UV strip, and embedded texture PNGs byte-for-byte match the standalone 2048 PNGs. This remains a technical checkpoint, not a Blockbench-render-approved final.

## Latest saved Stage11 state
- Model: `Ronova_Figura_Slim_Stage11.bbmodel`, currently 105 cube elements.
- Six original root groups and their pivots preserved; no animation clips added or changed.
- New geometry: separate upper/lower sleeves; narrow torso contour bevels; centre and side bodice panels; four raised skirt pleats; front/rear hem bands; split rear hair with two inner locks and a centre lock; central bang lock; five-part buckle frame; four hollow chain rings built from 16 bars; raised silver cross insignia on both boot fronts.
- Chain links were tightened so adjacent rings meet. Keep the chain in the left-front skirt location from `Ronovarefbest.png`.
- Two 2048×2048 atlases embedded and stored as `Ronova_Main_Shell_2048_Stage11.png` and `Ronova_Details_2048_Stage11.png`.
- Final static checks: 630 UV faces, no missing/out-of-bounds UVs, zero UV overlaps, no ungrouped elements, no stale group references; embedded PNGs equal standalone PNGs.
- Continue with true Blockbench inspection: front, rear, side and three-quarter views; look closely at sleeve seams, waist contour, pleats, chain connection, boot crosses and the new central back-hair lock. Do not add detail unless it improves the reference match.

## Latest model corrections and caution
- 106 cube elements; same six root Figura groups and pivots, external base movement/Punch not changed.
- `HatLayer` removed; shallow `RNV_Hair_Crown_Cap` now only covers the crown, so the central face is not masked. Preserve the open face area; do not restore a solid shell.
- Bow is asymmetric: right loop/right duplicate ornament removed, left loop and central knot retained, one left ribbon tail added with its own long UV islands.
- Both black legwear shells now extend to the skirt hem; two independent 3D boot soles are added. Crosses remain raised 3D bars.
- Chain rings moved forward to sit on the skirt surface; keep their UVs in the reserved hardware zone.
- Main and details textures remain true 2048×2048 with standalone files and embedded data. Main UVs repacked after legwear/sole changes; crown and ribbon tail have dedicated detail UVs.
- `previews/Stage11_Organic_3D_Render_Approx.png` is a programmatic blockout, not an actual Blockbench render. A real Blockbench/Figura visual review is still required.

## Final geometry and UV pass — latest
- Current Stage11 model has 106 cubes across the original six root groups. Original pivots remain intact; no animation clips were added/changed.
- Shoulder transition refined: upper torso profile widened to 6.7 units, chest to 5.3, while under-chest / waist / lower waist / hip remain tapered. Upper sleeves are 3.8 units wide, lower sleeves 3.2, with reduced depth; arm root pivots unchanged.
- Black legwear reaches the skirt hem on both legs; two separate 3D boot soles are in place. Raised cross bars remain separate geometry.
- `HatLayer` was replaced with a shallow crown cap, exposing the face below the bangs. Hair bow remains asymmetric and has one left ribbon tail with separate UVs.
- Main and detail atlases are both 2048×2048; embedded PNG data exactly matches standalone PNG files. All 636 face UVs are assigned, in bounds and non-overlapping; six root groups, no stale references, no ungrouped cubes. All 24 chain face islands remain in the dedicated hardware area of the detail atlas.
- The 3D preview file is an approximate programmatic cube projection, not a Blockbench or in-game render. Visual inspection in the actual Figura/Blockbench renderer remains outstanding.


## Latest Stage 11 state (use this as the real current version)
- `Ronova_Figura_Slim_Stage11.bbmodel` is **108 cubes / 648 faces**, not the earlier 106/630 checkpoint.
- Added two body-group panels: `RNV_Bodice_Base_Front` and `RNV_Bodice_Base_Waist`; these provide continuous cloth coverage under the center/side panels and prevent exposed base-body colour.
- `Body` base material is charcoal cloth. Hair crown cap is smaller/thinner and fringe is asymmetric: longer left sweep, shorter right side, adjusted center lock. Four skirt pleats are widened.
- Main texture: 2048×2048, 348 UV islands at 20 px/unit. Detail texture: 2048×2048, 204 non-chain islands at 24 px/unit plus 96 chain faces at 22 px/unit in a reserved strip at the bottom.
- Static checks from a fresh GitHub read: 648 faces; 0 missing/bad UVs, 0 overlaps, 0 invalid texture slots, 0 invalid cube dimensions, 0 bad hierarchy references, 0 ungrouped elements. All 96 chain UV faces in their dedicated area. Both embedded texture data URIs match the standalone PNG contents byte-for-byte.
- Six original Figura root group UUIDs and pivots are intact. No animation clips added; external base movement and Punch untouched.
- Do not use the older previews as current: `previews/Stage11_*` are from an earlier approximate state. A real Blockbench render and in-game Figura test have not been performed yet.


## Latest texture/UV density and material pass (2026-12-31)
- Main atlas now separates pale skin, near-black garment, burgundy skirt lining, sleeve/cuff trims, silver piping, ruby belt insert and charcoal legwear using the existing geometry-matched UV faces. No new motifs were added beyond details visible in `Ronovarefbest.png`.
- Secondary atlas was fully re-unwrapped: non-hardware detail surfaces use 44 px per model unit; chain, buckle and boot hardware use 52 px per model unit. Both retain 6 px padding/edge extrusion on a true 2048×2048 canvas.
- Hardware UV stays in the reserved lower-right region; chain remains on the left-front skirt and in front of the skirt surface. Crown cap and asymmetric ribbon tail use dedicated detail islands.
- No Alice UV or rejected Magnific experiments were reused. Both embedded texture data and separate PNGs are kept synchronized.
- The current model remains cube-based Figura geometry; no unsupported mesh primitives were introduced. True visual smoothing beyond overlapping, fitted and angled cube forms requires inspection in the Figura/Blockbench renderer before further geometry edits.
