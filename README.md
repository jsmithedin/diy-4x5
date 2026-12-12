# diy-4x5

A 3D-printed 4x5 sheet film camera, in a few versions. It started as a pinhole camera, picked up a Schneider Angulon 90mm along the way, and is now becoming a lens-only design with a helicoid-style focusing cap.

Everything is modelled parametrically in SolidCraft and printed in PETG on an Elegoo Centauri Carbon 2. The camera takes standard 4x5 double dark slides (tested against Linhof holders).

## Versions

| Folder | What it is | Status |
|---|---|---|
| [`v1-pinhole`](v1-pinhole/) | Pinhole camera, 100mm, 0.35mm pinhole (f/286) | Printed. Holder fit needs work |
| [`v1.5-pinhole-lens`](v1.5-pinhole-lens/) | The v1 body with a front for the Angulon 90mm, fixed focus by shims at f/22 | Designed, partly test printed. Superseded by v2 |
| [`v2-lens`](v2-lens/) | New lens-only body: rotating focus cap, spring presser back, ¼-20 mounts | Design complete, waiting on measurements and test prints |
| [`ground-glass-holder`](ground-glass-holder/) | Ground glass frame that slides in like a dark slide | Designed (lives in the v2 model) |

## Layout

Each version folder uses some or all of:

```
<version>/
  README.md   what it is, decisions, known problems
  cad/        SolidCraft models (.sc)
  print/      ElegooSlicer / slicer projects (.3mf)
  export/     STL and STEP exports
```

[`docs/design-reviews`](docs/design-reviews/) holds the longer write-ups that fed the design: the holder slot fit review, and comparisons with the Vega back and a downloaded ground glass holder.

## Working with the repo

All `.sc`, `.3mf`, `.stl` and `.step` files are stored in Git LFS, because a 3MB CAD file committed thirty times is 90MB of history. Install it once before cloning:

```sh
brew install git-lfs
git lfs install
git clone git@github.com:jsmithedin/diy-4x5.git
```

SolidCraft writes `.bak` and `.~*.lock` files next to the models. They're ignored.

Open work is tracked in [GitHub issues](https://github.com/jsmithedin/diy-4x5/issues), labelled by version and by type (measurement, test print, hardware, cleanup).

## Print settings

Unless a version README says otherwise: Elegoo Rapid PETG, 0.16mm Optimal profile, 2 walls, 15% infill, supports off. The v2 body must never be printed with supports on (see the v2 README for why).

## Credits

No geometry has been copied from other designs, but ideas and reference numbers came from:

- Morten Kolve's **Will Travel 4x5** (CC BY-NC): the 88mm flange distance for the Angulon 90mm, the light-trap groove proportions and the rotating focus cap.
- Vegatype's **Vega 4x5** rear standard, a remix of Drew Nikonowicz's Standard 4x5 (CC BY-NC-SA 4.0): the sprung back, the mouth ramp and the chamfered groove wall.
- A downloaded ground glass holder of unknown origin: the finger hole and the rounded ridge top.

The source files of those designs are not in this repo.

## Licence

[CC BY-NC-SA 4.0](LICENSE). Print it, change it, share it, credit it, don't sell it.
