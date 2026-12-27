# TerraGnome tracked rover: CAD files (all sizes in mm)

```text
TerraGnome_full_assembly.step   the whole rover, 526 parts. Opens in FreeCAD, Fusion, SolidWorks, Onshape.
parts/                          one STEP for each custom part, 50 files, same names as the DXF and PDF files
print/                          STL and 3MF for the four 3D-printed parts

Good to know
- Threads are drawn as plain holes at the drill size: M3 = 2.5, M4 = 3.3, M5 = 4.2, M8 = 6.8. The drawings say which holes to tap.
- Bent parts are drawn with a square outside corner. A real bend has an 8 mm outside radius (4 mm sheet, 4 mm inside radius).
- bumper_arm_right and bumper_arm_left are mirror images.
- wheel_axle, spacer and pivot tube files have their length in the name.
- relay_board is a small circuit board soldered by hand. Its STEP only shows the space it takes.
- Wires, tracks and batteries are in the assembly to show where they go. Do not make them from it.
- Each part file sits in its own position, so a part may open away from the origin.
- Print the STL and 3MF at 100%. Units are mm.

Have someone qualified check the design before it is used.
```
