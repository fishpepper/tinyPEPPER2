# openBLS_ESC -- a small 4in1 BLHeli_S ESC -- 2-3S, 12A edition

Forked from [fishpepper's tinyPEPPER2](http://fishpepper.de/projects/tinyPEPPER2) and updated to build with a current version of KiCad.

![openBLS_ESC render](doc/openBLS_ESC_render.png)

This branch reworks the original 1-2S, 4.8A board for higher current.
Each channel uses an FD6288Q gate driver and three SIZ340DT dual N-channel
half bridges with bootstrap high side drive.

The outer dimensions are 29.5x29.5mm with a 25.5mm hole-to-hole spacing.
Of course it also runs BLHeli_S / Bluejay.

Key features:

- 25.5x25.5mm hole-to-hole spacing
- BLHeli_S / Bluejay with DSHOT300
- 2S or 3S operation (the gate driver needs at least 5V, so 1S does not work)
- designed for 12A per motor (not yet tested)
- motor pads grouped per ESC on the top and bottom edges, RC inputs on the left edge, battery pads on the right edge

This work is published under the CERN open hardware license v1.2.
Feel free to use the design - but make sure to give proper credit
and release all modifications under the same license!
See LICENSE.txt for details!

THIS COMES WITH NO WARRANTY! BUILD, FLY, AND USE AT YOUR OWN RISK!

## Build your own

For the current six-layer 2-3S board, use the [fabrication ZIP](production/openBLS_ESC.zip).
For assembly, use the [BOM](production/bom.csv) and [placement file](production/positions.csv) from the same export.

The [archived fabrication files](gerbers-1s-2s-20x20/) are for the earlier four-layer, 20x20 mm board that supports 1S or 2S.

Make sure to init the git submodule for the libraries in the
kicad_misc directory by calling git submodule init && git submodule update.
You will have to use a recent kicad version, i used the commit #efdfaeb
when i designed this circuit board. Older versions will probably not work.

## Flash BLHeli_S

look in efmflash dir
