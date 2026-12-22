# v1.5: pinhole body, lens front

The v1 body adapted for a Schneider Angulon 90mm f/6.8 in a Compur Rapid shutter. A stopgap to get the lens shooting before v2.

- Model: [`cad/Pinhole4x5_v1.5.sc`](cad/)
- Exports: [`export/`](export/)
- Test prints: [`print/`](print/)

## Spec

| | |
|---|---|
| Lens | Schneider Angulon 90mm f/6.8, Compur Rapid 0 shutter |
| Focus | Fixed, set by shims for f/22 (`shim_allow` 2mm, centred on FFD 90: covers 89 to 91) |
| Front | Fully unscrews, so the lens front and pinhole front can be swapped |
| Focusing screen | `FocusScreen`, a holder-shaped dummy with ground glass |
| Hood | Fabric on a printed frame, held up by wire bails, usable in the field |

No helicoid. Focusing belongs to v2.

## Changes from v1 (12 Dec 2026)

From [`slot-fit-review.md`](../docs/design-reviews/slot-fit-review.md):

- Rail gap raised: `sp_gap` = `rib_h + 0.4mm`, so the rails are a backstop rather than a running fit.
- Single datum at the ridge: end wall moved 2.5mm clear (`end_clr`).
- Wider and deeper groove (0.4mm a side, ridge height + 0.5mm deep).
- Mouth-end springs (`BumpT2`, `BumpB2`) back on.
- Lead-ins at fixed coordinates.

## Known problems

- **The holder can't come out cleanly.** The groove's square mouth-side wall is a detent that holds against the dark slide pull, which is the point, but the fixed rails stop the holder lifting enough to release it. Every design compared (Graflok, Will Travel, Vega) solves this by letting the whole presser lift. v2 does that.
- **The holder sits 5.75mm inside the mouth**, so there's nothing to grip.
- **`rib_*` is still the suspect band**, not the real ridge. Nothing has been measured on a Linhof holder yet.
- **Flange distance.** Set 18 Dec: `lens_ffd` 90mm (Schneider's published figure; Kolve's Will Travel uses 88). `y_lb` is now `-(lens_ffd + focus_ext - shim_allow/2) + rb_t`, so the 0 to 2mm shim stack covers a real FFD of 89 to 91mm and Schneider's 90 takes 1mm (two 0.5mm shims). Set the final stack by focusing at infinity on the ground glass with a loupe. The shutter sits in a 100mm pit (`rec_r` 50, was 31 in r1, which was too tight for the rim and levers), flange on the front face of the 3mm lensboard, shims between; retaining ring from inside the camera.

v2's `GGScreen` replaces `FocusScreen`.

Screws, springs and washers for the RetroBack, LensFront and back test: [`HARDWARE.md`](HARDWARE.md).

## Files

| File | What |
|---|---|
| `cad/Pinhole4x5_v1.5.sc` | The model |
| `export/preview_Body.stl` | Body |
| `export/preview_Retainer.stl` | Retainer |
| `export/preview_LensFront.stl` | Lens front |
| `export/preview_Shim.stl` | Focus shim |
| `export/preview_Clamps.stl` | Clamps |
| `export/preview_FocusScreen.stl` | Focusing screen frame |
| `export/preview_HoodBase.stl`, `preview_HoodTop.stl` | Hood frame |
| `export/preview_Bails.stl` | Wire bail guides |
| `export/Pinhole4x5_assembly.step` | Assembly, exported 11 Dec from the v1 file while the lens front was being developed there |
| `print/Pinhole4x5_LensFront_FFD90.3mf` | Lens front and one 0.5mm shim, raw SolidCraft export in model coordinates (18 Dec, FFD 90 ±1) |
| `print/Pinhole4x5_LensFront_FFD90_Elegoo.3mf` | ElegooSlicer project (r2, 18 Dec): lens front only, outer face down, Rapid PETG, 0.16mm, 3 walls, tree supports under the lensboard ring |
| `print/Pinhole4x5_TestB_front.3mf`, `..._ElegooSlicer.3mf` | Front test: front, shutter mount, clamp, hood |
