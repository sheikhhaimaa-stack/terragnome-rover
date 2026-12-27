# For the CNC shop

> **Buy and measure the parts before cutting.** This version has room for the batteries, motor drivers and cut-off at the sizes shops list. See [ELECTRICAL_LAYOUT.pdf](../docs/ELECTRICAL_LAYOUT.pdf). Listed sizes can be wrong, so get a price quote now but hold the cutting until you have measured the real parts. Throw away any drawings from before 27 December 2026: many plates changed.

All sizes are in mm. Quantities are for one rover.

**Quick way:** download [TerraGnome-3-cnc.zip](TerraGnome-3-cnc.zip) and send it to the shop. It holds everything below.

| Open first | What it is |
|---|---|
| [SHOP_PAGE.pdf](SHOP_PAGE.pdf) | One page: the job, materials and what to quote |
| [ALL_DRAWINGS.pdf](ALL_DRAWINGS.pdf) | Every shop drawing in one file |
| [CUT_LIST.xlsx](CUT_LIST.xlsx) | Each part's quantity, process, material, size and finish |

| Folder | What it is |
|---|---|
| [dxf](dxf) | Flat cutting outlines |
| [step](step) | 3D files for machining |
| [drawings](drawings) | One drawing per part |
| [hand_cut](hand_cut) | Rubber and foam. Keep these yourself, with 1:1 templates |

To see each part in 3D, open [PARTS.md](../cad/PARTS.md).

## DXF layers

| Layer | Meaning |
|---|---|
| CUT | Cut right through. Every outline is closed |
| ENGRAVE | Lettering on bank_lid, 0.4 deep, pocket between the outlines |
| CSK | Countersink edges, 90°, on the side shown |
| BEND | Bend centre lines, bend toward you |
| NOTES | Part name and material. Do not cut |

## Before cutting

1. **Buy and measure first** with [MEASURE_FIRST.pdf](../build/MEASURE_FIRST.pdf). Several cut sizes depend on parts you buy.
2. **Ask about the bends.** The bumper arms and bracket have very short edges beside their bends, so a shop may need extra material or may prefer to mill them.
3. **Do not cut the sprockets** until the real track is measured.
4. **Threads are not in the files.** Holes to tap are drawn at the drill size: M4 = 3.3, M5 = 4.2, M8 = 6.8.
5. **Bent parts** use an assumed K-factor of 0.40 and a 4 mm inside radius. Check the first one before bending the rest.
6. Have someone qualified check the design before it is made or used.
