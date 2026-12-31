# Ronova Figura Slim — история этапов

Документы отдельных этапов остаются исходными техническими записями. Ссылки ниже ведут на README соответствующих этапов в этой ветке.

| Этап | Запись |
|---|---|
| Stage 1 | [FIGURA_SLIM_STAGE1_README.md](FIGURA_SLIM_STAGE1_README.md) |
| Stage 2 | [FIGURA_SLIM_STAGE2_README.md](FIGURA_SLIM_STAGE2_README.md) |
| Stage 3 | [FIGURA_SLIM_STAGE3_README.md](FIGURA_SLIM_STAGE3_README.md) |
| Stage 4 | [FIGURA_SLIM_STAGE4_README.md](FIGURA_SLIM_STAGE4_README.md) |
| Stage 5 | [FIGURA_SLIM_STAGE5_README.md](FIGURA_SLIM_STAGE5_README.md) |
| Stage 6 | [FIGURA_SLIM_STAGE6_README.md](FIGURA_SLIM_STAGE6_README.md) |
| Stage 7 | [FIGURA_SLIM_STAGE7_README.md](FIGURA_SLIM_STAGE7_README.md) |
| Stage 8 | [FIGURA_SLIM_STAGE8_README.md](FIGURA_SLIM_STAGE8_README.md) |
| Stage 9 | [FIGURA_SLIM_STAGE9_README.md](FIGURA_SLIM_STAGE9_README.md) |
| Stage 10 | [FIGURA_SLIM_STAGE10_README.md](FIGURA_SLIM_STAGE10_README.md) |

## Важная техническая история UV
Stage 9 README прямо фиксирует восстановление UV-координат 12 базовых Figura Slim кубов из `Alice_Ronova.bbmodel`. Stage 10 унаследовал эту основу и оставил две встроенные текстуры 2048×2048 без изменений. Это объясняет замечание пользователя о повторном использовании Alice UV. Это историческая запись, а не рекомендуемая основа для следующих работ.

## Stage 10 — фактическая контрольная точка
- В README Stage 10 указаны Figura Format 4.10 и 74 кубических элемента.
- Указаны сохранение UUID элементов, шести корневых групп, pivots, порядка детей и членства в группах.
- В README указаны две встроенные текстуры 2048×2048, оставленные без изменений относительно Stage 9.
- Статические проверки JSON, размеров кубов, UV-границ и texture slots описаны как пройденные.
- README отдельно предупреждает, что визуальная проверка в Blockbench не была завершена.
- После открытия Stage 10 пользователь сообщил, что переходы выглядят как сборка из блоков, и отверг повторное использование Alice UV и низкую фактическую детализацию.

## Статус следующего этапа
Stage 11 ещё не реализован. Его задача — исправить цельность человеческой формы и построить независимую UV/texture основу 2048×2048. См. [NEXT_STAGE.md](NEXT_STAGE.md).

## Stage 11 preparation — Magnific texture exploration (not accepted as production)
- Imported `Ronovaref.png` into Magnific Personal and generated two free 1024×1024 drafts.
- Saved in `texture_drafts/stage11/` with an explanatory README.
- Main body/clothing concept has imperfect panels and needs substantial cleanup; accessory concept is too ornate and may contain unreferenced motifs.
- Neither image uses the model's UV map. They are not import-ready and are not the final requested 2048×2048 textures.
- Magnific Free currently allows Auto 1K generation only; 2K generation and Magnific upscale are plan-gated.


## Magnific drafts — rejected by user review
The user reviewed the main body/clothing draft (`1lEkx6mr4r`) and found that it does not match `Ronovaref.png` in quality or visual content. The main atlas is generic panel-like clothing art with ungrounded costume details. Both main and accessory drafts are rejected experiments. They remain in the repo only to preserve history and must not be treated as approved or production-ready.

## Canonical reference quality correction — 2026-12-31
- The repository's new `Ronovarefbest.png` was added to `main` and reviewed.
- Verified PNG dimensions: 1774×887 px; 1,935,000 bytes.
- The previous `Ronovaref.png` was only 192×96 px and is deprecated as the primary visual source.
- `Ronovarefbest.png` is a composite sheet containing larger character views and detail/panel sections, making it substantially more useful for accurate shape, hairstyle, face and costume reconstruction.
- All new generation and modeling should follow `Ronovarefbest.png`, not the old file. The rejected Magnific 1K drafts remain rejected and should not be recycled as source artwork.


## Stage 11 — new reference and model audit
- Registered the new high-resolution reference `Ronovarefbest.png` as the sole art source and saved a reusable Magnific character asset `Ronova`.
- Inspected the Stage10 `.bbmodel`: 74 cubes, six original root groups, no embedded animations, two embedded 2048×2048 textures.
- Discovered that the Stage10 head UV still uses a 64×64-style layout scaled inside the 2048 canvas. The resolution alone did not provide true 2048 detail.
- Identified six unsupported horn cubes and four separated upper-garment cup cubes as geometry that must be corrected against the new reference.
- Identified a 0.15-unit sleeve-to-torso gap at the shoulders; adjust the fit without changing movement pivots.
- No Stage11 geometry or final texture has been approved yet; all edits must be made only after the new UV strategy is ready.


## Stage 11 — reference geometry and UV reconstruction checkpoint
- Rebuilt from `Ronovarefbest.png` only.
- Removed six horn-like cubes not supported by the reference and four separate upper-bodice cup cubes; refit both sleeve layers to overlap the torso at the shoulder line.
- Preserved all remaining element UUIDs and the six original root-group UUIDs/pivots; current model contains 64 cubes.
- Created two new independent 2048×2048 texture atlases: main body/clothing (198 face islands at 28 texels per model unit) and details/hair/accessories (186 islands at 36 texels per model unit).
- Reassigned all 384 cube faces to new, non-overlapping UV islands; static checks found zero overlap, zero out-of-bounds UV and no missing texture assignment.
- Both textures are embedded in the `.bbmodel` and also stored as standalone PNG files.
- No embedded animations were added or modified; external Figura Slim movement/Punch remain untouched.
- Status remains technical checkpoint pending visual Blockbench review.

## Stage 11 — latest body-profile refinement
- Removed four experimental side blend cubes after an approximate front projection showed unwanted flared protrusions.
- Replaced the wide torso shell with six overlapping body profiles: 5.4 upper, 5.0 chest, 4.4 under-chest, 3.4 waist, 3.5 lower waist, 4.7 hip units. Fitted bodice panels, piping and belt were narrowed to follow the waist.
- Model currently contains 68 cubes and retains the six original root Figura groups and pivots.
- Chain link elements still sit along the left-front skirt edge as the reference indicates, but their separate UV faces are placed in a dedicated hardware block at the far-right of the secondary 2048 atlas.
- Saved a faithful 1K reference texture-sheet study derived from `Ronovarefbest.png`; it guides material motifs but is not a production texture.


## Stage 11 — latest texture cleanup
- Added small silver cross insignia to the legwear/boot overlay from details visible in the new reference sheet.
- Kept chain UV faces in a separate dedicated hardware UV strip; all 24 chain faces remain outside the skirt UV regions.
- Rebuilt both embedded 2048 atlases and their standalone PNG files in the latest model commit.
- Latest static validation: 68 cubes, 408 faces, 0 missing UVs, 0 invalid bounds, 0 overlapping UV pairs, 0 chain faces outside their reserved area, six original root groups preserved, no embedded animations changed/added.


## Final structural check
The outliner was cleaned after detecting stale child UUID references from removed Stage10 shells. Latest verification confirms: every group child points to a live element, every element belongs to a root group, 6 original group UUIDs/pivots remain, 68 cubes / 408 faces, 0 missing or out-of-bounds UVs, 0 overlapping UV pairs, all 24 chain faces remain in the dedicated hardware UV strip, and embedded texture PNGs byte-for-byte match the standalone 2048 PNGs. This remains a technical checkpoint, not a Blockbench-render-approved final.

## Stage 11 — organic geometry and 3D accessory pass
- Current model reached 105 cube elements while preserving six Figura root groups and pivots.
- Replaced one-piece sleeve shells with separate upper/lower shells; added small contour bevels and two bodice side panels.
- Added four raised skirt pleat panels and front/rear hem bands.
- Split rear hair curtain into left/right inner locks plus a centre lock, and added a central fringe lock.
- Replaced solid belt buckle block with five-part frame and pin.
- Replaced four flat chain blocks with four hollow 3D rings made from 16 individual bars; brought the rings closer so they form a continuous draped chain.
- Added raised silver cross insignia on both boot fronts.
- Kept 2×2048×2048 atlases; 630 face UVs checked, 0 overlaps and 0 out-of-bounds. Embedded/standalone texture files match exactly.
- No animation clips added; external Figura movement/Punch remains unchanged. Visual Blockbench/game review still pending.

## Stage 11 — latest reference-fit corrections
- Replaced the solid 9×9×9 `HatLayer` shell with a thin crown cap so the head face is not covered; crown UVs moved to a dedicated hair area in the 2048 details atlas.
- Removed mirrored right-side bow loop and ornament; added one long left ribbon tail with a dedicated elongated UV layout, matching the asymmetric accessory in the canonical reference.
- Extended both black legwear shells from ankle to skirt hem and added separate 3D soles. Kept raised cross insignia as separate 3D elements.
- Shifted the four chain rings toward the viewer so they sit on the skirt surface rather than being buried behind the cloth.
- Repacked the main 2048 atlas for the revised legwear and soles; repainted both embedded/standalone maps at 2048×2048.

## Final geometry and UV pass — latest
- Current Stage11 model has 106 cubes across the original six root groups. Original pivots remain intact; no animation clips were added/changed.
- Shoulder transition refined: upper torso profile widened to 6.7 units, chest to 5.3, while under-chest / waist / lower waist / hip remain tapered. Upper sleeves are 3.8 units wide, lower sleeves 3.2, with reduced depth; arm root pivots unchanged.
- Black legwear reaches the skirt hem on both legs; two separate 3D boot soles are in place. Raised cross bars remain separate geometry.
- `HatLayer` was replaced with a shallow crown cap, exposing the face below the bangs. Hair bow remains asymmetric and has one left ribbon tail with separate UVs.
- Main and detail atlases are both 2048×2048; embedded PNG data exactly matches standalone PNG files. All 636 face UVs are assigned, in bounds and non-overlapping; six root groups, no stale references, no ungrouped cubes. All 24 chain face islands remain in the dedicated hardware area of the detail atlas.
- The 3D preview file is an approximate programmatic cube projection, not a Blockbench or in-game render. Visual inspection in the actual Figura/Blockbench renderer remains outstanding.


## Stage 11 — continuous bodice and asymmetrical hair pass
- Added continuous upper and lower bodice base shells behind the existing lapels, side panels and center panel, closing gaps that previously exposed the body base.
- The torso base remains dark charcoal under clothing surfaces.
- Reduced the crown cap thickness/extent and reshaped the fringe to be asymmetric: longer left sweep and shorter right section with an adjusted center lock.
- Broadened the four skirt pleat panels to form cloth folds rather than narrow red bars.
- Rebuilt both 2048×2048 atlases. Current model has 108 cubes and 648 faces; main atlas 348 islands at 20 px/unit, detail atlas 204 non-chain islands at 24 px/unit and 96 chain islands at 22 px/unit in a dedicated bottom strip.
- Latest read-back validation: 0 missing UVs, 0 out-of-bounds UVs, 0 intersections, 0 wrong texture slots, 0 invalid cube dimensions, no stale hierarchy references, no ungrouped elements. Six root UUIDs/pivots preserved. Embedded and standalone textures match exactly.
- Existing approximate preview images are from an earlier 106-cube state and are not current. Actual Blockbench and Figura game validation remains outstanding.


## Latest texture/UV density and material pass (2026-12-31)
- Main atlas now separates pale skin, near-black garment, burgundy skirt lining, sleeve/cuff trims, silver piping, ruby belt insert and charcoal legwear using the existing geometry-matched UV faces. No new motifs were added beyond details visible in `Ronovarefbest.png`.
- Secondary atlas was fully re-unwrapped: non-hardware detail surfaces use 44 px per model unit; chain, buckle and boot hardware use 52 px per model unit. Both retain 6 px padding/edge extrusion on a true 2048×2048 canvas.
- Hardware UV stays in the reserved lower-right region; chain remains on the left-front skirt and in front of the skirt surface. Crown cap and asymmetric ribbon tail use dedicated detail islands.
- No Alice UV or rejected Magnific experiments were reused. Both embedded texture data and separate PNGs are kept synchronized.
- The current model remains cube-based Figura geometry; no unsupported mesh primitives were introduced. True visual smoothing beyond overlapping, fitted and angled cube forms requires inspection in the Figura/Blockbench renderer before further geometry edits.


## Stage 12 — replacement of torso cubes with smooth Figura mesh
- Created new branch `ronova-figura-stage12-work`; Stage 11 remains untouched.
- Replaced the cuboid body base, six torso profiles, four side contour pieces and two large bodice base shells with one smooth-shaded mesh in the original Body group.
- Current mesh: `RNV_Torso_Smooth_Mesh`, 24 angular segments × 37 interpolated profile rings = 888 shared vertices and 864 quad faces.
- Mesh profile preserves the broad upper torso/chest, narrower waist, and gradual hip flare with a smooth silhouette. Decorative corset panels, piping, collar and belt remain as separate layers.
- Repacked main UVs including the mesh faces, retained a separate 2048 detail map and dedicated 2048 face map. Hair paint was softened and darkened from the earlier white barcode-like bands to broad silver-lilac locks.
- Latest model has 94 elements (93 cubes + 1 mesh), 1,422 face UV surfaces, 3 textures all 2048×2048.
- GitHub read-back validation: 0 missing/out-of-bounds/overlapping UVs, 0 invalid texture slots or cube dimensions, 0 malformed mesh faces, 0 hierarchy errors or ungrouped elements; all 96 chain face UVs remain in the dedicated hardware strip; all 3 embedded PNGs match the standalone images exactly.
- Original six Figura root group UUIDs and pivots preserved; no arm/leg pivots or animation clips changed. Actual Blockbench/Figura game inspection remains outstanding.


## Final neck-extension verification (latest, authoritative)
- The current `RNV_Torso_Smooth_Mesh` has **38 profile rings × 24 circumferential segments = 912 shared vertices and 888 quad faces**. The tapered neck ring reaches y=23.96 and joins the lower plane of the head, closing the previous neck gap.
- The current model contains 94 elements (93 cubes + 1 mesh) and 1,446 total cube/mesh UV surfaces.
- Mesh-face winding check: 888/888 normals point outward; 0 inward or degenerate faces.
- Fresh GitHub read-back verification: 0 missing UVs, 0 out-of-bounds UVs, 0 overlapping UV rectangles, 0 invalid texture slots, 0 invalid cube dimensions, 0 malformed mesh quads, 0 stale group references, 0 ungrouped elements. All 96 chain-link faces remain in their dedicated lower strip of the detail texture.
- All three model-embedded image data URIs match the standalone PNG files byte-for-byte; each PNG is 2048×2048.
- Six original Figura root group UUIDs/pivots are unchanged. No animation clips or arm/leg pivots were changed.
- This is a structure/UV validation only. The target Blockbench Figura import and in-game idle/walk/Punch tests still need to be performed before visual approval.


## Stage 13 — continuous skirt foundation (2026-12-31)
- Created isolated branch `ronova-figura-stage13-work` from Stage12 commit `c99e53b307aa43ad384a532eb77adafba5f63bdb`; the Stage12 branch itself is unchanged.
- Added the mesh `RNV_Skirt_Foundation_Mesh` under the original Body group: 20 profile rings × 32 circumferential segments, 640 shared vertices and 608 quad faces. It sits as a continuous base layer under the existing front/back panels, side panels, pleats, tiers, lining and hem accents.
- Added `Ronova_Skirt_Foundation_2048_Stage13.png`, a separate original 2048×2048 indexed pixel-art atlas with an independent UV region and texture slot 3. The first three Stage12 textures are preserved byte-for-byte.
- Static validation: 608 outward normals, 0 inward and 0 degenerate; 0 missing UVs; 0 out-of-bounds UVs; 0 incorrect texture slots. Six original root group UUIDs/origins, arm/leg pivots and animation data unchanged.
- The branch is a technical checkpoint only. Blockbench Figura rendering, Figura export and Minecraft idle/walk/Punch remain untested; do not mark the stage final before those checks.
