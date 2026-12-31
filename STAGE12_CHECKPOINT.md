# Stage 12 — smooth torso mesh refinement

- Added a tapered neck extension that reaches the underside of the head: 38 profile rings, 24 circumferential segments, 912 shared vertices and 888 quad faces.
- The last body ring reaches y=23.96 and narrows to a neck section, eliminating the old gap below the head. Mesh remains smooth-shaded and parented to the original Body group.
- Original six root group UUIDs/pivots and arm/leg pivots preserved; no animation clips changed.
- The main 2048 map was repacked for the neck extension; detail and face maps remain 2048 and are embedded byte-identically from their standalone PNGs.