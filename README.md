# 12V AC-DC Converter - Hardware Design

A compact full-wave bridge rectifier and capacitive filter board designed in KiCad to convert a 12 V AC input into a smoothed DC output with a power indicator LED.

## Overview

- **EDA Tool:** KiCad
- **Rectifier Topology:** Full-wave bridge (4 x 1N4007)
- **Filter Capacitor:** 1000 uF electrolytic (C1)
- **Bleeder Resistor:** 10 kOhm (R1)
- **Power Indicator:** LED (D5) with 2.2 kOhm current-limiting resistor (R2)
- **Connectors:** 2-pin screw terminals for AC input (J1) and DC output (J2)

## Pinout / Terminals

| Connector | Pin | Signal | Description |
| :--- | :--- | :--- | :--- |
| J1 | 1, 2 | AC_IN | 12 V AC transformer secondary input |
| J2 | 1 | +12V (+ve) | Rectified and filtered DC positive output |
| J2 | 2 | GND | DC ground reference |

## Bill of Materials

| Designator | Value / Part | Qty | Description |
| :--- | :--- | :---: | :--- |
| D1-D4 | 1N4007 | 4 | General-purpose rectifier diodes |
| C1 | 1000 uF | 1 | Electrolytic smoothing capacitor |
| R1 | 10 kOhm | 1 | Bleeder / discharge resistor |
| R2 | 2.2 kOhm | 1 | LED current-limiting resistor |
| D5 | LED | 1 | Output power status indicator |
| J1, J2 | Screw_Terminal_01x02 | 2 | 2-position screw terminal blocks |

## License

This hardware design is licensed under the MIT License.
