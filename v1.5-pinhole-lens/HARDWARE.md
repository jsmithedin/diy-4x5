# v1.5 hardware

Every screw goes straight into a printed pilot (2.7mm, `ins_d`). No heat-set inserts. If a body pilot strips, the frame strip at ±63.75mm is outside the tube, so drill through the 6mm frame and put an M3 nut on the front face.

Lengths below are worked out from the model: clamped thickness plus about 4mm of thread, never more than the pilot depth.

The pinhole front uses the same Clamp as v1: screws in [`../v1-pinhole/HARDWARE.md`](../v1-pinhole/HARDWARE.md).

## RetroBack (replaces the Retainer)

| Qty | Part | Goes in | Thread engaged |
|---|---|---|---|
| 4 | M3x12 socket head (ISO 4762) | Wall holes at 63.75mm either side, 7mm from the closed end and 36mm from the body's mouth end. Counterbore 5.9 x 7.5mm deep, 8mm clamped | About 4mm of the 5mm body pilot |
| 2 | M3x12 socket head | Ear holes past the mouth, 6mm from the body's mouth end. 8mm ears, plain 3.4mm hole | About 4mm of the 5mm body pilot |
| 4 | Shoulder screw, ISO 7379, 4mm shoulder x 16mm, M3 thread | Presser posts: through the presser flange (4.3mm holes) into the 6mm-deep pilots in the wall tops | Shoulder seats on the wall top |
| 4 | Alternative: M3x20 socket head (ISO 4762) | Presser posts, in place of the shoulder screws (used on Jamie's RetroBack, since the shoulder screws went to v2) | Wind into the 6mm wall-top pilots until the head stands 16mm above the wall top (about 4mm of thread); the presser slides on the thread in its 4.3mm holes. Don't use M3x16: no thread left at that height |
| 4 | Compression spring, see below | Over each shoulder screw, between the presser flange and the head | |
| 4 | M4 washer | Under each shoulder screw head, on top of the spring | |
| 1 | Flock or 0.5 to 1mm black foam | Under the plate, a frame round the window, all four sides | Light seal between plate and body |

Do not use M3x16 in the wall holes: it bottoms out in the 5mm body pilots before it clamps.

### Springs

Space under the shoulder screw head: 11.0mm with nothing in the back, 10.5mm with a holder seated, 9.0mm while the ridge rides over the seat. Force is close to constant across that range, so set it by spring choice.

From the assortment box:

| Spring (wire x OD x free length) | Use |
|---|---|
| **0.5 x 6 x 15** | Start here. 5mm inside diameter clears the 4mm shoulder |
| 0.6 x 7 x 15 | Stiffer, if a holder doesn't sit firmly or the dark slide pulls it out |
| 0.7 x 7 x 15 | Stiffest. Check it isn't solid by 9mm (squeeze it flat and measure) |
| 0.4 x 5 x 15 | Avoid: about 4.2mm inside, so it binds on the 4mm shoulder, and it's too weak |

Whichever you pick, it must still have travel left at 9mm compressed.

## LensFront

| Qty | Part | Goes in | Thread engaged |
|---|---|---|---|
| 4 | M3x6 socket head | Corner holes, into the body's front bosses. 2mm of plate under the counterbore, 6mm pilots | About 4mm. M3x8 would bottom out |

Shutter is held by its own retaining ring. Focus shims (`FocusShim`, 0.5mm each) as needed, up to 2mm. Start with two (1mm) for Schneider's 90mm FFD; fewer if the lens's real FFD is shorter, more if longer.

## Back test (`TestRB_Back`, printed 12 Dec)

This one was printed before the screw change, so it has 4.7mm counterbores and 4mm ears.

| Qty | Part | Goes in | Notes |
|---|---|---|---|
| 2 | M3x12 socket head | Wall holes | Only about 2mm of thread. Snug, not tight. M3x16 would bottom out |
| 2 | M3x12 socket head + about 3mm of M3 washers | Ear holes | Or leave them out: the wall screws are enough for a test |
| 2 | Shoulder screw 4 x 16, M3 | Post pilots at the mouth end, through v2 `TestA_Presser` | |
| 2 | Spring 0.5 x 6 x 15 | Over the shoulder screws | |
| 2 | M4 washer | Under the heads | |

Take the Retainer off the body first.

## Retired: Retainer

The old v1/v1.5 Retainer used 6 x M3x16 into the same body pilots (3.5mm counterbores in 15.3mm walls). Those screws are too long for the RetroBack.
