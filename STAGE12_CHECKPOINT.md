# Ronova Figura Slim — Stage 12

## Reference-first quality pass
- Canonical visual source: `Ronovarefbest.png` only. Old low-resolution reference and rejected drafts remain excluded.
- Model: `Ronova_Figura_Slim_Stage12.bbmodel`.
- Three independent 2048×2048 maps: main clothing/body, high-density hair/hardware and dedicated face texture.
- Main UV density selected from 30/29/28/27/26 px per model unit; hair/detail density from 46/44/42/40; chain UVs are isolated in a bottom strip at 24/22/20/18.
- Front face uses a 1152×1152 UV island; five other head faces each use 420×420. Face no longer shares a low-density island with clothing.
- Torso sections have gradual widths and greater overlap; both existing continuous charcoal bodice under-panels were fitted to the revised profile.
- One silver cross moved to the front-left skirt; duplicate boot cross pair removed.
- Hair crown reduced slightly; left-swept fringe, left back lock and front tail strengthened for a more asymmetric layered silhouette.
- Six original Figura root group UUIDs and pivots preserved. No arm/leg pivots or animation clips changed.

## Validation requirement
Do not call this a final render-approved stage until genuine Blockbench and in-game Figura inspection is performed. UV, texture slots, group references and embedded/standalone PNG identity must be checked after GitHub read-back.