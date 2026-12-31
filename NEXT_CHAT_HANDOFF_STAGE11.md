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