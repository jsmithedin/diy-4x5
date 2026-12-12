# Vega 4x5 rear standard vs the v2 back

Source: Vegatype's Vega 4x5 rear standard, a remix of Drew Nikonowicz's Standard 4x5, published 20 Nov 2025, CC BY-NC-SA 4.0 (not in this repo). Parts: `film-holder.stl`, `ground-glass-holder.stl`, `rear-standard.stl`, `rear-fork.stl`, `top-clip.stl` (x2), `bottom-clip.stl`, `lock.stl` (x2), `handle.stl`, plus the Printables PDF. Numbers below are measured from the STLs by section and ray probe. 12 Dec 2026.

Naming trap: in the Vega files "film holder" is the camera's back frame, not a dark slide. Below, "holder" means a Linhof double dark slide and "back frame" means the Vega's `film-holder.stl`.

At the time of this review, v2 still had a fixed slot. It now has a spring presser plate, which came out of section 2.

## How the Vega back works

It's a Graflok-style sprung back, not a slot.

- The **back frame** (163.8 x 163.8 x 18.8mm, square so it can be refitted for portrait or landscape) clips to the rear standard. Its rear face is the holder seat.
- The **ground glass frame** (152 x 120.8 x 14mm) sits on that seat between two guide walls, held down by two 10cm elastic cords (1.5 to 3mm) tied through slots in the back frame and running in channels along the long edges of the GG frame's rear face.
- To load, the holder is pushed in **between the back frame and the GG frame**. The GG frame lifts off by the holder's thickness, and the cords press the holder onto the seat. A handle on the GG frame sits at the mouth.
- "When you feel a click" the holder's ridge has dropped into the groove. To remove it you **pull the holder backwards** (away from the lens), lifting the GG frame against the cords until the ridge clears, then slide it out.
- Two printed leaf-spring `lock` parts fit on the GG frame. From the files alone I can't say exactly what they bear on; the instructions only describe the click.

There are no fixed rails over the holder and no printed springs. The only restraint behind the holder is the cord-loaded GG frame.

## Measured geometry

Distances along the slot are from the closed-end wall, so they read like "from the leading end" numbers if the holder touches that wall.

| Feature | Vega | v2 at the time |
|---|---|---|
| Light-trap groove width | 2.5mm | `ridge_w` + 0.8 (2.8mm on placeholders) |
| Groove depth | 2.2mm | `ridge_h` + 0.5 (2.0mm on placeholders) |
| Groove, mouth-side wall | Square, 141.0mm from end wall | Square |
| Groove, image-side wall | Square for the bottom 1.3mm, then chamfered about 60° to the face; floor edge at 138.5, top edge at 137.2 | Square |
| Groove runs | Full width between the guide walls (122mm) | Full width |
| Mouth lead-in | Ramp rising 4mm over 10mm (about 22°), then a 5.5mm flat land to the groove | 1.5mm 45° chamfer (`MouthLeadIn`) |
| Mouth edge | 156.4mm from end wall | Holder end sits 5.75mm inside the mouth |
| End wall | Yes, 9.8mm tall, at the closed end | Moved 2.5mm clear of the holder (`end_clr`) |
| Guide walls | 122.0mm apart, 9.8mm above the seat | `ret_w` 8mm walls |
| Rear restraint | Whole GG frame on elastic cord | Rails at `ridge_h` + 0.4 plus four spring fingers |
| GG matte face from seat | 5.0mm (ledge 5.0mm behind the GG frame's front face, pocket 127.5 x 101.8mm, 4.8mm deep) | `T` 4.9mm |
| GG frame mouth edge | Chamfered about 61°, 10mm deep, to open a wedge for the holder's leading edge | n/a (screen goes in the slot like a holder) |

## What it tells us about v2

### 1. The ridge position (cross-check for `ridge_G`)

The Vega is built for standard holders and its groove sits 138.5 to 141.0mm from the end wall. That agrees with the slot-fit review's estimate of about 140mm, and not with the old 159.6mm band. It's a second source, not a measurement: the Linhof holders still need measuring. If they agree, `ridge_G` of about 138.5 is a sensible first value.

The Vega locates twice (end wall and groove) with a 2.5mm groove. The chamfered image-side wall is what makes that tolerable: if the holder bottoms on the end wall slightly short, the ridge sits on the slope instead of jamming on a square edge. Our single-datum approach is still cleaner. Worth stealing the chamfer anyway: it costs nothing on the side that doesn't resist the dark slide pull.

### 2. "The holder can't come out" (v2's first open problem)

The Vega keeps the square mouth-side wall and solves removal by letting the whole presser lift. That's the same answer as Graflok and Will Travel. Nobody in this sample angles the detent wall.

Three ways to apply that to v2, in order of how much of the slot survives:

1. **Keep the slot, sprung retainer.** Replace the fixed rails with a retainer plate that floats on springs or cord and is guided by the guide walls. Pull back on the holder, the plate lifts, the ridge clears. Keeps the guide walls and the "can't fall out" feel, loses the fixed backstop.
2. **Keep fixed rails, raise the gap.** Set the rail gap to at least ridge height + groove depth margin (about 2.5mm on placeholders) so a backwards pull can lift the ridge out against the spring fingers alone. Simplest change, but the holder is then held only by finger preload, and the fingers become the light seal.
3. **Go Vega/Graflok.** Drop the slot. Sprung GG frame on cord, holder goes between it and the body face. Also fixes the screen problem: the GG lives in the back permanently, so no separate `FocusScreen` with a copied ridge.

Option 1 is the closest to what you've said you like about the slot. (v2 went with option 1.)

### 3. No grip at the mouth (v2's second open problem)

The Vega's mouth edge is 156.4mm from the end wall. With a 172mm holder that leaves about 15.6mm sticking out to grip, against v2's holder sitting 5.75mm inside. Check the holder length before copying the number.

Knock-on: if the v2 mouth moves in to about 156mm from the leading end, the 11.9mm band at 159.6 to 171.5 is entirely outside the body. `BandReliefFace`, `BandRamp` and `RailReliefR/L` would go, and so would the problem of the ridge dropping into the band channel and climbing out at 83mm. That's a lot of fiddly geometry removed by making the frame shorter.

### 4. Lead-in

The Vega ramps the mouth 4mm over 10mm rather than a 1.5mm chamfer. A long shallow ramp is kinder to a ridge arriving at speed. In v2 the lift is capped by the rail gap, so the ramp only helps if the rails allow the lift (see 2).

### 5. Springs

Elastic cord replaces printed springs. It's replaceable, doesn't creep the way a preloaded PETG finger can, and the force is set by cord length. v2's finger strain (about 1.9%) stops being a question if option 1 or 3 is chosen. If the fingers stay, they're only loaded with a holder in, which helps.

### 6. Focal plane

Vega puts the GG matte face 5.0mm behind the seat, v2 uses 4.9mm. The nominal holder depth is about 4.8mm, so both sit on the deep side. Not worth changing on this evidence; the focus test on real holders decides it.

## Not relevant to v2

- The square rotating back frame and top/bottom clips (v2 rotates the whole camera on its mounts).
- Forks, tilts, shifts, bellows frames.

## Licence

CC BY-NC-SA. Taking ideas is fine. Copying Vega geometry into v2 files would make shared v2 files share-alike and non-commercial. (This repo is CC BY-NC-SA 4.0 anyway.)
