# Stage 11 — independent geometry and UV checkpoint

- Canonical input: `Ronovarefbest.png` only.
- Removed six unsupported horn elements and four separate upper-bodice cup elements.
- Preserved six original root Figura groups, group UUIDs, pivots and external movement structure.
- Refit sleeve shells by overlapping the torso shell at the shoulder seam.
- Rebuilt all remaining UV faces from scratch into two independent 2048×2048 atlases.
- Main atlas covers skin, face, body and clothing. Detail atlas covers hair, bow, chains, skirt tiers and small clothing details.
- Padding is included between islands; UVs are non-overlapping and use two texture slots.
- No embedded animations were added or changed. Punch and base Figura movement remain external.

Technical checkpoint only. It still requires visual inspection in Blockbench before being marked visually approved.