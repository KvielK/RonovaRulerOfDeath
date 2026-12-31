# Stage 11 — цельная человеческая форма и независимая UV 2048×2048

## Цель
Сделать существенный визуальный шаг от технической заготовки к цельному, узнаваемому персонажу Ронове. Модель должна восприниматься как один стилизованный человеческий силуэт, а не как набор прямоугольных деталей.

## 1. Геометрия и силуэт
- Начинать с проверки Stage 10 относительно `Ronovaref.png`, но не считать геометрию Stage 10 неприкосновенной.
- Переработать переходы между шеей, плечами, верхом рук, грудной клеткой, талией, бёдрами и ногами.
- Убрать резкие ступеньки, щели, чрезмерно отдельные оболочки и видимые стыки, создающие эффект конструктора.
- Использовать только те геометрические элементы и примитивы, которые корректно поддерживаются выбранным Figura/Blockbench форматом.
- Одежда должна иметь естественную посадку по силуэту, объём и аккуратные слои. Не делать её висящей прямоугольной оболочкой или набором случайных пластин.
- Сохранять характерные детали и узнаваемый дизайн референса. Не добавлять декоративные элементы без опоры на референс.
- Не наращивать число кубов как самоцель.

## 2. Полностью независимая UV-развёртка
- Не копировать, не масштабировать и не адаптировать UV-координаты из `Alice_Ronova.bbmodel`.
- Не использовать Alice как донор текстурной обёртки, рисунка, UV-островов или раскладки.
- Построить собственную UV-развёртку Роновы под текущую геометрию. Проверить швы и растяжение на всех основных проекциях.
- Целевой размер основной текстуры — 2048×2048. Любые дополнительные основные атласы также должны быть 2048×2048.
- Заполнять текстуру настоящими деталями в масштабе 2048×2048: не увеличивать изображение 64×64 и не считать сам размер PNG доказательством качества.
- Учитывать достаточный padding между островами, читаемость мелких деталей и отсутствие bleeding на швах.
- Проверить размеры файлов фактически, а также соответствие UV-координат границам 2048×2048.

## 3. Текстуры и плагины
- Magnific можно применять для вспомогательных материалов, покраски или визуальных вариантов, если это действительно помогает. Не использовать генерацию как замену корректной UV-развёртке.
- fal сейчас подключён, но его аккаунт сообщает об исчерпанном балансе; не пытаться загружать файлы или запускать генерации до восстановления доступа. Не просить оплату без необходимости.
- Любой сгенерированный материал нужно привести к конкретной UV-развёртке вручную и проверить на модели.

## 4. Сохранение Figura и анимаций
- Сохранить модельный формат Figura и совместимость с Minecraft Figura Slim.
- Сохранить исходную rig/hierarchy, корневые группы, pivots и UUID, насколько это возможно без ущерба для исправления формы.
- Не переписывать, не удалять и не переопределять базовые анимации.
- Не менять внешний Punch setup или механику движения.
- Сравнить структуру до и после: группы, UUID, pivots, порядок детей, texture slots и наличие/отсутствие animation data.

## 5. Контроль качества перед выдачей
- Проверка JSON и структуры .bbmodel.
- Проверка положительных размеров геометрии и UV-координат в пределах 2048×2048.
- Подтверждение реального разрешения всех текстур и того, что рисунок не является апскейлом 64×64.
- Проверка швов UV и растяжений.
- Визуальная проверка спереди, сзади, сбоку и в трёхчетвертном ракурсе в Blockbench с Figura Format.
- Проверка посадки одежды и отсутствия резких переходов/стыков.
- Проверка неизменности базовой rig и внешнего анимационного/Punch workflow.
- Передавать пользователю только крупный, связный апдейт с моделью, необходимыми текстурами и кратким changelog.

## Условие приёмки
Пользователь должен увидеть цельного, узнаваемого персонажа с естественными переходами формы и действительно детализированной собственной текстурой 2048×2048. Формально корректный JSON или большое число кубов сами по себе не означают, что Stage 11 готов.

## Existing Magnific drafts
- Review `texture_drafts/stage11/main_body_clothing_atlas_1k.jpg` and `texture_drafts/stage11/accessory_overlays_atlas_1k.jpg` as visual exploration only.
- These are 1024×1024 and not UV-aligned; do not apply directly to the model.
- Main draft's body/clothing panels need cleanup and selection; addon atlas is overly ornate and may invent details. Preserve only motifs supported by `Ronovaref.png`.
- Production texture creation remains blocked on designing the new independent UV layout and access to true 2K output. Do not upscale the 1K drafts and claim compliance.


## Rejection from user review — 2026-12-31
The user opened the main Magnific result and judged it not to match the reference at all, especially in quality. Both texture drafts are now rejected experiments. Do not use them as the basis for the production texture, style guide, UV mapping or geometry. The main draft became generic clothing-panel art with invented details. A new attempt must first create a precise reference breakdown based only on visible `Ronovaref.png` details, then generate one small, tightly controlled visual test; inspect fidelity before any further generation. Do not generate a batch of full atlases until the visual direction is demonstrably faithful.

## Canonical reference replacement
- Use [`Ronovarefbest.png`](https://github.com/KvielK/RonovaRulerOfDeath/blob/main/Ronovarefbest.png) from `main` as the primary and authoritative art reference. Its verified dimensions are 1774×887 px.
- The old `Ronovaref.png` is only 192×96 px; it is deprecated and must not drive future texture generation or detail decisions.
- The new sheet includes large character views and separate detail/panel regions. For Magnific, use a selected crop of the relevant original region as the reference when generating hair, face, clothing or accessory materials. Do not ask the model to reinterpret the entire sheet as a new costume.
- Distinguish intentional voxel/pixel-art rendering from actual low-resolution source quality. Preserve the blocky Minecraft Figura style without introducing generic fantasy details.
- The new source improves visual fidelity substantially, but final production texture work still requires a custom independent UV layout and manual mapping. Do not call the composite image itself a UV atlas unless verified against the `.bbmodel` UV coordinates.


## Exact reference breakdown and Stage10 audit
Read `STAGE11_REFERENCE_BREAKDOWN.md` before making geometry or texture changes. The new source shows no horns; Stage10 has six `RNV_Horn_*` cubes to remove. Stage10's four separate `RNV_Corset_Cup_*` pieces should be consolidated into one continuous fully clothed bodice surface. Correct the small shoulder gap by fitting sleeve layers into the torso upper shell without altering arm pivots. Most importantly, discard all previous UV coordinates: Stage10's 2048 canvas still contains a 64×64-style head UV layout and earlier inherited mapping. Build a completely new layout and genuine 2048 detail.


## Stage 11 implementation checkpoint — current
The first reference-based reconstruction is saved as `Ronova_Figura_Slim_Stage11.bbmodel` with two embedded 2048×2048 textures and matching standalone PNGs. It contains 64 cubes and six preserved root groups. Six unsupported horn pieces and four split upper-bodice cup pieces have been removed, shoulder sleeve shells now overlap the torso shell, and all 384 face UVs have been independently repacked across two atlases. Static validation confirms zero UV overlaps, zero out-of-bounds/missing faces, positive cube dimensions and no animation data changes.

### Remaining work before delivery
1. Open the model in Blockbench with Figura Format and inspect front, three-quarter, side and rear views. Static JSON validation is not a substitute for a rendered model check.
2. Check face orientation and eye placement on the head, including that the north face is the visible front face and the bangs overlay it correctly.
3. Check that the sleeve/torso join, collar, lapels and skirt tiers do not clip or leave gaps.
4. Review hair volume and the bow placement against `Ronovarefbest.png`; do not add horns or unrelated accessories.
5. Refine materials only where the rendered result needs it. Keep the true 2048 atlases and independent UV mapping.
6. Check Figura export and in-game movement, preserving external Punch and base movement.

Do not label this checkpoint final until those visual checks are complete.

## Latest body and UV refinement
The torso now uses six gently overlapping profiles with widths 5.4 → 5.0 → 4.4 → 3.4 → 3.5 → 4.7 units from upper torso through chest, under-chest, waist, lower waist and hips. Four experimental protruding side-blend pieces were removed after a blockout check showed they looked like flared wings. The front bodice, waist panel, piping and belt were narrowed to fit the new contour. Continue preserving a clear narrow waist without adding decorative cubes.

The four chain-link cubes remain physically on the left-front skirt edge as shown in the reference, but all 24 of their UV face islands now live in a reserved hardware block on the far-right of the details atlas, separate from skirt islands. Do not repack them into the skirt area.

A faithful 1K material-sheet study from the new reference is saved at `reference_materials/Ronova_Texture_Sheet_Reconstruction_1k.jpg`. Use it to guide exact material motifs (hair blocks, face, black/burgundy panels, silver chain and cross details). It is reference material only, not a final mapped texture. The production model must retain the two 2048×2048 atlases.


## Latest material pass
The latest 2048 atlases now include the reference palette, lilac hair strand shading, black/charcoal cloth, burgundy skirt/lining accents, a restrained bodice seam pattern and small silver cross insignia on the lower legwear overlay. Chain_Link_01–04 remain in their physical reference location at the left-front skirt edge, but their UVs occupy a separate reserved hardware region (x 1536–2000, y 1536–1622) in the detail atlas, never the skirt texture. Preserve this separation.


## Latest organic-form and accessory build
Current file is the 105-cube Stage11 model. The upper and lower sleeves are now separate fitted 3D shells; the torso has narrow contour bevels and a three-panel bodice front; the skirt has four raised pleats and front/rear hem bands; the back hair is split into layered left/right inner locks and a centre lock; and the fringe has a central lock. The buckle is a five-piece frame. Four chain rings are each made from four bars, positioned to meet as a draped chain. Two raised cross insignia are added to the boot fronts.

### UV and current validation
- Two independent 2048×2048 atlases remain embedded and standalone: `Ronova_Main_Shell_2048_Stage11.png` and `Ronova_Details_2048_Stage11.png`.
- 630 faces; all have UV and texture assignments; no out-of-bounds UVs; no overlaps; no ungrouped elements; all group references valid.
- Six original Figura root UUIDs and pivots are preserved. No embedded animations have been changed or introduced.

### Next work
1. Inspect in Blockbench Figura format, especially shoulder-to-sleeve seams, bodice edges, waist side contour, skirt pleats, chain ring intersections and boot crosses.
2. Check rear hair lock continuity and bow alignment from back/three-quarter views.
3. If any panel reads as a separate block, revise its thickness/angle and overlap instead of adding more decorative cubes.
4. Check movement in Figura/Punch, preserving the external base movement hierarchy.
5. Do not mark Stage11 final until it is visually inspected in Blockbench and in-game.

## Latest corrections
- The full-size head overlay `HatLayer` was removed because it masked the face. `RNV_Hair_Crown_Cap` replaces it as a shallow crown slab; bangs and side locks continue to frame the face while leaving the central face area visible.
- Bow is now asymmetric per the reference: right loop and duplicate right ornament removed; left loop and central knot retained; a single long left ribbon tail was added with its own elongated UV islands.
- Black legwear now runs from ankle to skirt hem on both legs. Two dedicated 3D boot soles sit under the feet. Raised silver cross insignia remain independent 3D bars.
- Chain has been moved forward to the surface of the skirt, retaining its dedicated metal UV region.
- Main atlas UVs were repacked for the altered legwear and soles; crown and ribbon tail have separate islands in the details atlas. Both textures stay 2048×2048.

## Latest technical state
106 cube elements across 6 preserved Figura roots; static UV validation was rerun after the crown was moved into the details atlas. Continue to inspect face visibility, legwear coverage, sleeve fit, waist transition, bow tail, chain seating and sole alignment in Blockbench. `previews/Stage11_Organic_3D_Render_Approx.png` is only a generated geometry blockout, not a true renderer capture.

## Final geometry and UV pass — latest
- Current Stage11 model has 106 cubes across the original six root groups. Original pivots remain intact; no animation clips were added/changed.
- Shoulder transition refined: upper torso profile widened to 6.7 units, chest to 5.3, while under-chest / waist / lower waist / hip remain tapered. Upper sleeves are 3.8 units wide, lower sleeves 3.2, with reduced depth; arm root pivots unchanged.
- Black legwear reaches the skirt hem on both legs; two separate 3D boot soles are in place. Raised cross bars remain separate geometry.
- `HatLayer` was replaced with a shallow crown cap, exposing the face below the bangs. Hair bow remains asymmetric and has one left ribbon tail with separate UVs.
- Main and detail atlases are both 2048×2048; embedded PNG data exactly matches standalone PNG files. All 636 face UVs are assigned, in bounds and non-overlapping; six root groups, no stale references, no ungrouped cubes. All 24 chain face islands remain in the dedicated hardware area of the detail atlas.
- The 3D preview file is an approximate programmatic cube projection, not a Blockbench or in-game render. Visual inspection in the actual Figura/Blockbench renderer remains outstanding.


## Stage 11 latest update — continuous clothing and hair pass
The current version is `Ronova_Figura_Slim_Stage11.bbmodel`, 108 cubes / 648 faces. Two continuous bodice base panels now close the gaps behind the center and side panels. The body base is clothed in charcoal rather than pale skin. The crown cap is thinner/smaller, the fringe is asymmetric (longer left sweep and shorter right side), and four skirt pleats are broader.

Two independent 2048×2048 atlases were rebuilt and embedded. Main: 348 islands at 20 px/unit. Details: 204 non-chain islands at 24 px/unit and 96 chain face islands at 22 px/unit, with chain isolated in a lower reserved strip. Static validation confirms no UV overlaps, missing assignments, out-of-bounds faces, wrong texture slots, invalid cube dimensions, stale group child references or ungrouped elements. All six Figura root UUIDs and pivots are preserved.

### Still pending before final
1. Open the **latest** `.bbmodel` in Blockbench with Figura Format and inspect front/three-quarter, side, rear and top views. The existing PNGs in `previews/` are older approximate renders, not current validation.
2. Check the continuity of the new upper and lower bodice panels from side and rear views. Ensure no visible seams, floating edges or body colour leaks.
3. Check left-swept bangs and crown volume from three-quarter and side views, and ensure the asymmetric bow stays on the correct side.
4. Check skirt pleat overlap, chain drape, cuffs, elbow transition, boot soles and crosses.
5. Export to Figura and test idle/walk/punch in-game. The external movement system and Punch must remain untouched.

Do not label Stage 11 final before the genuine Blockbench and in-game checks.

## Latest texture/UV density and material pass (2026-12-31)
- Main atlas now separates pale skin, near-black garment, burgundy skirt lining, sleeve/cuff trims, silver piping, ruby belt insert and charcoal legwear using the existing geometry-matched UV faces. No new motifs were added beyond details visible in `Ronovarefbest.png`.
- Secondary atlas was fully re-unwrapped: non-hardware detail surfaces use 44 px per model unit; chain, buckle and boot hardware use 52 px per model unit. Both retain 6 px padding/edge extrusion on a true 2048×2048 canvas.
- Hardware UV stays in the reserved lower-right region; chain remains on the left-front skirt and in front of the skirt surface. Crown cap and asymmetric ribbon tail use dedicated detail islands.
- No Alice UV or rejected Magnific experiments were reused. Both embedded texture data and separate PNGs are kept synchronized.
- The current model remains cube-based Figura geometry; no unsupported mesh primitives were introduced. True visual smoothing beyond overlapping, fitted and angled cube forms requires inspection in the Figura/Blockbench renderer before further geometry edits.


## Stage 12 — smooth torso is now the active version
Open and continue from `Ronova_Figura_Slim_Stage12.bbmodel` in `ronova-figura-stage12-work`, not the Stage11 cube torso. The main body is now a single `RNV_Torso_Smooth_Mesh` with 888 shared vertices and 864 quad faces, 24 radial segments and 37 interpolated profile rings, set to smooth shading. The mesh replaces the old Body base cube, six torso profile cubes, four side contour cubes and two rectangular bodice base shells. Decorative outfit pieces remain overlaid and the six original root groups/pivots remain intact.

Three 2048×2048 atlases are embedded and kept separately: main, details/hardware/hair, and face. Main density 28 px/unit; detail density 44; chain region 22. Face front map occupies 1152×1152. Hair has been repainted with muted silver-lilac and fewer broad irregular highlights.

### Required next validation
1. Open the **latest** `.bbmodel` in Blockbench with Figura Format. Confirm `RNV_Torso_Smooth_Mesh` imports and renders with smooth normals.
2. Inspect front/three-quarter, side, rear and top. Check the neck/collar seam, shoulders under sleeves, waist taper, hip transition, and overlap with skirt.
3. Check face/eye position, hair strand direction and asymmetrical bow from three-quarter and rear views.
4. Check chain drape and skirt cross; do not move chain UVs into skirt material.
5. Export to Figura and test idle/walk/punch in-game. Root UUIDs/pivots and external movement should remain unchanged.
6. Only after these real checks, refine the next whole visual section. Avoid isolated micro-updates.


## Final neck-extension verification (latest, authoritative)
- The current `RNV_Torso_Smooth_Mesh` has **38 profile rings × 24 circumferential segments = 912 shared vertices and 888 quad faces**. The tapered neck ring reaches y=23.96 and joins the lower plane of the head, closing the previous neck gap.
- The current model contains 94 elements (93 cubes + 1 mesh) and 1,446 total cube/mesh UV surfaces.
- Mesh-face winding check: 888/888 normals point outward; 0 inward or degenerate faces.
- Fresh GitHub read-back verification: 0 missing UVs, 0 out-of-bounds UVs, 0 overlapping UV rectangles, 0 invalid texture slots, 0 invalid cube dimensions, 0 malformed mesh quads, 0 stale group references, 0 ungrouped elements. All 96 chain-link faces remain in their dedicated lower strip of the detail texture.
- All three model-embedded image data URIs match the standalone PNG files byte-for-byte; each PNG is 2048×2048.
- Six original Figura root group UUIDs/pivots are unchanged. No animation clips or arm/leg pivots were changed.
- This is a structure/UV validation only. The target Blockbench Figura import and in-game idle/walk/Punch tests still need to be performed before visual approval.


### Immediate next action
Open the current 94-element Stage12 model in Blockbench Figura Format and inspect the neck/collar seam, shoulders, body silhouette, skirt and hair from multiple views; then test Figura export and idle/walk/Punch in game. Do not revert to the old torso cube stack.