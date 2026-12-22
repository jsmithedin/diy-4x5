# Ground glass holder

A ground glass frame shaped like a dark slide. It slides into the v2 back like a holder, you focus under a dark cloth with a loupe through the presser opening, then swap it for a real holder.

The geometry lives in the v2 model as the `GGScreen` and `GGClip` bodies ([`v2-lens/cad/Lens 4x5 v2.sc`](../v2-lens/cad/)). This folder holds its print projects and notes. It replaces v1.5's `FocusScreen`.

## Spec

| | |
|---|---|
| Frame | 121 x 200 x 11.5mm: holder width and thickness (measured Linhof holder, 12 Dec), 28mm longer than a holder (`scr_ext`) |
| Grip | 70 x 20mm finger hole in the extension (5mm corner radii), clear of the presser handle; 8mm radius on the grip-end corners |
| Ridge | Same as a holder's light-trap ridge (`ridge_G`, `ridge_w`, `ridge_h`), 0.5mm radius on top so it rides up the mouth ramp, square sides so it still sits in the groove |
| Glass | 100 x 122 x 1.8mm (measured 17 Dec), in a 100.5 x 122.5mm pocket at the back (`gg_clr` 0.25mm a side) |
| Matte face | At the film plane: z = 0, 4.9mm from the seat (`T`) |
| Seat | 0.5mm flat land (`scr_land`) then a 45° chamfer up to the window, so it prints back-down without supports |
| Window | 96 x 118mm. The glass overlaps it by 2mm at the ends, so it can't tip through if the pocket prints oversize. Costs 1mm of image at each end, on the screen only |
| Retention | Four `GGClip` turn-buttons: 10mm discs with a flat, M3 countersunk screw into a 2.5mm pilot. The recess floor sits level with the glass back, so the disc overlaps the glass by 1.25mm and sits 2.3mm below the frame's back |
| Volume | About 115cm³ |

Prints back-down. Seated, it touches the body and guide frame only at faces, with the ridge in the groove.

## Why it's longer than a holder

It sits outside the body, so the extra length costs nothing in the back. A finger hole is easier to find under a dark cloth than a 15mm edge, and you can't mistake the screen for a loaded holder.

The comparison that led to this, the rounded ridge and the wider glass ledge is in [`docs/design-reviews/gg-holder-comparison.md`](../docs/design-reviews/gg-holder-comparison.md).

## Print

| File | What |
|---|---|
| `GGScreen_r4.stl`, `GGClip_r4.stl` (in `~/stuff/v2grip`, not yet sliced) | Next: pocket and clips fitted to the measured glass (100 x 122 x 1.8mm). Slice as r4 |
| `print/v2_ground_glass_frame_r3_Elegoo.3mf` | Screen and 4 clips re-exported for the measured holder (11.5mm thick, ridge at 139.1mm). Rapid PETG, 0.16mm Optimal, supports off: 58.2g, 1h40 |
| `print/v2_ground_glass_frame_r2_Elegoo.3mf`, `..._r2.3mf` | Reworked screen, but sized for the old 10.7mm holder guess. Superseded |
| `print/v2_ground_glass_frame.3mf` | First version, before the rework. Superseded |

## Hardware

- Ground glass, 100 x 122 x 1.8mm, matte side towards the lens
- 4 M3x8 countersunk screws for the clips
- A loupe and a dark cloth
