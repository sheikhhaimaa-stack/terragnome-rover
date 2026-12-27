# TerraGnome tracked rover

![TerraGnome rover](images/rover.jpg)

> **Buy and measure the parts before cutting.** This version has room for the batteries, motor drivers and cut-off at the sizes shops list. See [ELECTRICAL_LAYOUT.pdf](docs/ELECTRICAL_LAYOUT.pdf). Listed sizes can be wrong, so get a price quote now but hold the cutting until you have measured the real parts. Throw away any drawings from before 27 December 2026: many plates changed.

A small tracked rover, about 33 cm long and 10 to 11 kg, that carries a camera along a wheat lane. It is 27 cm wide, so it needs an open lane of about 35 cm. It does not fit between normally sown wheat rows. This folder holds everything needed to see, quote, make and assemble it. No 3D Builds account is needed. All sizes are in mm.

## Where to look

| I want to | Open |
|---|---|
| **See every CAD part** in 3D, with its files | [cad/PARTS.md](cad/PARTS.md) |
| **Turn the whole rover** in the browser | [cad/view/WHOLE_ROVER.stl](cad/view/WHOLE_ROVER.stl) |
| **Get it CNC cut** | [cnc](cnc), or send the shop [this ZIP](cnc/TerraGnome-3-cnc.zip) |
| **Know why each electrical part was chosen** | [docs/ELECTRICAL_SELECTION.md](docs/ELECTRICAL_SELECTION.md) |
| **See where each electrical part goes**, with sizes in mm | [docs/ELECTRICAL_LAYOUT.pdf](docs/ELECTRICAL_LAYOUT.pdf) |
| **Read the simulation results** | [docs/SIMULATION_ANALYSIS.md](docs/SIMULATION_ANALYSIS.md) |
| **Compare it with other robots and datasheets** | [docs/LITERATURE_CHECK.md](docs/LITERATURE_CHECK.md) |
| Read all three reports as one PDF | [docs/DESIGN_REPORT.pdf](docs/DESIGN_REPORT.pdf) |
| Build it | [build/BUILD_GUIDE.pdf](build/BUILD_GUIDE.pdf) |
| Buy the parts | [build/SHOPPING_LIST.xlsx](build/SHOPPING_LIST.xlsx) |
| See what is assumed or unsolved | [CHECK_REPORT.pdf](CHECK_REPORT.pdf) |
| Watch it drive | [simulation/TRY_IT.mp4](simulation/TRY_IT.mp4) |

## Folders

| Folder | What is in it |
|---|---|
| [`source`](source) | The original 3D Builds files, unchanged. Plain text, for exact sizes |
| [`cad`](cad) | STEP files to edit: the whole rover, and one file per custom part. Files for 3D printing too |
| [`cnc`](cnc) | For the shop: DXF, STEP, drawings and the cut list |
| [`docs`](docs) | How the electrical parts were chosen, and the simulation analysis |
| [`build`](build) | Build guide, shopping list, bolt list, and what to measure first |
| [`simulation`](simulation) | Driving film, stress tests, and pages that work without internet |

The same part has the same name everywhere, such as `inner_plate.step`, `inner_plate.dxf` and `inner_plate.pdf`.

## Before cutting any metal

1. Read [CHECK_REPORT.pdf](CHECK_REPORT.pdf). It lists what is assumed, and what to solve first.
2. Buy the tracks, wheels, motors, bearings, bushes, batteries and power bank. Measure them with [MEASURE_FIRST.pdf](build/MEASURE_FIRST.pdf).
3. Ask the shop about the bumper arms and bracket. They have very short edges beside their bends.

## Power and cooling

- Two 3S 5200 mAh LiPo batteries run the motors, the ESP32 and the exhaust fan.
- A slim 10,000 mAh power bank (5 V, 3 A) runs only the Raspberry Pi. It sits in its own sealed box on the hatch. Its maker rates it for 5 to 35 °C.
- A 40 mm, 12 V fan blows warm air out at the tail. Clean air comes in at the nose through a washable filter. Both openings sit under hoods that face down.
- A temperature sensor in the box should warn you when the filter clogs.
- The box is no longer sealed: keep the rover out of rain and standing water.

![Inside the rover](images/inside.jpg)

## Pages that work without internet

Download these, then double-click them. GitHub shows only their code.

- [TerraGnome_offline.html](simulation/TerraGnome_offline.html): drive it, open it up, and step through the build
- [Electrical_bench_offline.html](simulation/Electrical_bench_offline.html): the working circuit, where you can unplug parts

## Safety

The sizes, strength and driving results come from a computer model, not from a built rover. The programs for the ESP32 and Raspberry Pi are not written yet. Have someone qualified check the design, the wiring and the finished rover before it is used.

## Contact

Aima Shaikh, sheikhhaimaa@gmail.com
