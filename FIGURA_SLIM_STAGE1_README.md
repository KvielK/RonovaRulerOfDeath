# Ronova Figura Slim — technical pass 1

This file is a non-destructive Figura-format copy of Alice_Ronova.bbmodel.

## What has been changed
- Blockbench model format switched from Bedrock to the Figura project format (requires the Figura Format plugin).
- The embedded texture remains 2048×2048.
- Both arm base layers are 3 model units wide (Slim/Alex); outer sleeve layers are 3.5 units wide.
- Arm pivots remain at the vanilla shoulder positions for a Slim-style player rig.
- The standard body part groups are retained: Head, Body, RightArm, LeftArm, RightLeg, LeftLeg.

## Animation compatibility
- No custom animation clips are added.
- No vanilla-animation override is enabled.
- The model is intentionally left without animation tracks so the base player movement is not replaced by custom clips.

## Important status
This is a technical compatibility pass, not the final visual polish. It preserves the embedded Alice texture and the model's original six-part body structure. Added hair locks, layered clothing geometry, and any optional physics should be built as separate additions and checked in Blockbench before being called finished.

## Open
Open `Ronova_Figura_Slim.bbmodel` in Blockbench with the Figura Format plugin enabled. Keep `Alice_Ronova.bbmodel` as the untouched source.
