# Ronova Figura Slim — состояние проекта

## Текущая точка
- Репозиторий: https://github.com/KvielK/RonovaRulerOfDeath
- Техническая контрольная точка Stage 10: `ronova-figura-stage10-silhouette-fit`.
- Commit Stage 10: `506ea63922c004f6fc7d36ea00dbd68dcf5445c1`.
- Модель Stage 10: `Ronova_Figura_Slim_Stage10.bbmodel`.
- Главный художественный референс: `Ronovaref.png`.
- Новая рабочая ветка процесса Stage 11: `ronova-figura-stage11-work`.

## Статус Stage 10
Stage 10 сохранён как техническая контрольная точка, но пользователь НЕ принял его визуально. Замечания пользователя:
- Переходы между частями тела выглядят собранными из отдельных блоков, а не как цельная человеческая фигура.
- UV-обёртка базовых элементов унаследована от Alice_Ronova.bbmodel; пользователь запрещает использовать эту UV-развёртку.
- Пользователю не подходит уровень детализации 64×64. Целевой стандарт — полноценная детализация на текстуре 2048×2048.

В Stage 10 были две текстуры 2048×2048, но сам размер файла не отменяет проблему унаследованной UV-схемы и недостаточной фактической детализации. Нельзя выдавать холст 2048×2048 с растянутым или низкодетализированным содержимым за выполненное требование.

## Неприкосновенные требования
- Использовать `Ronovaref.png` как единственный главный художественный референс; не подменять его случайными генерациями или стилистическими догадками.
- `Alice_Ronova.bbmodel` не использовать как источник геометрии, UV-координат, текстурной обёртки или рисунка текстур. Файл остаётся в репозитории только как исторический артефакт; его наличие не означает разрешение повторно использовать его содержимое.
- Создать собственную UV-развёртку для Роновы. Целевое разрешение каждой основной текстуры — 2048×2048; детализация должна быть действительно авторской в этом разрешении, а не простым апскейлом 64×64.
- Персонаж — стилизованная женская фигура Minecraft Figura Slim: объёмная, цельная, с читаемой анатомией. Одежда должна естественно повторять форму и иметь продуманные слои, не превращаясь в плоскую оболочку. Без сексуализации.
- Плавные визуальные переходы: шея/плечи, плечи/руки, грудная клетка/талия/бёдра, ноги/обувь. Избегать эффекта конструктора и резких стыков отдельных коробок.
- Не добавлять кубы ради количества. Каждый элемент должен улучшать силуэт, форму, материал или конструкцию одежды.
- Сохранять Figura Slim rig, корневые группы, pivots, иерархию и UUID там, где это совместимо с необходимой правкой геометрии.
- Не менять существующие базовые анимации, механику движения или внешний Punch setup. В Stage 10 встроенных animation clips нет; движение остаётся внешним.
- Делать крупные, визуально законченные этапы, а не отправлять файл после каждого мелкого изменения.

## Правило приоритета
Замечания пользователя в этом файле имеют приоритет над устаревшими описаниями Stage 1–10. Старые README описывают историю, а не разрешение повторять отвергнутые решения.

## Magnific texture exploration (2026-12-31)
- `Ronovaref.png` was imported into Magnific Personal as the visual design reference.
- Two zero-credit exploratory images were generated and committed under `texture_drafts/stage11/`: `main_body_clothing_atlas_1k.jpg` and `accessory_overlays_atlas_1k.jpg`.
- Both are 1024×1024 drafts, not final 2048×2048 production textures, and neither is mapped to the model's UVs.
- Main draft needs cleanup and validation; accessory draft contains ornamental motifs that may not belong to the canonical reference.
- Magnific Free currently blocks 2K generation and its upscaler. Do not use external upscaling as a fake substitute for real 2K detail. Revisit when the working UV layout exists and 2K capability is available.


## User review of Magnific drafts — rejected
The user reviewed the main atlas (`1lEkx6mr4r`) and said it does not match the canonical reference in quality or fidelity. Treat BOTH generated atlases as rejected experiments, not an approved art direction. The main result is a generic sheet of clothing-like fragments and invented costume details; retaining the palette alone is not sufficient. Do not continue or reproduce this visual approach. Return to `Ronovaref.png` and derive all visible design features directly from it. The small 192×96 reference only limits micro-detail recovery; it does not justify inventing unrelated costume pieces. If necessary, request a higher-resolution reference or make a faithful manual reference breakdown before generating more.

## Canonical reference update — 2026-12-31
- New canonical high-resolution visual reference: [`Ronovarefbest.png`](https://github.com/KvielK/RonovaRulerOfDeath/blob/main/Ronovarefbest.png) from the repository `main` branch.
- Verified PNG dimensions from its IHDR: **1774×887 px**, file size **1,935,000 bytes**.
- The previous `Ronovaref.png` is **192×96 px** and is deprecated as the primary reference. Do not use it for further generation when `Ronovarefbest.png` is available.
- The new reference is a composite character sheet: detailed character views on the right and separate visual/detail panels on the left. Use the character views for silhouette, face, hair and costume; use the left panels to inspect specific clothing/material details. Crop regions for focused generation rather than feeding the whole collage indiscriminately when detail fidelity matters.
- The new reference is about **85× the pixel count** of the old image. It is a strong source for character identity and visible costume construction, but its 1774×887 composite format does not itself supply an exact 2048×2048 model UV map or prove that every micro-detail can be recovered.


## Stage 11 reference and geometry audit
The canonical reference has been replaced by `Ronovarefbest.png` (1774×887). A detailed feature breakdown is in `STAGE11_REFERENCE_BREAKDOWN.md`. The reference is also registered in Magnific's library as the reusable character asset `Ronova`. Stage 10's current 2048 textures must not be retained as production UV: its head uses a 64×64-style UV layout scaled into a 2048 canvas, and the rest of its atlas inherits the same rejected old mapping. The new UV must be authored from zero.


## Stage 11 — current technical checkpoint
- File: `Ronova_Figura_Slim_Stage11.bbmodel`.
- New independent textures: `Ronova_Main_Shell_2048_Stage11.png` and `Ronova_Details_2048_Stage11.png`, both 2048×2048 and also embedded in the model.
- 64 cube elements remain; six original root Figura groups, UUIDs and pivots are preserved.
- 6 unsupported horn cubes and 4 separate bodice cup cubes were removed; sleeve shells were fitted inward to overlap the torso at the shoulder seam.
- All 384 face UVs were rebuilt from scratch. Main atlas has 198 islands at 28 px/model-unit; detail atlas has 186 islands at 36 px/model-unit. Static rectangle-intersection tests: zero overlaps, zero out-of-bounds faces, zero missing faces.
- No animation clips were added; Figura movement and Punch remain external.
- Status: technically validated checkpoint, NOT visually approved in Blockbench yet. Do not call Stage 11 finished until front, rear, side and three-quarter views have been inspected and adjusted.


## Latest Stage 11 refinement
- Current torso is a six-section overlapping profile, not a single rectangular shell: upper width 5.4, chest 5.0, under-chest 4.4, waist 3.4, lower waist 3.5, hip 4.7 model units. The waist is now substantially narrower than both chest and hips.
- Four experimental side-blend cubes were removed after their blockout preview showed unwanted flared protrusions. The profile uses only gently overlapping sections; the bodice front panels and belt were narrowed to follow the waist.
- Chain link geometry remains at the left-front skirt edge as intended by the reference, but its 24 UV face islands are now in a reserved hardware block at the far right of the details atlas (x 1536–2000, y 1536–1622), away from skirt UV islands.
- A new-reference Magnific 1K texture-sheet study is saved under `reference_materials/`. It closely follows the original material sheet and is for direct material matching only; it is not a production atlas and does not replace the two 2048 maps.
- Current model contains 68 cubes and six original root groups. All texture atlases remain 2048×2048. The previous UV layout from Alice and the rejected old Magnific drafts remain excluded.


## Latest texture refinement (Stage 11)
- Rebuilt the main 2048 atlas with source-matched pale skin, ruby eyes, dark charcoal/burgundy fabric, lilac hair panels and subtle tailored seam accents.
- Added small silver cross insignia to the front UV islands of the lower legwear/boot overlay, matching visible cross accents in `Ronovarefbest.png`.
- Kept Chain_Link_01–04 UVs in their own reserved hardware strip on the details atlas (x 1536–2000, y 1536–1622). This is separate from all skirt islands; validation reports 24/24 chain faces in that region and zero UV intersections.
- Both 2048 textures are embedded in the latest `.bbmodel` and also stored as separate PNGs. No 1K image is used as the production texture.


## Final structural check
The outliner was cleaned after detecting stale child UUID references from removed Stage10 shells. Latest verification confirms: every group child points to a live element, every element belongs to a root group, 6 original group UUIDs/pivots remain, 68 cubes / 408 faces, 0 missing or out-of-bounds UVs, 0 overlapping UV pairs, all 24 chain faces remain in the dedicated hardware UV strip, and embedded texture PNGs byte-for-byte match the standalone 2048 PNGs. This remains a technical checkpoint, not a Blockbench-render-approved final.

## Latest organic geometry pass — verified
- Current model `Ronova_Figura_Slim_Stage11.bbmodel`: **105 Figura cubes**, 6 original root groups and unchanged pivots.
- Replaced single full-length sleeve shells with separate upper shoulder and lower forearm 3D volumes.
- Added narrow body contour bevels and split the front bodice into centre and two shaped side panels to follow the waist instead of one flat rectangular bib.
- Added four raised front skirt pleat panels and continuous front/rear hem bands.
- Split the rear hair curtain into two inner locks plus a new central lock, closing the rear centre gap; a centre bang lock adds a natural overlap at the fringe.
- Replaced the single buckle block with a five-part metal frame and centre pin.
- Replaced flat chain blocks with four hollow rectangular chain rings, built from 16 individual 3D bars; rings were tightened so they touch as one draped chain.
- Added 3D silver cross insignia to both boot fronts (4 bars total).
- Two embedded and standalone textures remain 2048×2048. Texture names match their standalone PNG filenames.
- Final static validation after the latest commit: 630 faces, 0 missing UVs, 0 out-of-bounds UVs, 0 UV overlaps, 0 ungrouped elements, 0 stale group references. Embedded textures byte-for-byte match the standalone PNGs.
- No animation clips added; original Figura root UUIDs and pivots retained. Actual Blockbench and in-game visual review is still outstanding.


## Latest continuation pass — legwear, open face and asymmetrical bow
- Model now contains 106 cube elements across the same six Figura root groups; original group UUIDs/pivots and external movement hierarchy are unchanged.
- Removed the solid `HatLayer` head shell that obscured the face and replaced it with a thin `RNV_Hair_Crown_Cap` top shell. The central face area below the bangs is now open.
- Hair accessory corrected to the one-sided arrangement shown in `Ronovarefbest.png`: removed mirrored right bow loop and duplicate right ornament, kept left loop and central knot, added one long left ribbon tail with six dedicated UV islands.
- Extended right/left black legwear shells from ankle to skirt hem; no exposed-skin band remains above the legwear. Added separate 3D soles to both boots. Raised silver cross bars remain separate 3D geometry.
- Chain bars remain moved forward onto the skirt surface and their UVs remain in a dedicated hardware area of the details atlas.
- Repacked main-shell UVs after the legwear/sole changes and moved the crown to its own islands in the details atlas. Both textures remain 2048×2048 and embedded with matching standalone PNG files.
- A programmatic 3D blockout image is stored at `previews/Stage11_Organic_3D_Render_Approx.png`; it is an approximate cube projection, not a Blockbench or in-game render.


## Final geometry and UV pass — latest
- Current Stage11 model has 106 cubes across the original six root groups. Original pivots remain intact; no animation clips were added/changed.
- Shoulder transition refined: upper torso profile widened to 6.7 units, chest to 5.3, while under-chest / waist / lower waist / hip remain tapered. Upper sleeves are 3.8 units wide, lower sleeves 3.2, with reduced depth; arm root pivots unchanged.
- Black legwear reaches the skirt hem on both legs; two separate 3D boot soles are in place. Raised cross bars remain separate geometry.
- `HatLayer` was replaced with a shallow crown cap, exposing the face below the bangs. Hair bow remains asymmetric and has one left ribbon tail with separate UVs.
- Main and detail atlases are both 2048×2048; embedded PNG data exactly matches standalone PNG files. All 636 face UVs are assigned, in bounds and non-overlapping; six root groups, no stale references, no ungrouped cubes. All 24 chain face islands remain in the dedicated hardware area of the detail atlas.
- The 3D preview file is an approximate programmatic cube projection, not a Blockbench or in-game render. Visual inspection in the actual Figura/Blockbench renderer remains outstanding.


## Latest continuation — continuous bodice, asymmetrical hair and 2048 repaint
- Current Stage 11 file contains **108 cubes / 648 face UVs** across the original six root Figura groups. Their UUIDs and pivots match Stage 10.
- Added `RNV_Bodice_Base_Front` and `RNV_Bodice_Base_Waist` as continuous black garment under-panels. They close the gaps between the center/side bodice details and prevent pale body material showing through the upper outfit.
- Hair: reduced the broad top cap, reshaped the fringe asymmetrically (longer left sweep, shorter right side), and adjusted the center lock. The one-sided burgundy bow and long left ribbon remain.
- Skirt: broadened four pleat panels so they read as layered cloth folds instead of narrow red rods.
- Repainted and re-embedded two true 2048×2048 maps. Main atlas has 348 face islands at 20 px/model unit; detail atlas has 300 face islands (204 non-chain at 24 px/unit plus 96 chain faces at 22 px/unit). The chain faces are isolated in the lower detail strip.
- Latest static checks from GitHub source: 648 faces, 0 missing UV, 0 invalid bounds, 0 overlaps, 0 invalid texture slots, 0 invalid cube dimensions, 0 stale group references, 0 ungrouped elements. All 96 chain face UVs are in their dedicated region. Embedded PNGs exactly match standalone files.
- The 1K Magnific texture-sheet study is reference guidance only; production remains the two 2048 maps. The previous generated drafts are still rejected.
- The preview images in `previews/` predate this latest 108-cube pass and must not be used as evidence of its current appearance. No actual Blockbench-rendered approval has been performed yet.


## Latest texture/UV density and material pass (2026-12-31)
- Main atlas now separates pale skin, near-black garment, burgundy skirt lining, sleeve/cuff trims, silver piping, ruby belt insert and charcoal legwear using the existing geometry-matched UV faces. No new motifs were added beyond details visible in `Ronovarefbest.png`.
- Secondary atlas was fully re-unwrapped: non-hardware detail surfaces use 44 px per model unit; chain, buckle and boot hardware use 52 px per model unit. Both retain 6 px padding/edge extrusion on a true 2048×2048 canvas.
- Hardware UV stays in the reserved lower-right region; chain remains on the left-front skirt and in front of the skirt surface. Crown cap and asymmetric ribbon tail use dedicated detail islands.
- No Alice UV or rejected Magnific experiments were reused. Both embedded texture data and separate PNGs are kept synchronized.
- The current model remains cube-based Figura geometry; no unsupported mesh primitives were introduced. True visual smoothing beyond overlapping, fitted and angled cube forms requires inspection in the Figura/Blockbench renderer before further geometry edits.


## Stage 12 smooth-body checkpoint (authoritative current state)
- Active branch: `ronova-figura-stage12-work`. Stage 11 remains unchanged as the rollback checkpoint.
- Active model: `Ronova_Figura_Slim_Stage12.bbmodel`.
- The cube torso stack was replaced by one Figura `type: mesh` element `RNV_Torso_Smooth_Mesh`, with `shading: smooth`, 888 shared vertices and 864 quad faces. The mesh has 24 angular segments and 37 Catmull–Rom interpolated profile rings.
- This removes the `Body` base cube, six `RNV_Torso_Profile_*` cubes, four `RNV_Torso_Contour_*` cubes, and two large rectangular `RNV_Bodice_Base_*` shells. The decorative corset panels, lapels, collar, belt, sleeves, skirt and accessories remain separate details.
- The smooth mesh is a child of the original `Body` group. All six root group UUIDs and pivots remain unchanged; arms and legs pivots untouched; no animation clips added or changed. External Figura movement and Punch setup are not edited.
- Current model has 94 elements: 93 cubes plus one smooth torso mesh; 1,422 cube/mesh face UV surfaces.
- Three independent textures remain 2048×2048: main body/mesh/clothing, detail hair/hardware and dedicated face atlas. Latest main density 28 px/model-unit, details 44, chain 22; face front island 1152×1152.
- Hair texture was revised to muted silver-lilac with fewer, broader irregular highlights. The latest standalone PNGs and model-embedded image data URIs match byte-for-byte.
- Static read-back checks from GitHub: 0 missing UVs, 0 out-of-bounds UVs, 0 overlapping islands, 0 invalid texture slots, 0 invalid cube dimensions, 0 malformed mesh faces, 0 bad hierarchy references, 0 ungrouped elements; all 96 chain faces remain in dedicated detail region; six root UUIDs/pivots unchanged.
- Visual approval in target Blockbench/Figura and in-game movement test are still outstanding. Do not call the stage final until the actual runtime is checked.


## Final neck-extension verification (latest, authoritative)
- The current `RNV_Torso_Smooth_Mesh` has **38 profile rings × 24 circumferential segments = 912 shared vertices and 888 quad faces**. The tapered neck ring reaches y=23.96 and joins the lower plane of the head, closing the previous neck gap.
- The current model contains 94 elements (93 cubes + 1 mesh) and 1,446 total cube/mesh UV surfaces.
- Mesh-face winding check: 888/888 normals point outward; 0 inward or degenerate faces.
- Fresh GitHub read-back verification: 0 missing UVs, 0 out-of-bounds UVs, 0 overlapping UV rectangles, 0 invalid texture slots, 0 invalid cube dimensions, 0 malformed mesh quads, 0 stale group references, 0 ungrouped elements. All 96 chain-link faces remain in their dedicated lower strip of the detail texture.
- All three model-embedded image data URIs match the standalone PNG files byte-for-byte; each PNG is 2048×2048.
- Six original Figura root group UUIDs/pivots are unchanged. No animation clips or arm/leg pivots were changed.
- This is a structure/UV validation only. The target Blockbench Figura import and in-game idle/walk/Punch tests still need to be performed before visual approval.


## Stage 13 — continuous skirt foundation mesh (2026-12-31)
- Isolated work on `ronova-figura-stage13-work`; Stage12 remains available unchanged on `ronova-figura-stage12-work`.
- Model: `Ronova_Figura_Slim_Stage13.bbmodel` (95 elements total: 94 cubes + 2 meshes).
- Added `RNV_Skirt_Foundation_Mesh` under the original `Body` root. Topology: 20 profile rings × 32 circumferential segments = **640 shared vertices, 608 quad faces**.
- The mesh is a continuous underlayer below the existing layered skirt; all prior skirt panels, pleats, tiers, lining, hem bands, chain and silver details remain present.
- Added a fourth independent native-size texture `Ronova_Skirt_Foundation_2048_Stage13.png`, **2048×2048**, indexed pixel-art PNG. It uses its own UV region (x 128–1920, y 220–1920) and texture slot 3; it is not an upscale.
- Original three embedded textures remain byte-identical to Stage12. Chain hardware remains on its original details map and dedicated reserved UV area.
- Static checks: 640 vertices, 608 faces, 608 outward / 0 inward / 0 degenerate normals, 0 missing new-face UVs, 0 out-of-bounds new-face UVs, 0 incorrect texture slots. Six original root groups and origins preserved; arm/leg pivots unchanged; embedded animation data unchanged.
- **Not visually approved yet:** genuine Blockbench Figura import/render, Figura export and Minecraft idle/walk/Punch tests still need to be done. Static validation is not a substitute for runtime inspection.
