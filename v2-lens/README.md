# v2: lens

A new lens-only body for the Schneider Angulon 90mm f/6.8, started 12 Dec 2026. No pinhole front.

- Model: [`cad/Lens 4x5 v2.sc`](cad/)
- Slicer projects: [`print/`](print/)
- Ground glass frame: [`../ground-glass-holder`](../ground-glass-holder/) (modelled in this file)

Design complete apart from measurements and test results. Open items are in the [issues](https://github.com/jsmithedin/diy-4x5/issues?q=is%3Aopen+label%3Av2).

## Scope

- Lens: Schneider Angulon 90mm f/6.8 in a Compur Rapid 0 shutter.
- Takes standard 4x5 double dark slides (Linhof holders).
- Printed in PETG on the Centauri Carbon 2. Flock the inside instead of relying on matte filament.

## Decisions

- **No viewfinder.** Handheld: aim by sight ribs on the body, zone focus on the cap's scale. Tripod: slide in the ground glass frame like a holder, focus under a dark cloth with a loupe through the presser opening, then swap for a holder. A cold shoe was tried and dropped: on the top it sat behind the holder in the eyeline.
- **Bubble level on a detachable grip, not on the body.** Every body face is taken (sight Vs, flat bracket faces, holder mouth, 3mm taper walls), so the 12mm bullseye level sits in the top end of the hand grip instead. The grip screws into whichever ¼-20 socket is on the left, so the level is always on top: portrait in the left-side socket; handheld landscape with the camera turned the other way from tripod landscape, so the bottom socket is on the left. On a tripod, take the grip off and use the level in the Arca clamp, L-bracket or tripod head.
- **Hand grip** (`Grip`, `GripWheel`): 30 x 40 x 110mm, held in the left hand, fingers round the front into the gap beside the taper. A ¼-20 x ¾in hex bolt is glued head-down into the thumbwheel's hex pocket; the wheel sits in a window open at the grip's back, so the thumb turns it. The wheel has 11mm of travel, enough for the bolt to run fully through the nut (tip about 11mm past the face, inside the 6mm clear hole beyond the nut). A 4.6mm diamond-section peg (point down, so it prints without supports) 25mm below the bolt goes into a 5mm hole beside each socket (`PegHoleSide`, `PegHoleBottom`) so the grip can't twist. The holes sit away from the nut slots and don't affect a bracket.
- **Left-side sight V** (`SightLeft88`, a mirror of the right-side V). In handheld landscape the right-side V ends up underneath, so the left side needs its own. Its rear part is buried in the side web; about the front 60% shows, which still sets the angle.
- **Focusing: printed rotating cap**, Will Travel style, with a distance scale. The cap is the lensboard. At f/22 the hyperfocal distance is about 3.7m (1.9m to infinity, 0.1mm circle of confusion).
- **Flange distance: 88mm for now** (`lens_ffd`), from Kolve's Will Travel (FFD88). Schneider's table says 90. **Check before printing the body or cap**: the stop's fine adjustment only covers about ±0.27mm.
- **Thread hand: right.** Clockwise seen from the front screws the cap on, towards infinity. To focus closer the cap turns anticlockwise seen from the front (clockwise from behind the camera).
- **Focus stop: two tabs on the cap, one radial stop screw on the body.** Tabs on the cap's rear edge, r 49 to 56mm, 8mm deep (4mm behind the rim), 10° wide, 261° apart the long way round: 258° of travel (infinity to 1.5m) plus the screw. Each tab's outer front edge is chamfered 4.5mm at 45° (`CapTabUnderChamfer`) so the cap prints front-down without supports. A printed stop block on the front face at the upper right (seen from the front), r 57 to 62.5mm, 12mm tall, carries an M3x10 screw pointing in towards the axis; its tip stands in the tabs' path at about r 52.5mm. Back the screw out and the tabs pass, so the cap goes on and off without removing anything. Three holes at 39°, 45° and 51° fine-set infinity in about 0.13mm steps. A fixed post can't work: the tabs would hit it while the cap screws on.
- **Infinity at top centre.** Index rib on the front face at 12 o'clock. Scale ticks on the cap's rear band: infinity at the top at infinity, then 7m, 3.7m, 2m and 1.5m at 53°, 101°, 191° and 258°. Numbers (∞, 7, 3.7, 2, 1.5) engraved 0.6mm deep in the cap's front face beside each tick, upright when at the top.
- **Cap grip:** 36 knurl ribs, 1.5 x 1.6mm, 1mm proud (104mm over the ribs, inside the r 52.5mm limit set by the stop screw tip), from 5mm in front of the rim to 1mm short of the front face. 1mm chamfer on the front edge.
- **No finger recess round the shutter.** The cap floor is flat and the shutter stands proud, so the levers should clear. Add one later only if they foul.
- **Light trap at the thread: a baffle tube on the cap.** 80mm OD, 76mm ID, 20mm long, 1mm radial clear of the 82mm bore. Light through the thread has to turn into the gap between tube and bore, run back along it and turn again round the tube's end. Reaches 15mm into the bore at infinity, 9.3mm at the 1.5m stop. Flock the bore and both faces of the tube. A felt ring was rejected: it seals badly on thread crests. No drag needed: the thread climbs about 1.6° per turn, so friction alone stops the cap creeping.
- **Flare baffles in the taper: two knife-edge fins**, 2mm thick, 8mm deep, sloping forward at 45° so they print without supports when the body prints back-down. Roots at 18mm and 34mm from the film, tips at 26mm and 42mm. Each fin's base is buried 2mm into the 3mm taper wall (`Baf1_A`/`C` at z 18/16, `Baf2_A`/`C` at z 34/32), so the underside meets the wall at 45° with no flat ledge. Tips at least 4.7mm (front fin, short side) and about 10mm (rear fin) outside the light cone plus a 3mm margin, modelled from the film edges to a 28mm rear element 10mm behind the flange.
- **45° funnel under the front plate.** The flat ring where the taper met the 82mm bore at z 54 was a cantilevered ceiling up to 30mm wide in the corners. Now a 2mm conical shell (`FunnelOuter`, `FunnelInner`, trimmed by `FunnelTrim`, joined by `JoinFunnel`) runs at 45° from the bore edge (r 41mm at z 54) out to the walls; `ReBore` re-cuts the bore. Behind it, in the corners, are sealed voids whose ceilings print as short bridges. The funnel's inner surface is at least 7.7mm outside the light cone at every height. Adds about 16.5cm³. **Never print the body with supports on**, or the slicer fills the sealed voids with trees that can never come out ("on build plate only" if supports are ever needed).
- **Ground glass frame:** see [`ground-glass-holder`](../ground-glass-holder/).
- **Longer thread than the Will Travel:** boss 26mm long, cap 28mm deep. About 20mm engaged at infinity, 14mm at the 1.5m stop.
- **Mounting: ¼-20 sockets, not printed Arca feet.** A trapped ¼-20 nut in the bottom web (portrait) and the left-side web (landscape), in side-entry slots. Use a bought Arca plate or an L-bracket with an anti-twist lip, slid in the clamp to balance the lens. Bottom and left side are flat and flush with the back frame. The nut slot ceilings are 5.8mm bridges and print as they are. (Printed Arca feet were tried and rejected as ugly.)
- **Taper:** 112 x 136mm at the back to 104 x 110mm at the front over 46mm at FFD 88 (long sides about 16°, short sides 5°).
- **Back: spring presser plate.** A plain plate on four spring-loaded shoulder screws presses the holder (or the screen frame) onto the seat. The fixed slot from v1 was rejected: its square detent wall can't release the holder.
- **No heat-set inserts.** Everything is assembled once, so M3 screws go straight into printed pilots (`ins_d` 2.7mm). Inserts or nuts later only if a hole strips.

## The model

Frame: z is the optical axis (film plane z = 0, lens towards +z), y runs along the slot (mouth at +y, portrait), x is width (+x is the left side seen from behind). The holder seat is the body face at z = `T` (4.9mm). Angles in the front view are anticlockwise from +x, seen from the front.

### Printed parts

| Body | What | Volume |
|---|---|---|
| `Body` | 6mm face plate (98 x 122mm aperture), tapered shell with two flare fins and the funnel, front plate, 94mm thread boss on an 82mm bore, ridge groove, mouth ramp, 8 M3 pilots, sight ribs, stop block with 3 radial 2.5mm pilots, focus index. Two solid webs (`foot_l` 80mm, 3mm chamfer at the front) carry the ¼-20 sockets: 6.6mm hole, 1.5mm floor, nut pocket 11.3mm across flats x 5.8mm (`nut_af`, `nut_t`). Prints back-down | About 244cm³ |
| `GuideFrame` | Guide walls (8mm wide, 11.5mm tall) and end bar. 8 counterbores for M3x12 into the body, 4 M3 pilots in the wall tops for the posts | |
| `Presser` | 5.5mm plate between the guide walls with a 5mm flange over the wall tops, 11.25mm rim round a 98 x 128mm opening, 4 post holes, grip handle at the mouth, entry wedge (3mm over 10mm) | About 50cm³ |
| `Cap` | 102mm OD (104mm over the knurl), 25mm deep inside, 3mm floor with the Copal 0 hole, baffle tube, two stop tabs, five scale ticks, engraved numbers, knurl, front chamfer. Prints floor-down | About 64cm³ |
| `GGScreen`, `GGClip` | Ground glass frame and turn-buttons, see [`ground-glass-holder`](../ground-glass-holder/) | About 115cm³ |
| `Grip` | 30 x 40 x 110mm hand grip: 10mm round on the front outer edge, 4mm on the back edges (so the wall beside the wheel window reaches the bed), wheel window open at the back, 6.8mm bolt hole through a 5mm base, 14mm access hole on the outside (to drop the bolt in, or a hex key), 12.4 x 5mm bullseye pocket in the top end, anti-twist peg. Prints back-down | About 108cm³ |
| `GripWheel` | 30mm thumbwheel, 7mm thick, 18 notches, 6.6mm hole, 11.4mm hex pocket 4.2mm deep for the bolt head. Prints flat | About 4cm³ |

**Sight ribs** (1.2mm wide, 0.8mm proud): a V on the top of the taper spanning 56° (the 96mm width) and a V on the right side spanning 67° (the 120mm height), mirrored on the left side for handheld landscape. In landscape they swap. Diagonal 81°.

**Fixed-number geometry** (not driven by parameters; rebuild if the taper, cap size or `lens_ffd` changes): the sight-rib sketches (`SightTopSketch88`, `SightSideSketch88`), the stop block outline and holes, the tab outlines and chamfer, the scale ticks and numbers, the flare fins (`Baf1_*`, `Baf2_*`), the funnel cones, the screen's finger hole and its fillet picks, the seat chamfer's top sketch plane.

**Test pieces:** `TestA_Frame`, `TestA_GuideR`, `TestA_GuideL`, `TestA_Presser` (the 70mm at the mouth); `TestBoss_03`, `TestBoss_04`, `TestRing` (thread test). Keep the `TestA_*` cuts last in the timeline, or they miss later features.

**Clash checks:** presser and guide frame clear when empty; a seated screen frame touches body and guide frame only at faces; cap, baffle tube and tabs clear of the body at infinity.

**Thread phase:** boss and cap threads are still cosmetic. When they're modelled for real (after the thread test), fix both start angles so the cap reaches infinity with the infinity tab against the stop screw and the infinity tick at the index. If the 30° trapezoidal flanks print badly (their underside is 15° off horizontal), switch to a 45° flank.

### The back

- Ridge `ridge_G` 138.9mm placeholder (Vega's groove 138.5 to 141.0mm; downloaded holder 138.0 to 139.8mm), `ridge_w` 2.0, `ridge_h` 1.5. Groove = ridge + 0.4mm a side, ridge height + 0.5mm deep. Single datum; end bar 2.5mm clear.
- Mouth-side groove wall square. Image-side wall chamfered 0.7mm at the top.
- Mouth at `mouth_G` 156.4mm: about 15.6mm of holder sticks out to grip.
- `MouthRamp`: seat drops 4mm over the last 10mm, then 5.1mm of flat land to the groove.
- `Presser` empty: its flange rests on the guide tops and its face stands 0.5mm (`pp_pre`) proud of the holder's back. Holder seated: lifts 0.5mm. Ridge passing: 2.0mm. Unload by lifting the handle about 2mm and sliding out.

**Springs:** shoulder screw ISO 7379 4 x 16mm, M3 thread, seated on the wall top. Space under the head: 11.0mm empty, 10.5mm seated, 9.0mm with the ridge passing. Springs about 14 to 16mm free, solid under 8mm. Force is close to constant; set it by spring choice.

### The front

- Copal 0 hole: 34.6mm plus clearance. Check against the Compur Rapid's actual rear thread.
- 8mm per turn: 2-start x 4mm pitch, right-hand, trapezoidal Tr94x4 (2.25mm deep). The Will Travel's is rounded, about 2mm deep.

| Focus | Extension from infinity | Cap rotation |
|---|---|---|
| infinity | 0 | 0° |
| 7m | 1.2mm | 53° |
| 3.7m (hyperfocal at f/22) | 2.2mm | 101° |
| 2m | 4.2mm | 191° |
| 1.5m (stop) | 5.7mm | 258° |
| 1m | 8.9mm | 401° |

## Hardware

Full list with which hole each part goes in, thread engagement and spring choice: [`HARDWARE.md`](HARDWARE.md).

- 4 shoulder screws, ISO 7379 4 x 16mm (M3 thread)
- 4 compression springs, 4.5 to 5mm inside diameter, 7mm or less outside, 14 to 16mm free length
- 4 M4 washers
- 8 M3x12 socket head screws (guide frame)
- 4 M3x8 countersunk screws (glass clips)
- 1 M3x10 screw (focus stop)
- 2 ¼-20 UNC hex nuts, 7/16in across flats, stainless
- An Arca plate or L-bracket, ideally with a bubble level
- Grip: 1 ¼-20 UNC x ¾in hex bolt, 1 bullseye level, 12mm diameter
- Flocking, a dark cloth, a loupe

## Print estimates

ElegooSlicer, 12 Dec 2026. Centauri Carbon 2, Elegoo Rapid PETG, 0.16mm Optimal, 2 walls, 15% infill, supports off.

| Set | File | Plates | Filament | Time |
|---|---|---|---|---|
| Thread test (TestBoss_03, TestBoss_04, TestRing) | `v2_thread_test.3mf` | 1 | 42.3g | 1h59 |
| Back test (4 TestA parts) | `v2_back_test.3mf` | 1 | 41.4g | about 1h30 |
| Screen frame r3 + 4 clips | `../ground-glass-holder/print/v2_ground_glass_frame_r3_Elegoo.3mf` | 1 | 58.2g | 1h40 |
| Camera parts (Body + Cap + clips; GuideFrame; Presser; GGScreen) | `v2_camera_parts_r2_Elegoo.3mf` | 4 | about 363g | about 11h25 |
| Grip + thumbwheel (15 Dec) | `v2_grip_Elegoo.3mf` | 1 | 41.8g | 1h17 |
| **Whole project** | | | **about 546g** | **about 17h50** |

About £9.80 of PETG at £19.36 a kilo. Expect 20 to 30% more with 4 walls and 25% infill on the Body and Cap (an estimate, not sliced). With supports switched on as a check, camera parts went from 58g of support to 22g after the body changes; what remains is the sealed funnel voids (don't support them) and a small tree under the bottom tripod hole.

`v2_camera_parts_r2_Elegoo.3mf` was sliced before the screen rework, so its GGScreen is the old one: print the screen from the ground glass project.

## Possible future expansion: LomoGraflok Instax back

Tracked in #17.

Not planned for a long while. Findings from published sources (12 Dec), nothing measured:

- **Back:** the LomoGraflok fixes on with Graflok slider clips. It doesn't slide in like a holder, and it's far too thick for the presser's 2mm lift. Replace the presser and guide frame with a printed Graflok-style frame that has a flat face for the back to seal against. The guide frame is held by 8 M3x12 screws and comes off whole, so this stays open without changing the body.
- **Flange distance:** the Instax film plane is about 19.4mm behind a holder's film plane. The cap only moves forward from infinity, so it needs a second "Instax cap" with the lensboard sunk 19.4mm into a well. The thread, stop tabs and focus scale stay as they are. The flange ends up about 69mm from the 4x5 film plane, still in front of the funnel. The shutter levers sit at the bottom of the well, so use a cable release.
- **Coverage:** Instax Wide is 99 x 62mm (about 117mm diagonal, against about 153mm for 4x5), so the 90mm Angulon covers it easily. It acts like a 33mm lens on 35mm film.
- **Before designing:** get the back in hand and measure the Graflok clip grooves, the sealing face and the real film plane offset.

## Possible future expansion: 4x5 enlarger head

Tracked in #18.

Not planned for a long while. Reasoning only, nothing measured or tested (12 Dec):

- **Reuse the back.** A printed negative carrier shaped like a holder, with the negative between two sheets of glass, would slide into the spring back and seat on the ridge like a holder. That gives a flat negative in a known plane.
- **Light source:** an even LED panel with a diffuser, in a printed housing behind the carrier. LEDs stay cool, so the negative doesn't buckle.
- **Extension doesn't carry over.** An 8x10 print from 4x5 (2x) with the 90mm lens puts the lens f(1+1/m) = 135mm from the negative, 45mm beyond infinity, against the cap's 5.7mm. Lens to paper is f(1+m) = 270mm, so negative to paper is about 405mm. Needs a long printed tube or a cheap bellows instead of the cap.
- **Lens:** the 90mm Angulon would work, but a second-hand 135mm or 150mm enlarging lens is cheap, better corrected up close, and raises the head to a more comfortable height (150mm at 2x: 225mm lens to negative, 75mm beyond infinity, 450mm lens to paper).
- **Column and baseboard:** buy or salvage them. They need to be rigid, and a printed column won't be.
- So it's a separate enlarger head that reuses the back and carrier design, not the camera converted.

## Files

| File | What |
|---|---|
| `cad/Lens 4x5 v2.sc` | The model, including the ground glass frame |
| `print/v2_thread_test.3mf` | Thread test |
| `print/v2_back_test.3mf` | Back test |
| `print/v2_first_prints_Elegoo.3mf` | First prints: tests plus screen and clips |
| `print/v2_camera_parts_r2.3mf`, `..._r2_Elegoo.3mf` | Camera parts, after the funnel and chamfers |
| `print/v2_camera_parts.3mf`, `..._Elegoo.3mf` | Camera parts, before the funnel. Superseded |

## Suppressed or unused

From earlier designs, to delete once the back is proven: printed Arca feet (necks, dovetails, bevels), rails, spring fingers, rail reliefs, band relief, cold shoe pad, the first floating-frame glass window, pocket and wedge, `SightTop`, `SightSide`, `SightSide2`; parameters `sp_*`, `rail_t`, `ov_r`, `band_relief`, `ramp`, `lead_in`, `z_rl`, `gg_win_w`, `arca_*`, `neck_h`, `shoe_*` (except `shoe_pilot`, used by the glass clips).
