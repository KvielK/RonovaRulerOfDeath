# Stage 11 — Magnific texture explorations (drafts)

These images were generated from the canonical `Ronovaref.png` in Magnific on the Free plan.

- `main_body_clothing_atlas_1k.jpg`: initial main body/clothing atlas concept, 1024×1024.
- `accessory_overlays_atlas_1k.jpg`: separate accessory/overlay atlas concept, 1024×1024.

## Important limitations
- These are design explorations, NOT approved production textures.
- The current Magnific Free plan generated 1024×1024 images only. 2K generation and Magnific upscaling are not included in this plan.
- Neither image is aligned to the model's actual UV islands. They must not be assigned as the final model texture without an independently authored UV layout and manual mapping.
- The accessory draft may contain invented decorative motifs; retain only details confirmed by `Ronovaref.png` and the user's model brief.
- Do not use, copy, scale, or adapt the Alice UV layout. The next production pass must create its own UV mapping.
- Do not mistake enlarging a 1K file to 2K for true 2K texture detail.

The main draft currently resembles a panel layout but includes inconsistent geometry-like shapes; the accessory draft is more ornate than the reference warrants. Both need selection, cleanup and proper UV mapping before production use.

## User review status — REJECTED
The user inspected the main body/clothing result in Magnific and said it does not match the canonical reference at all, especially in quality. Both drafts are rejected experiments. Do not apply them to the model, use them as the production texture basis, or treat their invented details as part of Ronova's design. Preserve the files only as historical failed experiments.

## Reference correction
The previous drafts were generated from the old 192×96 `Ronovaref.png` and remain rejected. A much better source is now available: `Ronovarefbest.png` (1774×887 px) in the repository `main` branch. Do not regenerate from the old reference. Any future test should use a carefully selected crop of the new reference and be checked for close visual fidelity before producing more assets.