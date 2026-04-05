# Diesel Heater Climate – ESPHome Package

This repository contains an ESPHome bridge package that adds a climate card and thermostat logic on top of the Vevor BLE heater package.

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
captive_portal:
```

Flash the device once, then use OTA for future updates. It should connect to your heater and start reporting in Home Assistant automatically.

## What the package includes

### Climate Card

A climate card has been added to control the heater’s target temperature and mode (off, auto, manual). The Power mode has been disabled since you should now only use the climate card to control the heater.

### Diesel sensors

Diesel flow and consumption are included by default via the Vevor 8kW BLE package profile.

### Default Algorithm

The default `algorithm_vevor` script maps the thermostat target temperature directly to the heater target temperature.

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
