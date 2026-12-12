# Film holder slot fit: review against the Will Travel back

Source files: `v1.5-pinhole-lens/cad/Pinhole4x5_v1.5.sc` (parameters and features), `preview_Body.stl`, `preview_Retainer.stl`, `preview_FocusScreen.stl`, compared with Morten Kolve's `Willtravel4x5-90_body_rX3.4_Jan21_90Angulon68_FFD88.stl` (CC BY-NC, not in this repo). Coordinates below are in the v1.5 model frame: y is the optical axis (film plane at y = 0, holder face at y = -T), and z runs along the slot, with the closed end at -z and the mouth at +z.

Symptom: the holder won't push all the way in. It stops where a ridge on the holder meets the back.

## 1. Check the ridge position first (most likely cause)

The model has one raised feature on the holder face: `rib_G` = 159.6, `rib_w` = 11.9, `rib_h` = 1.2. That puts an 11.9mm band right at the flap end (159.6 to 171.5 of 172).

The Will Travel back disagrees. Its light-trap groove is 2.5mm wide and 2.0mm deep, and it starts 3.0mm past the edge of its film opening (opening ends at x = 85.9, groove spans 88.9 to 91.4). The opening matches the 4x5 film window, so on a standard holder the light-trap ridge sits about 3mm outside the image area. With `film_cx` from 15.6 to 137.1, that puts the ridge about **140mm from the leading end**, roughly 20mm closer to the closed end than the model has it. The ridge is also narrow, 2.5mm or less, and probably taller than 1.2mm.

If that's right, the real ridge meets flat body face, not the groove. At 1.2mm or more tall it lifts the holder into the rails, which only allow 1.0mm (see 2), so the holder jams. The 11.9mm band at the flap end may be real, possibly the flap, but it's not the light trap.

The FocusScreen dummy is built from the same parameters, so it fits the body perfectly and can't reveal this. Only real holders will.

**Action:** measure two or three Linhof holders before changing geometry.
- Look for a narrow ridge just past the film window at the flap end. Record the distance from the leading end to its near edge, plus its width and height (use a depth gauge, not the caliper jaws).
- Check whether the 11.9mm band is a separate feature, and record its height.
- Add new parameters `ridge_G`, `ridge_w` and `ridge_h`. Keep `rib_*` as `band_*` if the band is real.

## 2. Allowed lift is smaller than the ridge (a jam even if position 1 is fine)

- Holder back sits at y = 5.8 and the rigid overhang rails at y = 6.8, so `sp_gap` = 1.0mm.
- Whatever ridge the holder has must ride over flat face on the way in: at least the 6mm land between the groove (ends z = 95.4) and the mouth (z = 101.4), and about 38mm if the ridge really is at 140.
- The holder needs to lift ridge height plus margin. At `rib_h` = 1.2 it can't. Tilting gets about 0.94mm at the end of the rails (z = 67.25), which is a hair inside the gap and leaves no margin for print error.
- `BandRelief` removes the rails near the mouth, which helps the trailing end but not the 140mm case.

Will Travel solves this with a fully sprung back: the whole ground glass frame lifts on bungee. The fixed slot can keep its security and still do the same thing:

- Set `sp_gap` to ridge height + 0.4mm, so the rails become a backstop rather than a running fit.
- Set spring bump preload so the bumps still push the ridge fully into its groove: `sp_pre` ≥ 0.3mm with the holder seated. That means a finger deflection of about 2mm during insertion. On the current 26.5mm × 3mm fingers that's about 1.3% strain, which is fine for PETG. If insertion feels stiff, lengthen the fingers to about 35mm or thin them to 2.5mm.

## 3. Re-enable the mouth-end springs

`BumpT2` and `BumpB2` are suppressed, so only the two bumps at z ≈ -38 press the holder down. The mouth end, where the ridge has to stay seated and where pulling the dark slide applies its force, is unsprung. The ridge can lift out of its groove when you pull the slide, which means a light leak, or the holder walking out. Re-enable both once 2 is done.

## 4. Pick one datum along the slot

The holder is currently located twice: by the end wall (`x_fr0` side, 0.25mm clearance at z = -76.6) and by the ridge groove (±0.25mm). Those two features are in different parts (wall in Retainer, groove in Body), joined by screws with clearance and printed 180mm long in PETG, so they will disagree by a few tenths. The margin is 0.5mm on one side: the ridge only seats if `rib_G` ≤ 160.1.

Standard backs, Will Travel included, use the ridge alone. It has no end stop on the back face.

- Let the ridge in the groove locate the holder.
- Move the end wall back to leave about 2.5mm clear at the leading end: `x_fr0 = x_far - 2.5mm - ret_w`.
- Widen the groove tolerance to 0.4mm a side for print variation (Will Travel's groove is roughly 2.5mm wide for a ridge of about 2mm). Make groove depth ridge height + 0.5mm, as Will Travel's 2.0mm deep groove suggests.

## 5. Lead-ins

The mouth edge of the body face (z = 101.4) and the rail ends are square, so the ridge meets a square edge.

- Add a 45° chamfer of about 1.5mm on the body face at the mouth, and on the rail ends at the mouth.
- Keep the groove's mouth-side wall square (or nearly so). It's the detent that resists the pull of the dark slide.
- If the 11.9mm band is real, run its relief out through the mouth on both faces. It isn't a light trap, so it doesn't need to cross a land at all.

## 6. Test before reprinting the body

`TestA_back_section` (70mm from the mouth, z 31.4 to 101.4) covers a ridge at both 140 (seated at z ≈ 63.8) and 159.6. Reprint that with the changes above and try three real holders. Then add felt or flocking along the groove.

## 7. Unrelated, but check: lens flange distance

The model uses `lens_ffd` = 90mm. Kolve's file for the same Angulon 90mm f/6.8 is named FFD88. A 2mm error is beyond `shim_allow` (1mm) and would move focus from hyperfocal to roughly 2m. Confirm infinity on the focus screen before fixing the shim stack.
