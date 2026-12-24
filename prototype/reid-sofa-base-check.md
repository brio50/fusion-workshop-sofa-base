# Check: reid-sofa-base

## Model

- Date: 2026-12-24
- Model version: 3, no unsaved changes. It differs from version 2 only in the wood parts' material, now Walnut.
- Fusion: 2707.1.38
- Units: inches

## Checks

### Model rules

| Check | Result | Detail |
|---|---|---|
| Rebuild | PASS | 90 timeline items, all healthy |
| Constraints | PASS | 18 of 18 sketches fully constrained |
| Layout | PASS | 27 of 27 parts tied to the layout: 26 by joints, 1 by the stretcher pattern |
| Size limits, footprint | PASS | 81.98" × 34.98" inside 86" × 39" |
| Size limits, height | PASS | The wood stops at 4" (`frame_height`). The limit covers the wood only (owner, 2026-12-23); the bolts reach 4.375", into the sofa's inserts. |

### Brief

This check followed a change to materials only. The model rules, R-1.1, R-1.2's bolt count, R-2, R-3.1, O-1.2, O-1.3, O-2 and O-3 were measured again. The items marked "not re-measured" keep the results of version 2's earlier check: the 3D view written now has the same data as the one written before the change (positions, triangles, normals and edges of all 35 bodies).

| Item | Result | Detail |
|---|---|---|
| R-1 | NOT CHECKED | Waits on R-1.3 and R-1.4 |
| R-1.1 | PASS | Feet at 0", top of the wood and the sofa's underside at 4" |
| R-1.2 | PASS | 4 bolts with a 5/16" shank; the 5/16-18 thread is by name only, not modelled. The shank was not re-measured. |
| R-1.3 | NOT CHECKED | The insert depth is unknown. Thread above the gusset: 3/8" (bolt tops at 4.375") |
| R-1.4 | NOT CHECKED | The minimum thread engagement is unknown. Engagement as built: 3/8" |
| R-1.5 | PASS | Each 11/32" hole lies under its bolt, with 0.535" of wood to the nearest edge. Holes at (±37-1/2", ±14"), from the placeholder insert positions. Not re-measured: the geometry is unchanged (see above). |
| R-2 | PASS | x ±40.99" (limit ±43"), y ±17.49" (limit ±19-1/2"), splayed feet included |
| R-3 | NOT CHECKED | The load is judged, not engineered (Unknowns) |
| R-3.1 | PASS | Leg top 1-1/2", apron 3/4" |
| R-3.2 | PASS | Each gusset touches both aprons and its leg, and holds its bolt (R-1.5). Not re-measured: the geometry is unchanged (see above). |
| O-1 | NOT CHECKED | Whether it looks like the concept render is judged by eye, not measured. Its parts, O-1.1 to O-1.4, pass. |
| O-1.1 | PASS | Outer faces splay 7.0° (`leg_splay` = 7°). Not re-measured: the geometry is unchanged (see above). |
| O-1.2 | PASS | The stretchers are at the same height as the aprons (2-1/2" to 4"), so the aprons hide them in elevation |
| O-1.3 | PASS | 2-1/2" of leg shows below the aprons |
| O-1.4 | PASS | The inner faces are vertical beside the aprons, then taper outward at 19.1°; none leans in. Not re-measured: the geometry is unchanged (see above). |
| O-2 | PASS | Wood: Walnut material from the Fusion Material Library, showing its own appearance, 0.608 g/cm³. Hardware: Steel material, showing its own "Steel - Satin", 7.85 g/cm³. The base weighs 4.77 kg (10.5 lb): wood 4.68 kg, hardware 0.08 kg. |
| O-3 | PASS | `Reference: Sofa`, 9 bodies, "Leather - Green" at opacity 0.35, 86" × 39", from 4" to 32" above the floor |

To change the sizes, open Modify → Change Parameters in Fusion.

## 3D view

[reid-sofa-base-3d.html](reid-sofa-base-3d.html): open it in any web browser to turn, zoom and pan the model, to switch views, display modes and projection, and to show or hide each component. Written by the plugin's `viewer.py` (0.1.1): 35 bodies, 6,380 triangles, 434 KB.

### What Claude's screenshots showed

- Iso, top right: the see-through sofa on the base frame, the wood dark brown through the green leather.
- Iso, bottom right: the frame dark brown, with no steel grey on the wood; two stretchers and the corners. Fusion's joint symbols cover the legs, and the wood's grain can't be made out at this size.
