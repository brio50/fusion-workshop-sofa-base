# Brief: walnut leg base for the Reid 86" sofa

A new base for the Reid 86" sofa, in place of its 1" block legs. What it must do is under [Requirements](#requirements); its sizes are under [Design](#design).

## Intent

### Concept

AI images (Google Nano Banana 3): design intent only. Some sizes are invented and some details contradict each other.

![Concept render: the sofa on a walnut leg base](concept-render.jpg)

![Concept build drawing: plan, corner gusset detail, front and side elevations](concept-drawing.jpg)

| From the images | Decision |
|---|---|
| Inset frame, two stretchers, corner gussets, height | Taken: sizes in [Drivers](#drivers) |
| Splayed, tapered leg | Taken: O-1.1, leg shape in [Parts](#parts) |
| Square aprons, 1-1/2" × 1-1/2" | Changed to 3/4" thick, the same look from the front ([Drivers](#drivers)) |
| Leg directly under the bolt hole (Detail B) | Rejected: the leg would block the bolt. The hole stays in the gusset |
| Bolt hole positions | Rejected: invented. They must be measured ([Unknowns](#unknowns)) |

### Sofa

The Reid Sofa, 86" (DWR's "Two Seater"). Drawing from dimensions.com, a third-party site, **not authoritative**: use it for shape and proportion, not sizes. In its front and back views, the 1" block legs sit under the inner edges of the arms, not at the outer corners.

![Reid 86" sofa: front, back and side elevations and plan](https://cdn.prod.website-files.com/5b44edefca321a1e2d0c2aa6/5cf9eee6e1b6585ed3942d29_Dimensions-Guide-Furniture-Couches-Sofas-Reid-86-Inch-Sofa-Dimensions.svg)

Sizes from DWR's product page, saved here on 2026-12-22 (manufacturer, so authoritative in kind):

| | On 1" block legs (today) | On 4" legs |
|---|---|---|
| Width × depth | 86" × 39" | 86" × 39" |
| Height, back height | 29" | 32" |
| Seat height | 16" | 19" |
| Arm height | 23" | 26" |
| Seat width, seat depth | 69", 22" | 69", 22" |
| Arm width | 8" | 8" |
| Weight, capacity | 203 lb, 500 lb | 203 lb, 500 lb |

- DWR: 4" legs "increase heights of all pieces by 3"".
- Frame: "kiln-dried, corner-blocked, double-doweled composite hardwood".

The leg bolt, from DWR customer support (passing on its vendor's details, in an email to the owner received by 2026-12-23; manufacturer, so authoritative in kind): a flat-head 5/16"-18 UNC bolt, right-hand (0.3125" diameter, 18 TPI, 0.0556" or 1.411 mm pitch). Nothing on its length or the inserts ([Unknowns](#unknowns)).

## Requirements

Requirements (R) **shall** hold; objectives (O) **should**, where possible. Check them after every change. Ask the designer before changing any of them, or any designer's decision under [Design](#design).

- **[R-1]** The base shall replace the 1" block legs, with the sofa bolted down through its own inserts and no change to the sofa.
  - **[R-1.1]** The base shall hold the sofa's underside 4" above the floor.
  - **[R-1.2]** The bolts shall be 5/16"-18 UNC, to fit the sofa's inserts.
  - **[R-1.3]** Each bolt's thread past the washers and gusset shall be no longer than the insert is deep.
  - **[R-1.4]** Each bolt shall engage at least the insert's minimum thread engagement ([Unknowns](#unknowns)).
  - **[R-1.5]** Each bolt hole shall land on its gusset, with at least 1/4" of wood between the hole's edge and the gusset's edges.
- **[R-2]** The base shall stay inside the sofa's 86" × 39" footprint, splayed feet included.
- **[R-3]** The base shall carry the sofa's 203 lb plus its rated 500 lb capacity (DWR).
  - **[R-3.1]** The leg's top shall be at least as wide as the apron is thick.
  - **[R-3.2]** Each gusset shall brace its leg against both aprons, and hold the bolt (R-1.5).
- **[O-1]** The base should look like the concept render: tapered, splayed legs and a slim apron frame.
  - **[O-1.1]** The legs should splay 5-8°, about 7°.
  - **[O-1.2]** The stretchers should be hidden from view.
  - **[O-1.3]** Some leg should show below the aprons.
  - **[O-1.4]** The leg's inner faces should not lean in.
- **[O-2]** The frame should be solid walnut, and the hardware steel.
- **[O-3]** The model should show the sofa above the base as a see-through `Reference: Sofa` in green leather (owner, 2026-12-23), sized from [Sofa](#sofa) (heights measured from its underside, so 1" less than the 1"-leg figures). Estimates, for context only: a 1/2" bottom deck that carries the inserts, seat platform top 9", back frame 7" deep, seat cushion edge radius 1".

### Unknowns

Until the inserts are measured, the bolt positions and count are placeholders.
- The sofa's threaded inserts: where each one is, how many, and how deep the threads go. Then choose the bolt length: as designed, a 1-1/4" bolt reaches only about 7/16" into the insert (R-1.3, R-1.4).
- The insert's minimum thread engagement (R-1.4): no authoritative figure yet. Ask DWR for its vendor's figure.
- Flat + lock washers' thickness (about 1/8" total assumed).
- The joinery: apron to leg, stretchers, gussets. Everything is butt-jointed for now, and cut lengths are net.
- R-3 is judged, not engineered: the sofa's own frame carries the load to the bolts, and the 3/4" apron has half the vertical stiffness of a 1-1/2" square one.

## Design

### Drivers

The handful of sizes that become Fusion user parameters. Everything else is a formula of these. Z is up, the origin is the sofa's centre on the floor, X runs across the width and -Y is the front.

| Part | Drivers | Note |
|---|---|---|
| Sofa | 86" W × 39" D | The size limits (R-2) |
| Frame | inset 2-1/2", height 4" | Inset from the sofa's edge on all sides, so 81" × 34". Height from the floor to the sofa's underside (R-1.1) |
| Apron front | 1-1/2" × 3/4" | Height × thickness, front and back. Designer's decision: the 3/4" matches existing furniture |
| Apron side | 1-1/2" × 3/4" | Height × thickness, both sides. Designer's decision |
| Stretcher | 1-1/2" × 1-1/2" | Cross-section |
| Leg | top 1-1/2", foot 1-1/8", splay 7° | Square sections; the outer faces splay (O-1.1) |
| Gusset | 5-1/2" × 3/4" | Short sides from the inner apron corner × thickness. Designer's decision |
| Insert | 5-1/2", 5-1/2" | **Placeholder:** in from the sofa's side and front/back edges, the same at all four corners |

### Parts

| Part | Count | Design |
|---|---|---|
| Apron, front and back | 2 | show face out, flush with the leg tops and outer faces |
| Apron, sides | 2 | as above |
| Stretcher | 2 | front to back, equally spaced, flush with the apron tops, hidden (O-1.2) |
| Leg | 4 | one piece; the outer faces splay the full height, the inner faces run straight beside the apron, then taper (designer's decision, from the concept drawing); blank 2" × 2" × 4" |
| Gusset | 4 | a triangle in each inside corner, flush with the top, 11/32" clearance hole |
| `Hardware: 5/16-18 x 1-1/4 hex bolt` | 4, placeholder | one per insert, up through its gusset; length a placeholder ([Unknowns](#unknowns)) |
| `Hardware: 5/16 flat washer` | 4, placeholder | under each bolt head |
| `Hardware: 5/16 lock washer` | 4, placeholder | under each bolt head, with the flat washer |
| `Reference: Sofa` | 1 | see-through green leather (O-3) |
