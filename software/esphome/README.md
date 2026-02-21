# ESPHome Firmware (XIAO ESP32-C6)

This folder contains the initial ESPHome setup for the rack fan controller.

## Files

- `pwm-fan-controller.yaml`: Main ESPHome node configuration.
- `secrets.example.yaml`: Template for local secrets.

## First-Time Setup

1. Install ESPHome CLI.
2. Copy `secrets.example.yaml` to `secrets.yaml`.
3. Fill in Wi-Fi and API/OTA secrets.

## Build / Validate / Flash

```bash
cd software/esphome
esphome config pwm-fan-controller.yaml
esphome run pwm-fan-controller.yaml
```

## Current Pin Mapping (from KiCad nets)

- `D1` (`GPIO1`) -> fan PWM gate drive (`/D1/Gate` -> transistor -> `/PWM_BUS`)
- `D2` (`GPIO2`) -> tach input (`/TACH_1`)
- `D4` (`GPIO22`) -> I2C SDA (temp header)
- `D5` (`GPIO23`) -> I2C SCL (temp header)

## Notes

- Fan PWM output is configured at 25 kHz for 4-wire PWM fans.
- PWM is inverted in firmware because the board uses a transistor pull-down stage for the PWM bus.
- Temp/Humidity sensor platform is configured for `SHT31` via `sht3xd` at I2C address `0x44`.
- Tach is read with `pulse_meter` (ESP32-C6 friendly), using `RPM = pulses_per_minute / 2` (Noctua tach output is 2 pulses/rev).
- Tach counting runs continuously, but the exposed RPM entity is published every 5s to avoid log/API spam.
- `fan_max_rpm` is set to `1900` for NF-A12x25 5V PWM nominal max speed.
- `Actual Fan Speed (%)` formula is: `(measured_rpm / fan_max_rpm) * 100`, clamped to 0-100.
- Fan control is done directly from the ESPHome `Fan` entity (0-100%), with 1:1 command scaling.
- Wi-Fi stability hardening enabled: `power_save_mode: none`, `fast_connect: true`, and disabled API/Wi-Fi reboot timeouts.

## Exposed Entities

- `PWM Fan Controller 5V Temperature`
- `PWM Fan Controller 5V Humidity`
- `PWM Fan Controller 5V Actual Fan Speed` (sensor, %)
- `PWM Fan Controller 5V RPM` (sensor, raw tach-derived RPM)
- `PWM Fan Controller 5V Fan` (primary control, on/off + 0-100%)
