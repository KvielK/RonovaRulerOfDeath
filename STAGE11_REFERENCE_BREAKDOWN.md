# Stage 11 — canonical reference breakdown

## Source of truth
- File: `Ronovarefbest.png`
- Dimensions: 1774×887 px (verified PNG IHDR).
- It is a composite character sheet. The right half contains a large three-quarter/front character render plus smaller side and rear views. The left half contains separated flat design/material panels.
- The old `Ronovaref.png` (192×96 px) is deprecated. It must not be consulted for new design decisions.
- The previous Magnific atlas experiments are rejected and must not be used as source art, texture layout, costume inspiration or UV.
- Magnific library asset `Ronova` is saved from the new reference and its two focused crops. Future generations, if any, must use this character asset and/or the original `Ronovarefbest.png` crops.

## Visual identity extracted from the new source
- Figure style: stylized Minecraft/voxel character with a large expressive head, compact torso, short flared layered skirt and slender limbs. Preserve block construction and clear silhouettes; do not convert to photorealistic or generic anime anatomy.
- Face: pale skin, vivid ruby/crimson eyes, dark lash/eye framing, small understated mouth. Keep the facial expression and placement aligned to the large front/three-quarter view.
- Hair: very long pale silver-lilac hair with darker lavender shadows, broad side-swept bangs over the forehead, separated front locks framing the face, and long rear sections falling down the back. The hair has distinct broad locks and layered ends; avoid random thin spikes.
- Hair ornament: a dark black/burgundy bow/ribbon arrangement placed asymmetrically at the side/back of the hair. This is not a pair of horns.
- Outfit: dark charcoal/black gothic dress with long sleeves, structured but continuous upper bodice, layered short flared skirt, deep crimson inner skirt/underside and red hem accents. Preserve the silhouette and visible layering rather than inventing armor or unrelated costume parts.
- Waist: small dark belt/waist detail with a visible silver square buckle.
- Accessories: a restrained silver chain/metal accents visible against the skirt and small silver decorative marks on dark clothing/legwear where they appear in the sheet.
- Legs/footwear: dark legwear and black boots with small restrained metal/red accents. Do not invent extra belts, armor, jewelry or props.
- Palette: pale silver-lilac hair; pale pinkish skin; ruby red eyes; near-black/charcoal fabric; deep burgundy/crimson accent fabric; cool silver metal.
- Lighting in the reference is dramatic purple-red studio lighting. This is presentation lighting only; do not bake glowing purple/red light into the texture. Textures should retain the underlying material colours.

## What must NOT be inferred
- No horns, wings, tail or additional fantasy appendages.
- No extra weapon, crown, armor, necklace, elaborate jewelry set or invented emblems.
- No generic Gothic filigree, random crosses or motifs unless the exact visible detail is present in the reference panel.
- No new costume pieces added just to increase complexity.
- Do not expose or exaggerate anatomy; the model should remain a tasteful, fully clothed stylized game character.

## Stage 10 audit against the new reference
- Stage 10 contains 74 cube elements in six existing root groups. It has no embedded animation clips; the basic Figura movement and Punch compatibility remain external.
- Six elements named `RNV_Horn_*` form two horn-like projections. These do not match the canonical reference and are candidates for removal.
- Four elements named `RNV_Corset_Cup_*` split the upper garment into multiple independent protrusions. The new reference shows a continuous dark bodice; these need to be replaced by a single coherent garment surface or removed and represented in the unified shell/texture.
- The existing arm sleeve layers start 0.15 units away from the torso upper shell in X, risking a visible seam. Refit the shoulder overlap while keeping the arm pivots and root groups unchanged.
- Stage 10's `Head` UV faces occupy a 64×64-style layout (`256×256` pixel face rectangles at 32 texels per model unit inside a 2048 canvas). Thus the texture file is 2048×2048, but the head mapping still follows a low-detail legacy layout. The full Stage 10 UV layout must be replaced, not merely recoloured or upscaled.
- Two embedded texture files are 2048×2048, but their UV layout is inherited from earlier work and is not an accepted independent mapping. Do not reuse the coordinates.

## Approved next actions
1. Use `Ronovarefbest.png` as the only visual authority.
2. Refine geometry by removing unsupported horn forms, consolidating the bodice, and correcting the shoulder join. Keep the six original root group UUIDs, pivots, and arm/leg movement hierarchy.
3. Create a new UV layout from scratch for the actual Stage 11 geometry. No coordinates from Alice or Stage 1–10 UV layouts may be copied.
4. Paint true 2048×2048 texture atlases with visible high-frequency material detail. A 2048 canvas containing a stretched 64×64 image does not pass.
5. Keep main body/clothing and accessory details clearly separated where useful; make every texture region correspond to an explicit model surface/material.
6. Validate JSON, face UV bounds, texture slots, preserved group UUIDs/pivots, positive cube dimensions and the absence of animation data changes before delivery.
7. Do not call Stage 11 finished until the result can be inspected in Blockbench in front, rear, side and three-quarter views.