# Check against published work

On 27 December 2026 the circuit and the CAD were compared with papers, datasheets and manuals. This page lists what agrees, what was changed, and what is still weak.

**This is a desk check.** It shows that the design follows known practice. It does not prove that this rover works.

## 1. Result in short

| Topic | Verdict |
|---|---|
| Sealed electronics box | **Changed.** By our estimate it would have overheated. It now has a filtered intake and an exhaust fan |
| Emergency stop, motor drivers, batteries, computer power | Agrees with published practice, with limits noted below |
| Size and weight | Similar to TerraSentia |
| **Fit between wheat rows** | **Limit.** The rover is wider than normal wheat rows. It needs an open lane |
| Ground clearance | Lower than TerraSentia: about 100 mm against 150 mm |

## 2. Fit in a wheat field: the main limit

- A 2025 paper on a wheat robot lists wheat rows at [200 to 350 mm apart](https://www.sciencedirect.com/science/article/pii/S2643651525000202). Trials in Pakistan commonly use [about 220 mm](https://www.cambridge.org/core/product/08BB306E7F558F51687E7F34B13C06CD/core-reader) or [225 mm](https://connectsci.au/cp/article-pdf/71/8/725/193011/cp20065.pdf).
- This rover is 269 mm wide. **It cannot drive between rows sown at the normal spacing without running over plants.**
- It needs a clear lane of about 350 mm: a skipped row, a tractor wheel track, the gap between plots, or the furrow between raised beds. The simulation uses such a lane.
- TerraSentia is about [300 to 350 mm wide](https://arxiv.org/pdf/2103.11276), but it was made for corn, soybean and sorghum, which are sown much further apart.

## 3. The rover beside other field robots

| Feature | TerraGnome | [TerraSentia](https://arxiv.org/pdf/2103.11276), early version | [Husky A300](https://docs.clearpathrobotics.com/docs_robots/outdoor_robots/husky/a300/user_manual_husky/) | [Rowesys](https://rowesys.ethz.ch/specifications/) |
|---|---|---|---|---|
| Weight | About 11.5 kg with wiring | 6.5 kg | 80 kg | 300 kg |
| Width | 269 mm | About 300 to 350 mm | Not compared | 940 mm |
| Ground clearance | About 100 mm | 150 mm | 130 mm | Not found |
| Motors | In the electronics box | Beside each wheel | Separate, with sensors | In the wheels |
| Cooling | Filtered air in at the nose, fan out at the tail | Radiator for liquid cooling, heat sink and fan | Air in at the front, out at the back, washable filter | Not found |
| Dust and water rating | None, not tested | Not given | IP54 | IP54 |

**Weak spot:** our motors heat the same box as the batteries and computer. The other robots keep them apart. Moving them would mean a new chassis, so the vents deal with it instead.

## 4. Cooling: changed

- [Iowa State's guide](https://arxiv.org/pdf/1903.10608) to building crop robots warns that a fully sealed box can overheat in hot weather.
- Our estimate agrees: a sealed box would reach about 70 °C on a 35 °C day.
- The new layout copies the Husky: filter at the front, fan at the back. The estimate is now about 48 °C on that day.
- [Clearpath](https://docs.clearpathrobotics.com/docs_robots/outdoor_robots/husky/a300/maintenance_husky/) puts filter cleaning in its weekly maintenance, and more often in dust. Here it is part of the check before every drive.

## 5. Circuit

| Point | What the source says | This design | Verdict |
|---|---|---|---|
| Emergency stop | [ISO 13850 calls for stop category 0 or 1](https://arxiv.org/pdf/2611.15928v1). Category 0 removes power at once. Contacts should be normally closed, and [letting the button go must not restart it](https://www.plcprogrammingblog.com/blog/emergency-stop-circuit-wiring-categories) | A normally closed loop drops the main relay. The program must ask for a fresh Arm | Follows the idea. It is **not** a certified safety circuit: it has one relay and one channel |
| Relay contacts | A rush of current into capacitors [can weld contacts shut](https://ti.com/lit/SLVAFB0). That note is about higher voltages | The ESP32 must refuse to arm if the relay's output is live when it should be off. Test the red button before every drive | Risk stays, but should be noticed |
| Motor driver supply | [BTS7960: 5.5 to 27.5 V](https://uelectronics.com/wp-content/uploads/2024/11/BTS7960.pdf) | 9.9 to 12.6 V | Agrees |
| Motor driver signals | Same sheet: a high signal needs about 2.15 V at most, and switching up to 25 kHz | 3.3 V from the ESP32, 20 kHz or less. The speed limit was **added** to the program notes | Agrees |
| Motor driver protection | Same sheet: it limits current at about 43 A | A jammed motor pulls 7 A, so the chip will not react. The ESP32 must cut it after 2 s | Depends on the program |
| Battery temperature | [Delft University: not above 60 °C](https://cese.ewi.tudelft.nl/embedded-systems-lab/resources/lipo-usage.html) | Heat switch at 60 °C. A warning at 50 °C and a stop at 57 °C were **added** | Agrees |
| Two batteries in parallel | Same page: only join packs with the same charge | The guide says never to join a full pack to an emptier one. Check with a meter: within 0.1 V | Agrees |
| Raspberry Pi 5 power | [5 V, 5 A is recommended](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-009856-WP-1-USB%20Power%20delivery%20on%20Raspberry%20Pi%205.pdf). With a 3 A supply, USB devices share [about 0.6 A](https://bret.dk/how-to-power-the-raspberry-pi-5-a-complete-guide) | 5 V, 3 A power bank, no USB devices planned | Works for this use. Do not add USB devices that need much power |
| Raspberry Pi 5 heat | [It slows down from 80 °C](https://pip-assets.raspberrypi.com/categories/685-app-notes-guides-whitepapers/documents/RP-010139-WP-1-Use-case-specific%20thermal%20performance%20of%20Raspberry%20Pi%20SBCs.pdf) | Active Cooler plus the new vents | Agrees. Watch its temperature on hot days |
| Temperature sensor | [DS18B20: 3.0 to 5.5 V](https://www.mouser.com/pdfdocs/DS18B20.pdf), with a [4.7 kΩ resistor](https://www.github.com/DavidAntliff/esp32-ds18b20-example) to 3.3 V | The same | Agrees |

## 6. What is still weak

1. **Rows:** plan an open lane, as in section 2.
2. **Power bank:** its maker allows only 5 to 35 °C, and its box on the lid is still sealed. Do not run the Pi from it on hotter days.
3. **Belly height:** about 100 mm. Clods, stubble and mud can touch the belly sooner than on TerraSentia.
4. **Programs:** the jam cut-off, WiFi-loss stop, relay check and temperature warning all depend on ESP32 code that is not written yet.
5. **Water:** the vents face down, but nobody has tested them with water. Keep the rover out of rain and standing water.
6. **Repeated passes:** [Danish trials](https://meetingorganizer.copernicus.org/EGU22/EGU22-3581.html) found that repeated passes by a robot can compact soil. That robot weighed over 3 tonnes, so the effect here should be far smaller, but vary the lanes.

Have someone qualified check the wiring and the finished rover before it is used.
