# Ronova Figura — continuation handoff after Stage 7

## Current checkpoint

- Repository: https://github.com/KvielK/RonovaRulerOfDeath
- Working branch: `ronova-figura-stage7`
- Current checkpoint before this handoff note: `b0323065b17eacfca18a6a5b1b3e767407bf1e60`
- Model: `Ronova_Figura_Slim_Stage7.bbmodel`
- Textures: `Ronova_Main_Shell_2048.png` and `Ronova_3D_Details_2048.png`
- Stage 5 and Stage 6 remain intact. Do not switch back to Stage 6 as the current model.

## Canonical visual direction

The main approved visual reference is the 3D character render with its texture layout, previously stored by the user as `Ronova_UV_reference.png` / `Готический Minecraft-скин в алом свете.png`. This is the reference the user approved as the correct and beautiful direction. Do not replace it with a generic gothic interpretation or invent a different character.

The character is a **female** stylized Minecraft Figura Slim avatar. Preserve the reference's:
- voluminous pale silver/white hair with layered locks and crimson-black ribbon details;
- recognizable horns and character accessories already established in the model;
- fitted black corset/bodice with an open neckline, rather than a fully closed high-neck robe;
- narrow waist, shaped upper torso and wider hip/skirt silhouette;
- short, flared, layered black-and-deep-red skirt;
- dark legwear with a deliberate upper-thigh transition;
- black, charcoal, deep wine/crimson, pale silver/ivory, and restrained cool-metal accents.

The body must read as feminine and volumetric, not flat. Clothing must sit on the shape, respect the contours, and form believable layers. No floating plates, accidental intersections, hollow gaps, or unrelated decorative filler. The outfit must not become a nun-like closed robe.

## Stage 7 technical state

- Figura format 4.10.
- 68 cube elements: 12 original base cubes and 56 additional geometry elements.
- Both independent atlases are 2048×2048 and are embedded in the BBModel as well as stored as standalone PNG files.
- The first 12 base cubes use texture 0; all additional geometry uses texture 1.
- All original Stage 6 element UUIDs were retained. 14 new pieces were added with unique UUIDs.
- All six original root Figura groups retain their UUIDs and hierarchy.
- The main Body core and JacketLayer were reshaped into a narrower waist section; separate upper-torso and hip volumes create a fuller upper/hip silhouette around it.
- Corset cup panels are separate 3D elements. The upper neckline remains open.
- The skirt has a narrower upper section and four front/back flared tier panels. The front tier panels meet at the center; the back tier panels also meet.
- Leg outer layers were shortened and separate thigh garters added.
- Rear hair volumes were extended toward the waist; separate ribbon loops were added beside the existing hair ornaments.
- Existing horns, hair fringe, locks, cuffs and accessory pieces remain.
- Static JSON, dimensions, texture indices, outliner references, and UV bounds were validated. This is not a substitute for opening the file in Blockbench.

## Compatibility rules

- Do not change the six base Figura root groups, their UUIDs, or pivots.
- Do not change or delete the existing Punch/base movement setup. The project model contains no embedded animation clips; Figura/Punch movement is provided externally.
- Do not rename the established root groups.
- New animated or moving details must remain parented to the correct existing Head, Body, RightArm, LeftArm, RightLeg, or LeftLeg group.

## Required next checks

Open `Ronova_Figura_Slim_Stage7.bbmodel` in Blockbench with Figura Format enabled and inspect the front, side, and rear:
1. torso-to-waist-to-hip transition and fit of the corset panels;
2. open neckline and whether the bodice sits naturally on the torso;
3. skirt flare, tier overlap, and absence of gaps through front, side, and back;
4. upper-thigh visibility and garter fit;
5. rear hair length, ribbon bows, and horn clearance;
6. arm, leg, and head movement compatibility with the existing setup.

If a silhouette or intersection is wrong, repair the existing geometry first. Do not add cubes just to increase the element count. Do not call Stage 7 final until it has been visually checked in Blockbench.

## Working rhythm

The user prefers larger, meaningful updates rather than a new download after each small change. Keep source files and milestones on GitHub. Before moving to a new chat or losing task continuity, commit the current work and update this handoff with the new branch and commit SHA.
