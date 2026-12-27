# How the electrical parts were chosen

This page gives the numbers each electrical part had to meet, the part chosen, and what was turned down. Sizes are in mm. Prices are what each shop's page listed on 25 or 26 December 2026, so confirm them before you pay.

**Where the numbers come from:** shop pages and datasheets for the parts, and our own electrical simulation for the currents. Nothing here has been measured on a built rover yet.

## 1. What the rover needs

| Requirement | Value used | Basis |
|---|---|---|
| Rover weight | 11.45 kg | 9.95 kg from the CAD, plus 1.5 kg allowed for wiring and mud |
| Drive wheel radius | 33 mm | CAD |
| Working speed | 12 cm/s | Slow enough for clear side pictures |
| Rolling drag, firm / damp / soft soil | 20% / 30% / 45% of weight | The damp and soft values are our estimates |
| Torque per motor, driving on damp soil | 5.7 kg·cm | drag × weight ÷ 2 tracks × wheel radius |
| Torque per motor, stuck 40 mm deep and climbing out at 10° | 12 kg·cm | Compare torque tab in the CAD |
| Battery voltage | 11.1 V nominal, 12.6 V full, 9.9 V cut-off | 3 LiPo cells in series |
| Space for each battery | 147 × 49 × 30 | CAD |

## 2. Load on the main batteries

Steady driving on damp soil at 12 cm/s:

| Load | Power |
|---|---|
| Two motors with their drivers | 15.0 W |
| ESP32 and encoders, through the 5 V converter | 1.1 W |
| Exhaust fan, 12 V | 1.8 W |
| Relay coil | 1.8 W |
| Low-voltage cut-off board | 0.25 W |
| **Total** | **20.0 W** |

The Raspberry Pi 5 is taken as 7 W. It runs from its own power bank, so it is not in this total.

**Drive time = usable energy ÷ power.** Two 5200 mAh packs hold 115 Wh. Using 80% of that gives 92 Wh, so 92 ÷ 20.0 = 4.6 hours calculated. We plan on 77% of that, **3.6 hours**, to allow for rougher ground, older batteries and motor differences.

## 3. Current at each point, and its fuse

| Where | Normal driving | Worst case | Rating chosen |
|---|---|---|---|
| Each motor | 1.3 A | 7 A, jammed | Driver listed at 43 A |
| Each battery | 0.8 A | 7 A, both motors jammed. 14 A if only one battery is plugged in | 15 A fuse |
| Main line | 1.7 A | 14 A, both motors jammed | 20 A fuse, 40 A relay |
| Control line: converter, fan and relay coil | 0.40 A | Well under 1 A | 3 A fuse |
| Stop loop: relay coil only | 0.15 A | 0.15 A | 1 A fuse |
| Power bank to the Pi | 1.4 A average | 3 A, the bank's limit | 5 V, 3 A port |

**Fuse rule used:** each fuse is above the largest current expected in use and below what its wire and connector should carry. So the fuses protect against short circuits. A jammed motor does not blow them. The ESP32 has to cut the power for that, and its program is still to be written.

## 4. Parts chosen

### Drive motors: 2 × DFRobot FIT0403

| Parameter | Needed | FIT0403 |
|---|---|---|
| Stall torque | At least 2 × 12 kg·cm | 38 kg·cm, 3.1 × the need |
| Torque its gears should take briefly | At least 12 kg·cm | About 25 kg·cm, 2.0 × the need. A guide from similar motors, since DFRobot gives none |
| Speed at 12 V | At least 35 rpm for 12 cm/s | 122 rpm with no load |
| Both motors jammed | Under the 20 A main fuse | 14 A |
| Encoder | Yes, for equal track speeds | Yes |
| Length behind its mounting face | At most 74 | Not given by the seller. Measure it |
| Sold in Pakistan | Yes | [W11stop, Rs 6,300 each](https://w11stop.com/dc-motor/dfrobot-fit0403-12v-motor) |

![Drive time for eight motors](img/motor_runtime.png)

It does not have the longest drive time. It was chosen because its screw holes and shaft fit, it is sold in Pakistan and it passes every electrical check:

- **Pololu 37D 131:1** runs about half an hour longer, but costs about $61 each before shipping.
- **GM37-550** runs longer and is cheap, but two jammed motors would pull 26 A, over the 20 A fuse. Jammed, it could also push its own gears to over 4 times their limit.
- **JGB37-520 90:1** gives only 17 kg·cm, about 1.4 times the need.
- **36GP-555 types** have a centred 8 mm shaft, so the side plates and axles would need redesigning.

### Motor drivers: 2 × BTS7960 (IBT-2)

| Parameter | Needed | BTS7960 | L298N, turned down |
|---|---|---|---|
| Current per motor | At least 7 A | Listed at 43 A | 2 A |
| Voltage lost inside | As little as possible | About 0.04 V at 1.3 A | About 1.8 V |
| Drive time on damp soil | | 3.6 h | 2.9 h |

The 43 A is a seller's figure for the chip. The board should not be trusted with that for long, but the rover needs only 7 A. [InStock.pk, Rs 1,180 each](https://instock.pk/high-power-intelligent-h-bridge-motor-driver-module-ibt-2-43a-for-arduino-bts7960.html).

### Main batteries: 2 × 3S LiPo, 5200 mAh

| Parameter | Needed | Chosen |
|---|---|---|
| Voltage | To suit 12 V motors | 11.1 V |
| Energy | As much as fits the space | 115 Wh together, about 3.6 hours on damp soil |
| Discharge rating | 14 A from one pack, which is 2.7 C | 30 C listed |
| Size | At most 147 × 49 × 30 each | 146 × 49 × 29 listed |

Two packs in parallel share the current, and the rover can still drive on one. The CAD is sized for the [BuildPower 5200 mAh pack at Multan Electronics, Rs 11,000 each](https://multanelectronics.com/shop/built-power-11-1v-5200mah-60c-lipo-battery-3s-with-xt60-connector/). ePro lists the same pack at Rs 9,000, but it was sold out on 27 December 2026. The [Electrobes pack, Rs 11,000 each](https://electrobes.com/product/5200mah-11-1v-3s-30c-lipo-lithium-polymer-rechargeable-battery-pack-for-rc-drone/) may fit too, but its page gives no size.

### Low-voltage cut-off: XY-CD60, set to 9.9 V

9.9 V is 3.3 V per cell. The common XH-M609 was turned down because it is listed only from 12 V up, and these packs fall below that in normal use. No clear current rating was found for the XY-CD60, so it switches only the control line. When it opens, the relay opens too.

The one listing found with a height says 38. The CAD has room for 40.

It is a last resort. In the simulation it opened only when the packs were almost empty, so change them at about 20% charge.

### Main relay: 12 V, 40 A, normally open

It has to break 14 A, so 40 A leaves nearly 3 times. It is normally open, so losing power anywhere in its loop stops the motors.

### Stop loop

These are wired in one line with the relay coil, so any one of them stops the motors without a program:

- red stop button, normally closed
- two 80 °C heat switches, one on each motor
- one 60 °C heat switch on the batteries
- two sealed bumper switches

An IRLZ44N transistor at the end of the loop lets the ESP32 open the relay as well. It was picked because it is specified to switch fully from low-voltage logic. The plain IRFZ44N is not.

### Brain for the motors: ESP32-WROOM-32U

It has WiFi for phone control, enough pins for two drivers and two encoders, and 3.3 V signals that match the Pi. The 32U type has a socket for an outside antenna. That is needed because the metal box blocks WiFi. [Digilog, Rs 1,370](https://digilog.pk/products/esp32-wroom32u-wrover-module-wifi-module-in-pakistan).

A 4-channel level converter drops the encoders' 5 V signals to the 3.3 V that the ESP32 accepts. Two motors with two signals each need four channels.

### 5 V converter: XL4015

It feeds the ESP32 and the encoders: about 0.2 A of its 5 A rating. The spare capacity keeps it cool. [Electrobes, Rs 350](https://electrobes.com/product/5a-xl4015-dc-dc-step-down-buck-converter-module/).

### Self-driving computer: Raspberry Pi 5, 4 GB

It handles the front camera and steering. The Pi 5 has the processing power to spare for camera work, and a Pi 4 fits the same holes if money is short. It sits in a closed box, so it needs the official Active Cooler. It only asks the ESP32 to drive, and the phone is meant to always override it.

### Power bank for the Pi: Xiaomi 22.5W Lite, 10,000 mAh

| Parameter | Needed | Chosen |
|---|---|---|
| Output | 5 V, 3 A. The Pi cannot use 9 V or 12 V | Has a 5 V, 3 A output |
| Energy | 7 W for at least 3.6 hours, 25 Wh | About 27.5 Wh usable, 3.9 hours |
| Size | At most 149 × 75 × 16 | 148.4 × 73 × 15 |
| Working temperature | The field temperature, in the shade | 5 to 35 °C. **Do not use it on hotter days** |

![Drive time with and without the power bank](img/bank_runtime.png)

Its own supply also means a hard-working motor cannot pull the Pi's voltage down and restart it. On firm soil the bank runs out before the main batteries do. [Mi Store, Rs 4,499](https://mistore.pk/products/xiaomi-power-bank-10000mah-22-5w-lite).

At 3 A the Pi 5 limits the power to its USB ports, so do not run a power-hungry USB device from it.

### Cooling: 40 mm, 12 V exhaust fan with a filtered intake

| Parameter | Needed | Chosen |
|---|---|---|
| Heat to remove | About 20 W | |
| Air inside on a 35 °C day | Under 60 °C, where the battery heat switch opens | About 48 °C estimated, or 54 °C with a dirty filter |
| Supply | From the 12 V line after the power switch, so it also runs after the stop button is pressed | 12 V, about 0.15 A |
| Size | At most 40 × 40 × 10 | 40 × 40 × 10 |

The first design had a sealed box with a small fan that only stirred the air. An estimate put that box at about 70 °C on a 35 °C day, so it was changed. Air now comes in at the nose through washable foam and is blown out at the tail. Both openings sit under printed hoods that are open only at the bottom.

**These temperatures are rough estimates.** Measure them on the first drives. [Electrobes, Rs 250](https://electrobes.com/product/dc-12v-cooling-fan-40x40x10mm/).

The trade-off: the box is no longer sealed. Keep the rover out of rain and standing water, and check the filter before every drive.

### Box temperature sensor: DS18B20

It reads the air in the box, so the ESP32 can warn the phone at 50 °C and stop the motors at 57 °C. The most likely cause is a clogged filter. It runs at 3.3 V with one 4.7 kΩ resistor. [ePro, Rs 290](https://epro.pk/product/ds18b20-waterproof-temperature-sensor-in-pakistan/).

### Tilt and turn sensor: MPU6050

It lets the ESP32 hold a straight line and notice a dangerous tilt. It runs at 3.3 V and joins with two signal wires. [Electrobes, Rs 380](https://electrobes.com/product/mpu6050-gy-521-6dof-3-axis-analog-gyro-sensor-3-axis-accelerometer-module/).

### Wires

| Wire | Used for | Worst current | Voltage lost per metre |
|---|---|---|---|
| 2.5 mm² | Batteries, main fuse, relay, drivers | 14 A | 0.10 V |
| 0.8 mm² | Motors | 7 A | 0.15 V |
| 0.5 mm² | 5 V and control line | 3 A | 0.11 V |
| 0.3 mm² | Signals and stop loop | 0.2 A | 0.01 V |

## 5. Does it fit? Shop sizes against the CAD

The CAD boxes were first drawn from makers' sizes and common board sizes. On 27 December 2026 they were compared with shop listings, and three parts were too big. **The CAD was then changed to fit them:** the electronics box is 9 taller, and the batteries sit in a longer space.

![Layout with sizes](img/ELECTRICAL_LAYOUT.png)

| Part | Most the CAD can take | Listed size | Result |
|---|---|---|---|
| Battery 5200 mAh | 147 × 49 × 30 | [146 × 49 × 29 at Multan Electronics](https://multanelectronics.com/shop/built-power-11-1v-5200mah-60c-lipo-battery-3s-with-xt60-connector/) | Fits, with 1 to spare |
| Another 5200 mAh battery | 147 × 49 × 30 | [133 × 43 × 40 at W11stop](https://w11stop.com/11-1v-5200mah-3s-lipo-battery) | **Too thick. Do not buy this one** |
| Motor driver BTS7960 | 50 × 50 × 45 high | [50 × 50 × 43 at InStock.pk](https://instock.pk/high-power-intelligent-h-bridge-motor-driver-module-ibt-2-43a-for-arduino-bts7960.html) | Fits |
| Cut-off XY-CD60 | 79 × 43 × 40 high | [79 × 43 × 38 on AliExpress](https://www.aliexpress.us/item/3256803065968520.html). No Pakistani listing found | Fits |
| Exhaust fan | 40 × 40 × 10 | [40 × 40 × 10 at Electrobes](https://electrobes.com/product/dc-12v-cooling-fan-40x40x10mm/) | Fits |
| Motor, 5 V converter, ESP32, motion sensor | See the drawing | No size on the shop's page | Measure |

Sellers' sizes can be wrong. **Buy the parts and measure them before any metal is cut.**

## 6. Before you buy

1. Check the size of the batteries, motors, power bank, its plug and the fan. The metal parts are cut to fit them.
2. Use the full list in [SHOPPING_LIST.xlsx](../build/SHOPPING_LIST.xlsx).
3. Have someone qualified check the wiring before you connect a battery.

How this compares with other robots and with the datasheets is in [LITERATURE_CHECK.md](LITERATURE_CHECK.md).

To see the circuit working, download [Electrical_bench_offline.html](../simulation/Electrical_bench_offline.html) and double-click it. The wiring is in step 37 of the [build guide](../build/BUILD_GUIDE.pdf).
