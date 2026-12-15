# v2 hardware

Every screw goes straight into a printed pilot (2.7mm, `ins_d`, unless noted). No heat-set inserts.

| Qty | Part | Goes in | Notes |
|---|---|---|---|
| 8 | M3x12 socket head (ISO 4762) | GuideFrame into the body: 4 a side, counterbore 6.5 x 4.3mm, 7.2mm clamped | About 4.8mm into 5mm pilots: nearly bottoms out, so don't add washers |
| 4 | Shoulder screw, ISO 7379, 4mm shoulder x 16mm, M3 thread | Presser posts: through the presser flange (4.3mm holes) into the 6mm-deep pilots in the guide wall tops | Shoulder seats on the wall top |
| 4 | Compression spring, see below | Over each shoulder screw, between the presser flange and the head | |
| 4 | M4 washer | Under each shoulder screw head | |
| 4 | M3x8 countersunk (ISO 10642) | GGClip turn-buttons into the GGScreen (2.5mm pilots, 5.5mm deep) | |
| 1 | M3x10 socket head | Focus stop screw, radial, in one of the three stop block holes (2.5mm pilots, 6.5mm deep) | Back it out to take the cap off |
| 2 | 1/4-20 UNC hex nut, 7/16in across flats, stainless | Nut slots in the bottom and left-side webs | Check across-flats (11.3mm slot) and thickness (5.8mm) before printing |
| 1 | Arca plate or L-bracket with an anti-twist lip | 1/4-20 sockets | Ideally with a built-in level |
| 1 | 1/4-20 UNC x 3/4in hex head bolt (7/16in across flats) | Glued head-down into the GripWheel's hex pocket, through the Grip's base into either socket | 5/8in or 3/4in: both run fully through the nut; 7/8in would hit the end of the hole |
| 1 | Bullseye level, 12mm diameter | Glued into the 12.4 x 5mm pocket in the Grip's top end | Measure it before printing and change `lvl_d`/`lvl_dp` if needed; a taller one stands proud, which is fine |

Plus flocking for the bore, baffle tube and taper, a dark cloth and a loupe.

## Springs

Space under the shoulder screw head: 11.0mm empty, 10.5mm with a holder seated, 9.0mm while the ridge passes. Force is close to constant, so set it by spring choice.

| Spring (wire x OD x free length) | Use |
|---|---|
| **0.5 x 6 x 15** | Start here. 5mm inside diameter clears the 4mm shoulder |
| 0.6 x 7 x 15 | Stiffer, if a holder doesn't sit firmly or the dark slide pulls it out |
| 0.7 x 7 x 15 | Stiffest. Check it isn't solid by 9mm |
| 0.4 x 5 x 15 | Avoid: about 4.2mm inside, binds on the shoulder, too weak |

## Back test (`TestA_*`)

| Qty | Part | Goes in |
|---|---|---|
| 4 | M3x12 socket head | TestA guides into TestA_Frame (the two mouth-end screw positions a side) |
| 2 | Shoulder screw 4 x 16, M3 + spring 0.5 x 6 x 15 + M4 washer | Mouth-end post pilots through `TestA_Presser` |

The RetroBack back test uses the same `TestA_Presser` and post hardware: see `../v1.5-pinhole-lens/HARDWARE.md`.
