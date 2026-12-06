# Diesel Heater Climate – ESPHome Package

A thermostat for a Vevor diesel heater, on an ESP32 next to the heater. You get a climate
card in Home Assistant; the ESP keeps the heater on target when Home Assistant or wifi is
down.

This package is an implementation. It puts two building blocks together:

| Layer | Repository | What it does |
| --- | --- | --- |
| thermostat | [heater-control](https://github.com/CZYK-Solutions/heater-control) | the generic thermostat and the contract every heater driver meets |
| driver | [esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble) | talks to the Vevor heater over BLE |
| this package | | joins the two and hides the driver entities the thermostat replaces |

## Hardware overview

- **Board**: ESP32 (e.g., M5Stack [AtomS3](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit))
- **Diesel Heater**: [VEVOR Air Diesel Heater 12V 8KW](https://www.vevor.nl/diesel-verwarmer-c_10321/vevor-air-diesel-standkachel-12v-8kw-luchtverwarmer-air-diesel-diesel-standkachel-luchtverwarmer-0-16-0-62-l-uur-dieselkachel-met-lcd-display-afstandsbediening-bluetooth-app-p_010679003839)

## Getting started

Start by reading the documentation inside the [esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble) package.

## Add the package to your ESPHome config

Your device config can simply include the package from this repository.  
See the example below for the required `packages` and `substitutions` keys.

```yaml
substitutions:
  name: diesel-heater
  friendly_name: Vevor Diesel Heater
  mac_address: "AA:BB:CC:DD:EE:FF"

packages:
  climate:
    url: https://github.com/CZYK-Solutions/esphome-diesel-heater-climate
    files: [esphome.yaml]

# Sections below are your own configuration
logger:
api:
ota:
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
captive_portal:
```

Flash the device once, then use OTA for future updates. It should connect to your heater and start reporting in Home Assistant automatically.

## What the package includes

### Climate Card

A climate card has been added to control the heater’s target temperature and mode (off, auto, manual). The Power mode has been disabled since you should now only use the climate card to control the heater.

### Diesel sensors

Diesel flow and consumption are included by default via the Vevor 8kW BLE package profile.

### How it regulates

The thermostat passes its target temperature to the heater, and the heater regulates itself
in its Temperature mode. This is the setpoint controller of
[heater-control](https://github.com/CZYK-Solutions/heater-control/blob/main/esphome/README.md).

```mermaid
flowchart TD
  ha["Home Assistant<br/>climate card"]
  subgraph esp["ESP32 next to the heater"]
    sensor["Room sensor<br/>yours, or the heater's"] --> th["Thermostat<br/>heater-control"]
    th -- "target °C" --> drv["Vevor driver<br/>vevor-diesel-heater-ble"]
  end
  ha <-- API --> th
  drv <-- BLE --> heater(["Vevor diesel heater"])
```

Over BLE the driver sends on, off, the mode and the target, and reads back the room and burner
temperature, the level and errors. The thermostat keeps running on the ESP, so the heater
holds the target without Home Assistant or wifi.

### Your own room sensor

By default the thermostat reads the heater's own room sensor. To regulate on your own sensor,
set its id; the heater's sensor stays the fallback.

```yaml
substitutions:
  sensor: my_room_temperature
```

### Your own controller

A power controller can take over from the heater's own regulation: it extends
`run_heat_control` and calls `heater_set_power` with a percentage. See
[Two kinds of controller](https://github.com/CZYK-Solutions/heater-control/blob/main/esphome/README.md#two-kinds-of-controller).

## Related

- [Heater control: one layer for any heater](https://solutions.czyk.nl/projects/heater-control/): how this package, the
  driver and the generic thermostat fit together, on CZYK. Solutions.

## DISCLAIMER

> [!CAUTION]
> This project is provided for **educational purposes only**. It is not affiliated with or endorsed by Vevor or any related manufacturers.
>
> By using this configuration, you acknowledge and agree that:
>
> - You are fully responsible for the correct and safe operation of your own hardware.
> - Improper configuration or usage **may damage equipment** or lead to **fire hazards or health risks**.
> - This software is provided **"as is", without warranty** of any kind — express or implied.
> - You use this at your own risk.

## Coffee?

If you find this project useful, consider buying me a coffee to support further development!

<a href="https://www.buymeacoffee.com/czyk" target="_blank">
  <img src="https://cdn.buymeacoffee.com/buttons/v2/default-yellow.png" alt="Buy Me A Coffee" height="40">
</a>
