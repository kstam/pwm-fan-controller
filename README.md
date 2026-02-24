# PWM Fan Control Board

<img src="./assets/pwm_fan_controller_logo.png" alt="PWM Fan Controller Logo" width="120" />

Hardware design files for a PWM fan controller PCB.

## Repository Layout

- `assets/`: Project images and documentation visuals
- `kicad/`: KiCad project files (`.kicad_pro`, schematic, PCB)
- `software/esphome/`: ESPHome firmware configuration for XIAO ESP32-C6

## Schematic

Current board schematic overview:

![PWM Fan Controller Schematic](./assets/Schematic.png)

## Hardware BOM

| Item | Qty | Link | Notes |
|---|---:|---|---|
| Seeed XIAO ESP32-C6 | 1 | [AliExpress](https://www.aliexpress.com/item/1005007341738903.html) | Main controller board |
| Noctua NF-A12x25 5V PWM | 2-4 | [Lazada](https://www.lazada.sg/products/i3366835909-s22499566004.html) | 4-wire PWM fans |
| BS170 (TO-92) | 1 | [AliExpress](https://www.aliexpress.com/item/1005004432214862.html) | PWM drive transistor |
| Resistors: 10k x2, 100k x1, 100R x1 | set | N/A | Through-hole as per design |
| Capacitor 100nF (ceramic) | 1 | [AliExpress](https://www.aliexpress.com/item/2000733997.html) | Decoupling |
| Capacitor 470uF (electrolytic) | 3 | [AliExpress](https://www.aliexpress.com/p/shoppingcart/index.html?spm=a2g0o.detail.header.1.5021IxTWIxTWrf) | Bulk smoothing |
| PTC polyfuse (~2A) | 1 | [AliExpress](https://www.aliexpress.com/item/1005005699246438.html) | 5V input protection |
| SHT31 breakout | 1 | [AliExpress](https://www.aliexpress.com/item/1005009330951733.html) | Temp + humidity sensor |
| Fan connectors/cables (4-pin, 2.54mm KF2510) | as needed | [Reference](https://www.aliexpress.com/item/1005002905132620.html) | Fan harnessing |
| Perfboard + hookup wire | as needed | N/A | Primary build substrate and wiring |
| 5V 3A USB-C adapter | 1 | N/A | 5V power source |
| IEC C14 to UK cable (for adapter) | 1 | N/A | Mains cable |

## Build Guide

### 1) Plan perfboard layout
1. Open the schematic in `assets/Schematic.png` (or `kicad/pwm fans.kicad_sch`) as the source of truth.
2. Place the XIAO ESP32-C6, fan connectors, SHT31 header, and power input on perfboard.
3. Keep high-current 5V fan traces/wires short and thicker than signal wires.

### 2) Wiring checks before power-on
1. Verify no short between `+5V` and `GND`.
2. Verify continuity of PWM path from MCU pin to fan PWM bus through the BS170 stage.
3. Verify SHT31 breakout is on I2C (`SDA`/`SCL`, 3V3, GND).
4. If using multiple fans, use tach feedback from a single fan line for stable RPM reading.
5. Confirm common ground between ESP32-C6, fans, sensor, and power input.

### 3) Firmware bring-up
1. Go to `software/esphome/`.
2. Copy `secrets.example.yaml` to `secrets.yaml` and fill credentials/keys.
3. Flash and run:
   - `esphome run pwm-fan-controller.yaml`
4. Add the node to Home Assistant via ESPHome integration.

### 4) Validation
1. Confirm entities: Temperature, Humidity, Fan, RPM, Actual Fan Speed.
2. Sweep fan control from low to high and verify monotonic RPM behavior.
3. Check Wi-Fi stability and API connectivity over a longer run.

## Getting Started

1. Open the project in KiCad.
2. Use the files in `kicad/` for schematic and PCB editing.
3. Use `software/esphome/` to build and flash the controller firmware.
