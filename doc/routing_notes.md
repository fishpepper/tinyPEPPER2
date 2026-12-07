# ESC1 routing notes

## Shove mode (KiCad interactive router)

The interactive router has three modes:

- **Highlight collisions**: routes through anything and only marks the clashes.
- **Walk around**: finds a path around existing copper, never moves it.
- **Shove**: pushes existing tracks and vias aside (keeping clearance) so the new track fits.
  Pads and footprints never move, and locked tracks stay put.

How to use it:

- Route > Interactive Router Settings, set Mode to Shove (it stays set for the project).
- Route a track (X) as usual; neighbouring tracks slide out of the way as you draw.
- Drag an existing track or via with D; it shoves its neighbours too.
- Backspace drops the last segment while routing, Esc cancels; nothing is placed until you click.
- Run DRC afterwards anyway.

## Still open in ESC1 (as of commit 68fda91)

1. **D1 cathode** (D1 pad 1, front) to VB_A (back track at y 102.35 / C9 pad 2).
   The only via spot between D1 and D2 is around (123.35, 102.1). It is blocked on the back by
   the HO3 via at (123.10, 101.81) and on In3 by HO3's diagonal. Move the HO3 via about 0.5 mm,
   redraw its In3 line, then drop the D1-K via.
2. **R13 GND pad** (back, 114.54, 99.81). A via fits around (115.1, 100.8) once the phase B back
   diagonal there and the HO2 In3 diagonal (113.79, 99.81 -> 117.39, 103.41) are shoved aside.
3. **P1.0** (MCU pin 14 -> U3 pin 3). A via near (117.6, 103.2) needs P1.1's front track
   (y 103.68) nudged down about 0.15 mm; the U3-VCC back track at y 102.85 is the other limit.
   The old front stub towards (111.80, 104.26) can go.
4. **P1.3** (MCU pin 10 -> U3 pin 23). Via around (117.0, 104.96), then a back route under
   P1.1's via into pin 23; P1.5's back diagonal needs a small nudge.

## Board rules in use

- 6 layers: F signals, In1 GND, In2 VCC, In3 signals, In4 GND, B signals.
- Vias 0.5/0.3 minimum, tracks 0.1524 minimum, clearance 0.1524.
- The phase pours (PHASE_x_ESC1_B, back) and the front VCC pour carry motor current;
  keep other tracks out of them.
- FET and bulk cap GND pads connect solid to the pour, not with thermal spokes.
