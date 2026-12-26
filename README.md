# Automatic USB-Battery Power Path Board with Li-ion Charger

A small add-on board that gives battery backup and charging to development boards, such as an ESP32 DevKit, that have no built-in charger.

![3D view of the board](Assembled_3D_view/Top_View.png)

**Status:** switching circuit tested on a hand-soldered prototype. This PCB has not been manufactured yet.

## How it works
- **USB connected:** the 5 V line turns off two back-to-back P-channel MOSFETs, disconnecting the battery from the regulator. The development board runs from USB, and the TP4054 charges the cell.
- **USB removed:** a 10 kΩ resistor pulls the gates low, the MOSFETs turn on, and the battery powers the board through the 3.3 V LDO.

Two MOSFETs are used because each has a body diode. Connected source to source, they block current from the battery when switched off.

## Wiring
| Board pin | Connect to |
|---|---|
| INPUT 5V, GND | Development board 5V and GND |
| OUTPUT 3.3V, GND | Development board 3V3 and GND |
| BATTERY B+, B- | Single Li-ion/LiPo cell with built-in protection |

## Main parts
| Part | Function |
|---|---|
| 2 × DMG2301L | Back-to-back P-channel power switch |
| AP2127K-3.3 | 3.3 V LDO, 300 mA |
| TP4054 | Single-cell charger |
| AO3400A | Drives the green "charged" LED |

Red LED: charging. Green LED: charge complete.

## Schematic
![Schematic](Schematics/Schematic.png)

## PCB layout
![Copper layers](Copper_Layers/Both_layer.png)

KiCad source files are in [`KiCad`](KiCad).

## Known limitations
- No over-discharge protection on the board, so use a protected cell.
- The charge resistor (1.6 kΩ) sets about 625 mA, above the TP4054's 500 mA rating. It will be raised in the next revision.
- The 300 mA regulator may not cover the ESP32's Wi-Fi current peaks.

---
Designed by **Sohail**
