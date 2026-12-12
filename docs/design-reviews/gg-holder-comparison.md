# Downloaded ground glass holder vs v2 `GGScreen`

Source: `4x5groundglassholder.stl` (downloaded 12 Dec 2026, origin and licence unknown, not in this repo). One solid, 1876 triangles, 77cm³. Measured by ray-cast height maps and sections. 12 Dec 2026.

Frame below: x along the length (x = 0 is the leading end, the grip is at x = 190), z = 0 is the face that sits on the holder seat.

## What it is

A holder-shaped frame with the glass in an open pocket at the back. No clips, no springs, no cord channels: it's meant to slide into a back like a dark slide, which is the same idea as `GGScreen`.

| Feature | Download | v2 `GGScreen` (before the rework) |
|---|---|---|
| Size | 190 x 120.5 x 11.2mm | 172 x 121 x 10.7mm |
| Window | 120 x 95mm, 16mm from the leading end | 120 x 96mm |
| Glass pocket | 135 x 110mm, 6.37mm deep, open at the back | 122 x 100.5mm |
| Ledge under the glass | 7.5mm all round | 1mm at the ends, 2.25mm at the sides (if the window is centred under the glass) |
| Matte face from the seat | 4.83mm | 4.9mm (Vega 5.0mm) |
| Light-trap ridge | 138.0 to 139.8mm from the leading end, 1.8mm wide, 1.4mm tall, square sides to 0.9mm then a rounded top (about 0.5mm radius), full width | `ridge_G` 138.9, `ridge_w` 2.0, `ridge_h` 1.5, square |
| Grip | Through-slot 29.5 x 89.5mm, corners about 10mm radius, in the 18mm the frame runs past holder length | About 15.6mm of frame outside the mouth, no hole |
| Glass retention | None modelled (glue or tape, presumably) | Four `GGClip` turn-buttons |
| Corners | About 10mm radius | |

## What to take from it

1. **Ridge position, third source.** Kolve's Will Travel (about 140mm), the Vega groove (138.5 to 141.0mm) and this file (138.0 to 139.8mm) all agree. Still not a measurement of a Linhof holder. If the holders agree, 138.5 is a fair `ridge_G`.
2. **Round the top of the ridge.** A rounded ridge rides up the mouth ramp and under the presser more easily than a square one. Cheap on `GGScreen`, and it doesn't weaken the detent: the square lower sides still sit in the groove.
3. **Make the screen longer than a holder, with a finger hole.** It sits outside the body, so length past 172mm costs nothing in the back. A hole you can hook a finger through is easier to find and pull under a dark cloth than a 15.6mm edge, and it makes the screen impossible to mistake for a holder. Check the presser's grip handle doesn't foul it.
4. **Check the glass ledge on `GGScreen`.** 1mm at the ends is thin for a print. If the pocket prints oversize or the glass is cut small, the glass can tip through. Either shorten the window ends slightly or confirm the numbers after the thread and back tests.
5. **Matte face depth.** 4.83, 4.9 and 5.0mm across three designs. Leave `T` at 4.9 until the focus test on real holders.

## Not worth copying

- 11.2mm thickness: half a millimetre thicker than a holder. On v2 it would just add presser lift.
- The 135 x 110mm pocket: oversize for any 4x5 glass with no retention, so the glass would need gluing or packing. The turn-buttons are better.

Points 2, 3 and 4 were taken up the same day: see [`ground-glass-holder`](../../ground-glass-holder/).
