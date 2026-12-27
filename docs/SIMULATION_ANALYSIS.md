# Simulation analysis

Six kinds of simulation were run on the TerraGnome design before cutting any metal. This page says how each was set up, what it found, and how far to trust it.

> These are computer estimates, not tests of a built rover. "Estimated pass" means the design met its target in the simulation. Have someone qualified check the design before it is made or used.

## 1. Results in short

| Question | Result | Verdict |
|---|---|---|
| Do the main parts hold? | 6 of 6 strength tests are above the target factor of 2 | Estimated pass. The swing arm has the least to spare, at 2.14 |
| Can the motors pull it out of 40 mm of mud? | They give 3.1 times the torque needed for a moment, and their gears should take about 2.0 times that torque | Estimated pass |
| Does it cross rough ground and a ridge? | Yes, upright, in the three scenes shown. The ridge was crossed in 11 of 13 tries | Estimated pass, but it can get stuck on a ridge |
| Does the suspension help? | About 29% less jerk than fixed wheels | Kept |
| How long does it run? | About 3.6 hours on damp soil at 12 cm/s, likely 2.7 to 4.6 | Estimate. Measure it |
| Do the safety cut-offs stop the motors? | Yes in all 8 faults tried. 4 of them need the ESP32 program, which is not written yet | Must be tested on the real rover |
| Does the box stay cool? | About 48 °C inside on a 35 °C day with a clean filter. Sealed, it would reach about 70 °C | Rough estimate. Measure it |

## 2. Strength

**Setup:** each part was loaded on its own in a stress solver, with one steady load. The safety factor is the load that would start to bend the part for good, divided by the test load. The target is 2.

| Test | Part and material | Load | Highest stress | Yield limit | Most it bends | Factor |
|---|---|---|---|---|---|---|
| Hard bump | Swing arm, 6061-T6, 4 mm | 105 N at the wheel axle | 126 N/mm² | 276 | 0.70 mm | **2.14** |
| Mast knock | Deck, 6061-T6, 4 mm | 40 N sideways at the mast top | 91 N/mm² | 276 | 0.25 mm | 3.0 |
| One-hand lift | Carry handle, 5052-H32, 4 mm | 287 N on the grip | 34 N/mm² | 160 | 0.32 mm | 4.7 |
| Side knock | Inner side plate, 6061-T6, 3 mm | 165 N sideways and 242 N tipping | 36 N/mm² | 276 | 0.17 mm | 7.6 |
| Axle at motor stall | Drive axle, 304 stainless | 3.73 N·m twist | 23 N/mm² | 215 | Under 0.01 mm | 9.2 |
| Sprocket at stall | Sprocket, acetal | 3.73 N·m twist | 3.2 N/mm² | 60 | Under 0.01 mm | 18.7 |

| | |
|---|---|
| ![Hard bump on a swing arm](img/st_hard_bump.jpg) | ![Mast knock on the deck](img/st_mast_knock.jpg) |
| **Hard bump, swing arm** | **Mast knock, deck** |
| ![One-hand lift](img/st_one_hand_lift.jpg) | ![Side knock](img/st_side_knock.jpg) |
| **One-hand lift, carry handle** | **Side knock, inner plate** |
| ![Axle at stall](img/st_axle_stall.jpg) | ![Sprocket at stall](img/st_sprocket_stall.jpg) |
| **Axle at motor stall** | **Sprocket at stall** |

Dark red is the highest stress. The bending is drawn much larger than it is.

**What it means:**

- The swing arm is the weakest tested part. Do not add weight without running this test again, and avoid hard hits at speed.
- The mast result depends on how the edge of a held hole is read. The raw peak there is 185 N/mm². Taken as real, that would give a factor of 1.5, below the target. The solver treats it as an effect of the perfectly rigid support.
- All six tests were run again after the box was made taller, and once more after the vents were added. With the taller box, the arms would have dropped just under the target with the extra weight, so their neck was made wider.

**Not covered:** screws, glue, bearings, springs, tracks, plastic parts, the bumper brackets, the frame as a whole, sudden knocks, wear, heat and rust.

## 3. Pull in mud

**Setup:** soil formulas, not a test in real mud. The rover weighs 11.5 kg, is sunk 40 mm, climbs out at 10°, and loses half its effort to steering. The mud strength is 3 kPa.

**Result:** each motor needs about 12 kg·cm.

![Motor torque compared with the torque needed](img/c_torque.png)

![Pull needed at each depth](img/c_pull.png)

**What it means:**

- At about 59 mm deep the tracks start to slip, so a stronger motor would not help. Less weight or wider tracks would.
- Past 100 mm the belly drags and the pull needed jumps.
- The gears are the weak spot, not the motor. So the ESP32 should cut the power after 2 seconds of jamming.

## 4. Driving scenes

**Setup:** a physics simulation of the whole rover, with each wheel arm on its own spring, over uneven ground with wheat, soil lumps and a ridge. Rollers stand in for the tracks. The soil does not give way or stick.

| Scene | Limit | Result |
|---|---|---|
| Scout a lane for 20 s | Stay upright, drive over 1.2 m | About 1.4 m, tilted by up to about 7° |
| Cross a 40 mm ridge | Stay upright, drive over 0.75 m | About 0.95 m, tilted by up to about 15°. It got stuck in 2 of 13 tries with slightly different timing |
| Bump into a post | Stop between 0.25 and 0.36 m | Stopped at 0.33 m, when the bumper was pressed |

The film is [TRY_IT.mp4](../simulation/TRY_IT.mp4).

![A frame from the ridge scene](img/driving.jpg)

## 5. Smoothness

**Setup:** the same rough lane at about 15 cm/s, with 8 or 16 runs of each setup. The score is the average jerk felt by the body. Lower is smoother.

![Average jerk for each upgrade](img/c_smooth.png)

**What it means:**

- Suspension helps most: 388 against 545 mm/s², about 29% less.
- Speed ramps and encoders make no clear difference over soil lumps. A ramp does cut the jolt when starting on flat ground by 79%.
- Gaps under about 80 mm/s² are just chance.
- The rover got stuck in 2 of 16 runs with the chosen motor. Those runs are left out of its average.
- These runs were made before the power bank, fan and taller box added about 0.8 kg, and were not repeated.

## 6. Electrical circuit

**Setup:** a simulation of the whole circuit: battery voltage and sag, fuses, relay loop, drivers, motors, encoders and the ESP32's rules. The figures come from sellers' pages and typical values. It was run at 11.45 kg. How each part was chosen is in [ELECTRICAL_SELECTION.md](ELECTRICAL_SELECTION.md).

### Drive time on one charge

Pi on its own power bank, 12 cm/s:

| Soil | Current per motor | Total power | Planned time | Likely range |
|---|---|---|---|---|
| Firm, dry | 1.0 A | 15.1 W | 4.7 h. The Pi's bank ends at 3.9 h | 3.5 to 6.1 h |
| Damp | 1.3 A | 20.0 W | 3.6 h | 2.7 to 4.6 h |
| Soft, wet | 1.8 A | 28.7 W | 2.5 h | 1.9 to 3.2 h |

The likely range covers 8 in 10 of 20,000 runs that varied ground drag, motor quality, battery age and electronics draw.

![Drive time with and without the power bank](img/bank_runtime.png)

### What happens when something goes wrong

Each fault was started while driving at 12 cm/s on damp soil.

| Fault | What the simulation did | Motor power cut after | Needs the ESP32 program? |
|---|---|---|---|
| Stop button pressed | Relay opened | Almost at once | No |
| Bumper hit | Relay opened | Almost at once | No |
| Batteries reach 60 °C | Heat switch opened the relay | Almost at once | No |
| Motor passes 80 °C | Heat switch opened the relay | Almost at once | No |
| Left track jammed | Motor pulled 7.0 A, no fuse blew | 2.0 s | Yes |
| Phone's WiFi lost | Both motors stopped | 0.5 s | Yes |
| Left driver stuck on | Extra wheel movement noticed | 0.4 s | Yes |
| Power bank dies while the Pi drives | Both motors stopped | 0.5 s | Yes |

Other cases:

- **One battery unplugged:** it kept driving on the other.
- **Power bank unplugged while you drive by phone:** no effect on driving.
- **Fan unplugged:** it kept driving in the circuit simulation. By the heat estimate in section 7, the 60 °C switch would then stop it on a hot day.
- **Batteries run right down:** the 9.9 V cut-off opened only when the packs were almost empty. Change them at about 20%.

"Almost at once" is how the simulation treats a switch. A real relay takes a few thousandths of a second to open, and the rover then needs a moment to roll to a stop. The simulation also assumes the relay always opens. A real one can stick shut, so test it before every drive.

## 7. Heat in the box

**Setup:** a simple heat balance, not a flow simulation. About 20 W of heat is made inside: 11 W by the motors and drivers, 5 to 8 W by the Pi, and 3 W by the rest. Heat leaves through the metal walls and with the air that the fan moves. 200,000 runs varied the airflow, wall cooling, sun and Pi load.

| Case | Hotter than outside by | On a 35 °C day | On a 40 °C day |
|---|---|---|---|
| **Vents, clean filter** | 13 °C (11 to 15) | About 48 °C | About 53 °C |
| Vents, dirty filter | 19 °C (15 to 23) | About 54 °C | About 59 °C |
| Vents, clogged filter | 27 °C (22 to 34) | About 62 °C | About 67 °C |
| Fan off, or a sealed box | 35 °C (27 to 45) | About 70 °C | About 75 °C |

**What it means:** the vents are needed, and a clean filter matters. The battery heat switch opens at 60 °C. The fan and filter figures are typical values, not from a datasheet for the parts you will buy. Some spots, such as beside the motors, will be hotter than the average air.

## 8. Checks on the files

- 526 parts, with no overlaps found at the sizes drawn. The battery, motor driver and cut-off are drawn at shop-listed sizes. See [section 5 of the electrical page](ELECTRICAL_SELECTION.md).
- Body size 268.8 wide × 331.2 long, in mm.
- 9.95 kg from the CAD, just under the 10 kg limit set for it.
- 49 of 49 custom parts match the design in size, volume and quantity.
- 25 of 25 DXF files have closed outlines and no duplicate lines.

Details are in [CHECK_REPORT.pdf](../CHECK_REPORT.pdf).

## 9. What to measure on the real rover

These matter most, because the results above depend on them:

1. **Current while driving** on damp and soft soil, with a meter. This replaces the drag estimates.
2. **Temperature** in the box, on the power bank and on the motors. Stop if the air by the batteries passes about 55 °C.
3. **All 8 faults** in section 6, with the tracks off the ground.
4. **A small bump test**, then look closely at the swing arms for bending.
5. **Size and weight** of every bought part, before cutting.
