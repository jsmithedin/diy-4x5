# v1: pinhole

The first camera. A fixed-focal-length 4x5 pinhole box that takes standard double dark slides.

- Model: [`cad/Pinhole4x5.sc`](cad/)
- Slicer projects: [`print/`](print/)
- Screws for the pinhole clamp: [`HARDWARE.md`](HARDWARE.md)

## Spec

| | |
|---|---|
| Focal length | 100mm, fixed |
| Pinhole | 0.35mm, laser-drilled in 0.05mm stainless plate (bought) |
| Aperture | f/286 |
| Format | 4x5 sheet film, or RC paper for testing |
| Holders | Standard double dark slides (Linhof) |
| Orientation | Portrait by default |
| Mounting | Printed Arca-Swiss style feet for portrait and landscape, a bubble level for each, no tripod thread |
| Material | Black PETG on the Centauri Carbon 2 |

Screws and permanent fixings are fine on this one. It was never meant to come apart.

## The back

The holder slides into a fixed slot: rigid overhang rails over the holder, printed spring fingers pressing it onto the seat, and a groove for the holder's light-trap ridge. I like the slot because the holder can't fall out. It has also been the main source of trouble.

The holder won't push all the way home. [`docs/design-reviews/slot-fit-review.md`](../docs/design-reviews/slot-fit-review.md) traces this to the ridge being modelled in the wrong place (159.6mm from the leading end instead of about 140mm), a rail gap smaller than the ridge height, and the holder being located by both an end wall and the groove. v1.5 carries some of those fixes. v2 replaces the slot with a spring presser plate.

## Files

| File | What |
|---|---|
| `cad/Pinhole4x5.sc` | The model. v1.5 was split off from this on 11 to 12 Dec 2026, so early lens-front work is in its history |
| `print/Pinhole4x5_Body_ElegooSlicer.3mf` | Body |
| `print/Pinhole4x5_Retainer_ElegooSlicer.3mf` | Retainer (rails and spring fingers) |
| `print/Pinhole4x5_Body_and_Retainer.3mf` | Body and retainer on one plate |
| `print/Pinhole4x5_Front_ElegooSlicer.3mf` | Pinhole front |
| `print/Pinhole4x5_Shoe.3mf`, `..._ElegooSlicer.3mf` | Cold shoe |
| `print/Pinhole4x5_TestA_back_section.3mf`, `..._ElegooSlicer.3mf` | Back test: the 70mm of slot at the mouth |
| `print/Pinhole4x5_TestPlate.3mf`, `..._ElegooSlicer.3mf` | Test plate: back section, rail and shoe |

Files without `_ElegooSlicer` are the raw exports; the `_ElegooSlicer` versions carry the slicer settings.
