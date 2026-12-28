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
- **Flange distance: 90mm** (`lens_ffd`, Schneider's published figure; Kolve's Will Travel uses 88). Set 18 Dec. The shutter flange sits on the cap floor's front face plus 0.5mm shims (`FocusShim`, `shim_allow` 2mm): the floor is at `z_cf` = `lens_ffd - cap_floor - shim_allow/2`, so 0 to 2mm of shims covers a real FFD of 89 to 91mm and Schneider's 90 takes 1mm. Set the stack on the ground glass at infinity; there's no finer adjustment than the shims. The body is unchanged: `z_fl` is now a fixed 88mm thread datum, not the flange. Before 18 Dec the cap floor's front face, where the shutter flange actually sits, was at `lens_ffd + cap_floor`, 3mm further out than intended.
- **Thread hand: right.** Clockwise seen from the front screws the cap on, towards infinity. To focus closer the cap turns anticlockwise seen from the front (clockwise from behind the camera).
- **Focus stop: two tabs on the cap, one radial stop screw on the body.** Tabs on the cap's rear edge, r 49 to 56mm, 11mm deep (4mm behind the rim, 7mm in front), 10° wide, 261° apart the long way round: 258° of travel (infinity to 1.5m) plus the screw. Each tab's outer front edge is chamfered 4.5mm at 45° (`CapTabUnderChamfer`) so the cap prints front-down without supports. A printed stop block on the front face at the upper right (seen from the front), r 57 to 62.5mm, 12mm tall, carries an M3x10 screw pointing in towards the axis; its tip stands in the tabs' path at about r 52.5mm. Back the screw out and the tabs pass, so the cap goes on and off without removing anything. One hole, at 45°: the 0.5mm shims set infinity to within 0.25mm, against about ±0.7mm depth of focus at f/6.8. The tabs were 8mm deep until 22 Dec, when the screw only caught a 1.5mm corner of the infinity tab. A fixed post can't work: the tabs would hit it while the cap screws on.
- **Infinity at top centre.** Index rib on the front face at 12 o'clock. Scale ticks on the cap's rear band, grooves 0.6mm deep, 1.2mm wide and 4mm long so paint in them is protected (`ScaleTicks`, raised until 27 Dec): infinity at the top at infinity, then 7m, 3.7m, 2m and 1.5m at 53°, 101°, 191° and 258°. Numbers (∞, 7, 3.7, 2, 1.5) engraved 0.6mm deep in the side of the cap in front of each tick (`SideNum*`), upright when at the top and read from behind the camera.
- **Depth of field marks:** pairs of ribs either side of the index, with 8, 11, 16 and 22 engraved behind them, on the top and side faces of the taper where they meet the front plate (`Dof*`). They're at 36°, 49.5°, 72° and 99° (f-number x 0.1mm circle of confusion, at 8mm per turn, so 4.5° per stop number). With the cap set, everything between the two marks for your aperture is sharp: at 3.7m and f/22, infinity sits on one 22 and the other reads about 1.9m. The body carries them because they have to stay put while the cap turns. They stand 1.2mm off the front plate, 0.8mm clear of the cap's tabs at infinity.
- **Lettering:** recessed 0.6mm, from the DXFs in [`cad/jamica/`](cad/jamica/) (mm, final size). GSW45 (`JamicaGSW45`) is at full size, 29.2 x 5mm, in the lower left corner of the front plate seen from the front, 1.5mm in from both edges. JAMICA (`JamicaCRoof`) is at 70%, 42 x 9.3mm, on the back frame's front face above the taper, because the front plate has only 3mm between the cap and its top edge. Scale both uniformly only, and don't take GSW45 below 5mm tall. The J on its own is a hidden, unplaced sketch (`JamicaJMark`) for later use.
- **Cap grip:** 36 knurl ribs, 1.5 x 1.6mm, 1mm proud (104mm over the ribs, inside the r 52.5mm limit set by the stop screw tip), from 13mm in front of the rim to 1mm short of the front face (12mm long), leaving a smooth band for the numbers. 1mm chamfer on the front edge.
- **No finger recess round the shutter.** The cap floor is flat and the shutter stands proud, so the levers should clear. Add one later only if they foul.
- **Light trap at the thread: a baffle tube on the cap.** 80mm OD, 76mm ID, 20mm long, 1mm radial clear of the 82mm bore. Light through the thread has to turn into the gap between tube and bore, run back along it and turn again round the tube's end. Reaches 17mm into the bore at infinity, 11.3mm at the 1.5m stop. Flock the bore and both faces of the tube. A felt ring was rejected: it seals badly on thread crests. No drag needed: the thread climbs about 1.6° per turn, so friction alone stops the cap creeping.
- **Flare baffle in the taper: one knife-edge fin**, 2mm thick, 8mm deep, sloping forward at 45° so it prints without supports when the body prints back-down. Root at 18mm from the film, tip at 26mm. Its base is buried 2mm into the 3mm taper wall (`Baf1_A`/`C` at z 18/16), so the underside meets the wall at 45° with no flat ledge. Its tip is about 10mm outside the light cone plus a 3mm margin, modelled from the film edges to a 28mm rear element 10mm behind the flange. A second fin further forward was removed on 22 Dec: about half its edge was buried behind the funnel. Flock the taper in front of the remaining fin.
- **45° funnel under the front plate.** The flat ring where the taper met the 82mm bore at z 54 was a cantilevered ceiling up to 30mm wide in the corners. Now the inside runs at 45° from the bore edge (r 41mm at z 54) out to the walls (`FunnelOuter`, `FunnelInner`, trimmed by `FunnelTrim`, joined by `JoinFunnel`), and `ReBore` re-cuts the bore. It's solid between the funnel and the taper wall, so the slicer infills it. Until 22 Dec it was a 2mm shell with a sealed 46.6cm³ void behind it, which is why older notes say never to print the body with supports on. That no longer applies. The funnel's inner surface is at least 7.7mm outside the light cone at every height.
- **Ground glass frame:** see [`ground-glass-holder`](../ground-glass-holder/).
- **Longer thread than the Will Travel:** boss 26mm long, cap 26mm deep. About 20mm engaged at infinity, 14mm at the 1.5m stop.
- **Mounting: ¼-20 sockets, not printed Arca feet.** A trapped ¼-20 nut in the bottom web (portrait) and the left-side web (landscape), in side-entry slots. The bottom slot opens into a 13mm pocket in the back frame, so the nut drops in from the front and slides along to the hole; up to r5 the frame blocked that slot and no nut could go in. Use a bought Arca plate or an L-bracket with an anti-twist lip, slid in the clamp to balance the lens. Bottom and left side are flat and flush with the back frame. The nut slot ceilings are 5.8mm bridges and print as they are. (Printed Arca feet were tried and rejected as ugly.)
- **Taper:** 112 x 136mm at the back to 104 x 110mm at the front over 46mm at FFD 88 (long sides about 16°, short sides 5°).
- **Back: spring presser plate.** A plain plate on four spring-loaded shoulder screws presses the holder (or the screen frame) onto the seat. The fixed slot from v1 was rejected: its square detent wall can't release the holder.
- **No heat-set inserts.** Everything is assembled once, so M3 screws go straight into printed pilots (`ins_d` 2.7mm). Inserts or nuts later only if a hole strips.

## The model

Frame: z is the optical axis (film plane z = 0, lens towards +z), y runs along the slot (mouth at +y, portrait), x is width (+x is the left side seen from behind). The holder seat is the body face at z = `T` (4.9mm). Angles in the front view are anticlockwise from +x, seen from the front.

### Printed parts

| Body | What | Volume |
|---|---|---|
| `Body` | 6mm face plate (98 x 122mm aperture), tapered shell with one flare fin and the solid funnel, front plate, 94mm thread boss on an 82mm bore, ridge groove, mouth ramp, 6 M3 pilots, sight ribs, stop block with 1 radial 2.5mm pilot, focus index. Two solid webs (`foot_l` 80mm, 3mm chamfer at the front) carry the ¼-20 sockets: 6.6mm hole, 1.5mm floor, nut pocket 11.3mm across flats x 5.8mm (`nut_af`, `nut_t`). Prints back-down | About 280cm³, of which about 47cm³ is infilled funnel |
| `GuideFrame` | Guide walls (8mm wide, 11.5mm tall) and end bar. 6 counterbores for M3x12 into the body, 4 M3 pilots in the wall tops for the posts | |
| `Presser` | 5.5mm plate between the guide walls with a 5mm flange over the wall tops, 11.25mm rim round a 98 x 128mm opening, 4 post holes, grip handle at the mouth, entry wedge (3mm over 10mm) | About 50cm³ |
| `FocusShim` | 0.5mm shim under the shutter flange, 53mm OD on the Copal 0 thread. Print 4, use 2 to start | |
| `Cap` | 102mm OD (104mm over the knurl), 23mm deep inside, 3mm floor with the Copal 0 hole, baffle tube, two stop tabs, five scale ticks and numbers engraved in the side, knurl, front chamfer. Prints floor-down | About 61cm³ |
| `GGScreen`, `GGClip` | Ground glass frame and turn-buttons, see [`ground-glass-holder`](../ground-glass-holder/) | About 115cm³ |
| `Grip` | 30 x 40 x 110mm hand grip: 10mm round on the front outer edge, 4mm on the back edges (so the wall beside the wheel window reaches the bed), wheel window open at the back, 6.8mm bolt hole through a 5mm base, 14mm access hole on the outside (to drop the bolt in, or a hex key), 12.4 x 5mm bullseye pocket in the top end, anti-twist peg. Prints back-down | About 108cm³ |
| `GripWheel` | 30mm thumbwheel, 7mm thick, 18 notches, 6.6mm hole, 11.4mm hex pocket 4.2mm deep for the bolt head. Prints flat | About 4cm³ |

**Sight ribs** (1.2mm wide, 0.8mm proud): a V on the top of the taper spanning 56° (the 96mm width) and a V on the right side spanning 67° (the 120mm height), mirrored on the left side for handheld landscape. In landscape they swap. Diagonal 81°.

**Fixed-number geometry** (not driven by parameters; rebuild if the taper, cap size or `z_fl` changes): the sight-rib sketches (`SightTopSketch88`, `SightSideSketch88`), the stop block outline and holes, the tab outlines and chamfer, the scale ticks and side numbers, the depth of field marks and their numbers (`Dof*`), the lettering's position (`Jamica*`), the knurl's rear end (z 76), the flare fin (`Baf1_*`), the funnel cones, the screen's finger hole and its fillet picks, the seat chamfer's top sketch plane.

**Test pieces:** `TestA_Frame`, `TestA_GuideR`, `TestA_GuideL`, `TestA_Presser` (the 70mm at the mouth); `TestBoss_03`, `TestBoss_04`, `TestRing` (thread test). Keep the `TestA_*` cuts last in the timeline, or they miss later features.

**Clash checks:** presser and guide frame clear when empty; a seated screen frame touches body and guide frame only at faces; cap, baffle tube and tabs clear of the body from infinity to 1.5m, and while unscrewing with the stop screw backed out.

**Focus thread:** both threads are modelled, with 45° flanks, 1.25mm deep. `thr_gap` (0.3mm) is the gap between the sloped faces, and the one number to change if the cap is too tight or too loose. `thr_turn` (102.2°) turns the cap's thread so the infinity tab meets the stop screw with the threads centred. Leave it alone unless the cap or body length changes. Changing `thr_gap` doesn't upset it.

**Thread test (22 and 23 Dec):** the first test, a 30° trapezoidal thread, jammed. Its sloped faces had only about 0.1mm between them, less than a layer, and the near-flat undersides sagged. The second, with 45° flanks, turned well at both 0.3 and 0.4mm. 0.3 was picked because it rocks only a little.

**Play at 0.3mm (from the model):** about 0.3mm in and out and 0.3° of rock either way, at both ends of the focus travel. A longer thread wouldn't cut the rock much, since the 94mm diameter sets it. If it matters, grease the thread before changing the gap.

**Fitting the cap:** back the stop screw out. Line the triangle on the side of the cap (`StartMark`, next to the 3.7) up with the index at 12 o'clock, push on and screw clockwise to infinity, then run the stop screw back in. The thread has two starts, so the cap can go on 4mm too far out and still read infinity (focused at about 2m). Check the gap between cap rim and front plate at infinity: 6mm is right, 10mm is the wrong start.

### The back

- Ridge `ridge_G` 139.1mm, `ridge_w` 2.2, `ridge_h` 1.55, measured on a Linhof holder on 12 Dec. Groove = ridge + 0.4mm a side, ridge height + 0.5mm deep. Single datum; end bar 2.5mm clear.
- Mouth-side groove wall square. Image-side wall chamfered 0.7mm at the top.
- Mouth at `mouth_G` 156.4mm: about 15.6mm of holder sticks out to grip.
- `MouthRamp`: seat drops 4mm over the last 10mm, then 5.1mm of flat land to the groove.
- `Presser` empty: its flange rests on the guide tops and its face stands 0.5mm (`pp_pre`) proud of the holder's back. Holder seated: lifts 0.5mm. Ridge passing: 2.0mm. Unload by lifting the handle about 2mm and sliding out.

**Springs:** shoulder screw ISO 7379 4 x 16mm, M3 thread, seated on the wall top. Space under the head: 11.0mm empty, 10.5mm seated, 9.0mm with the ridge passing. Springs about 14 to 16mm free, solid under 8mm. Force is close to constant; set it by spring choice.

### The front

- Shutter hole: 35.0mm (`sh_bore` 34.6 plus `bore_fit` 0.4), the same as the v1.5 lens front, which the Compur Rapid fits. It was 34.8mm until 23 Dec. The cap floor is 3mm thick, also the same as v1.5.
- 8mm per turn: 2-start x 4mm pitch, right-hand, 94mm across, 90° V with 45° flanks (1.25mm deep). The Will Travel's is rounded, about 2mm deep.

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
- 6 M3x12 socket head screws (guide frame)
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
| Thread test r2 (0.3 boss, 0.4 boss, ring), sliced 22 Dec with 4 walls | `v2_thread_test_r2.3mf` | 1 | 40g | 1h06 |
| Back test (4 TestA parts) | `v2_back_test.3mf` | 1 | 41.4g | about 1h30 |
| Screen frame r3 + 4 clips | `../ground-glass-holder/print/v2_ground_glass_frame_r3_Elegoo.3mf` | 1 | 58.2g | 1h40 |
| Camera parts (Body + Cap + clips; GuideFrame; Presser; GGScreen) | `v2_camera_parts_r2_Elegoo.3mf` | 4 | about 363g | about 11h25 |
| Grip + thumbwheel (15 Dec) | `v2_grip_Elegoo.3mf` | 1 | 41.8g | 1h17 |
| **Whole project** | | | **about 544g** | **about 16h57** |

About £9.80 of PETG at £19.36 a kilo. Expect 20 to 30% more with 4 walls and 25% infill on the Body and Cap (an estimate, not sliced). The body doesn't need supports. These figures are from before the 22 Dec changes, so slice again.

**The printed body is `v2_body_r5_ready.3mf`** (printed 28 Dec, with the depth of field marks and lettering). Its bottom nut slot is blocked, so only the left-side socket takes a nut. For a reprint, use `v2_body_r6.3mf`, which fixes that: geometry only, not sliced yet, same settings. The r5 project is the body alone, back-down, set up for ElegooSlicer with 0.16mm layers, 4 walls, inner/outer/inner wall order, 60mm/s outer walls, no supports or brim, and the seam painted down a bottom edge of the taper. Press Slice plate after opening it. About 210g and 6h48.

The cap prints separately, front-down, so the body doesn't get a band where the cap finishes. Use `v2_cap_r6_ready.3mf`, set up for ElegooSlicer with the same settings (printed 28 Dec, about 70g and 2h23). The cap in `v2_body_cap_r5.3mf` and older still has raised ticks.

**Guide frame, shims and presser** (also exported 23 Dec, geometry only, same settings): `v2_guide_frame_shims_r3.3mf` has the guide frame, body side down, and four focus shims. `v2_presser_r3.3mf` has the presser, back face down.

**Don't print the older camera-parts files.** Both r2 files have the old 32mm cap and the body before the 22 Dec changes, and the sliced one is sized for the old 10.7mm holder guess. Print the screen from the ground glass project.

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
| `print/v2_thread_test_r2.3mf` | Thread test, 45° flanks. Works |
| `print/v2_thread_test.3mf` | First thread test, trapezoidal. Jams, don't print |
| `print/v2_back_test.3mf` | Back test |
| `print/v2_first_prints_Elegoo.3mf` | First prints: tests plus screen and clips |
| `print/v2_body_r6.3mf` | Body with the bottom nut slot fixed, geometry only. Use this for a reprint |
| `print/v2_body_r5_ready.3mf` | Body with the lettering, set up for ElegooSlicer. As printed; bottom nut slot blocked |
| `print/v2_cap_r6_ready.3mf` | Cap with engraved ticks, set up for ElegooSlicer. As printed |
| `print/v2_cap_r6.3mf` | Cap with engraved ticks, geometry only |
| `print/v2_body_cap_r5.3mf` | Body and cap, geometry only: real focus thread, depth of field marks and lettering. Both superseded by r6 |
| `print/v2_body_cap_r4.3mf` | The same without the lettering. Superseded |
| `print/v2_body_cap_r3.3mf` | As r4, without the depth of field marks. Superseded |
| `print/v2_guide_frame_shims_r3.3mf` | Guide frame and four focus shims, not sliced |
| `print/v2_presser_r3.3mf` | Presser, not sliced |
| `print/v2_camera_parts_r2.3mf`, `..._r2_Elegoo.3mf` | Camera parts, after the funnel and chamfers. Out of date, don't print |
| `print/v2_camera_parts.3mf`, `..._Elegoo.3mf` | Camera parts, before the funnel. Superseded |
