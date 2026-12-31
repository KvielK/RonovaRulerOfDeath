# Stage 17 — chain UV edge clearance

The sixteen chain-link frame pieces have their tiny UV islands shifted inward from the extreme left edge of the details atlas. The islands retain their original dimensions, y coordinates, material slot and relative placement; only the x offset changes. This avoids placing the chain UVs directly on the atlas boundary without inventing a new material or painting over the established texture.

Checks: 96 face UV rectangles updated; x range moved from 0–34 to 48–82; all coordinates remain within the 2048×2048 atlas. No geometry, hierarchy, pivots or texture source bytes were changed in this stage.

Visual acceptance still requires Blockbench Figura inspection and an in-game check.
