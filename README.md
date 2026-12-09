# Diesel Heater Climate – ESPHome Package

A thermostat for a diesel heater, on an ESP32 next to the heater. You get a climate card in
Home Assistant; the ESP keeps the heater on target when Home Assistant or wifi is down.

The package knows no heater brand. You pick a driver for your heater; out of the box it has a
dummy driver that does nothing, so it compiles on its own and you can try it without a
heater. The Vevor BLE driver is the one that exists today.

| Layer | Repository | What it does |
| --- | --- | --- |
| thermostat | [heater-control](https://github.com/CZYK-Solutions/heater-control) | the generic thermostat and the contract every heater driver meets |
| this package | | the thermostat for a diesel heater, the diesel sensors, and the dummy driver |
| driver | for example [esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble) | talks to your heater, and brings the glue that hides its own controls |

## Hardware overview

With the Vevor driver:

- **Board**: ESP32 (e.g., M5Stack [AtomS3](https://shop.m5stack.com/products/atoms3-lite-esp32s3-dev-kit))
- **Diesel Heater**: [VEVOR Air Diesel Heater 12V 8KW](https://www.vevor.nl/diesel-verwarmer-c_10321/vevor-air-diesel-standkachel-12v-8kw-luchtverwarmer-air-diesel-diesel-standkachel-luchtverwarmer-0-16-0-62-l-uur-dieselkachel-met-lcd-display-afstandsbediening-bluetooth-app-p_010679003839)

## Getting started

You need an ESP32 with Bluetooth, Home Assistant with ESPHome, and about an hour.

1. Close the Vevor app on your phone: the heater takes one BLE connection at a time.
2. Find the MAC address of the heater's BLE module, for example with the nRF Connect app.
3. In ESPHome, create a new device and replace its YAML with the example below. Fill in the
   MAC address and your wifi.
4. Flash once over USB; after that, updates go over the air.
5. Home Assistant finds the device. Add it, and the climate card and the sensors appear.

The driver's README has the details on the BLE side:
[esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble).

## Add the package to your ESPHome config

Your device config includes this package and a driver. With the Vevor driver:

```yaml
substitutions:
  name: diesel-heater
  friendly_name: Vevor Diesel Heater
  mac_address: "AA:BB:CC:DD:EE:FF"
  # The driver comes from the package below, not the dummy of this one.
  driver: none

packages:
  climate:
    url: https://github.com/CZYK-Solutions/esphome-diesel-heater-climate
    files: [esphome.yaml]
  # The driver, after climate.
  heater:
    url: https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble
    files: [esphome.yaml, heater-control.yaml]
    ref: release/v0

# Sections below are your own configuration
logger:
api:
ota:
wifi:
  ssid: !secret wifi_ssid
  password: !secret wifi_password
captive_portal:
```

The package sets the board to `esp32-s3-devkitc-1` (an M5Stack AtomS3). For another ESP32,
set your own board in your config:

```yaml
esp32:
  board: esp32dev
```

Flash the device once, then use OTA for future updates. It should connect to your heater and start reporting in Home Assistant automatically.

## Drivers

The substitution `driver` picks the driver:

| `driver` | What you get |
| --- | --- |
| `dummy` (default) | a driver that does nothing and logs every request. The package compiles on its own, and you can try the climate card and the controllers without a heater |
| `none` | no driver from this package: you add your own driver package, after this one |

A driver meets the [contract of heater-control](https://github.com/CZYK-Solutions/heater-control/blob/main/docs/contract.md):
the scripts `heater_turn_on`, `heater_turn_off`, `heater_set_power(percentage)` and
`heater_set_temperature(temperature)`, the global `heater_levels` and the sensor
`heater_power_available`. On top of that, a driver for this package gives the two
[diesel sensors](#diesel-sensors), and fills `heater_fallback_temperature` when the heater
has its own room sensor. See [common/driver-dummy.yaml](common/driver-dummy.yaml) for the
smallest driver there is.

Everything that knows one heater lives in its driver repository. For the Vevor that is
`heater-control.yaml` in
[esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble):
it hides the driver's own controls and maps its diesel sensors.

Forgot `driver: none` next to a driver of your own? Then ESPHome stops with an id that is
defined twice, such as `heater_turn_on`.

## What the package includes

### Climate Card

A climate card to control the heater: off or heat, and the target temperature. The driver's glue hides the driver's own controls (for the Vevor: power switch, mode, target power), since the climate card now controls the heater.

### Diesel sensors

Every diesel heater this package supports reports the same two sensors, whatever its driver
calls them. Use these ids in your own config:

| Id | Name in Home Assistant | Unit | What |
| --- | --- | --- | --- |
| `diesel_flow_rate` | Heater Diesel Flow Rate | L/h | the diesel the heater burns right now |
| `diesel_consumption` | Diesel Consumption | L | total burned, kept over a restart |

The driver fills them; the dummy reports them as unknown. For the Vevor the driver estimates
the flow from the level and the pump pulses per level; tune it with `diesel_flow_correction`,
see [esphome-vevor-diesel-heater-ble](https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble).
The driver's own sensors stay inside.

### How it regulates

The thermostat passes its target temperature to the heater, and the heater regulates itself
in its Temperature mode, unless you [run it on power](#run-on-power-recommended). This is the setpoint controller of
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

By default the thermostat reads the heater's own room sensor, when the driver gives one. To
regulate on your own sensor, set its id; the heater's sensor stays the fallback.

```yaml
substitutions:
  sensor: my_room_temperature
```

### Run on power (recommended)

Out of the box the heater regulates itself, and that control is coarse. It reads its own
sensor in whole degrees, picks its level from how far that sensor is below target, and
switches off at the target instead of turning down, to ignite again 2 °C lower. When level 1
is more than the room needs, it ignites again and again, each time running the glow plug and
the fuel pump at its highest rate. When level 1 is not enough, it warms up slowly and stays
below the target.

Add the power controller from heater-control and the heater runs on power instead: the ESP
asks for a percentage from your own sensor, and alternates between two levels to get the
power in between. It reaches the target quickly and holds it. When even level 1 is too much
it still has to stop now and then, but it stays on level 1 longer, so it ignites less often.
The story behind it:
[What a Vevor 8 kW diesel heater taught me about writing a heating algorithm](https://solutions.czyk.nl/articles/vevor-8kw-diesel-heater-algorithm/).

```yaml
substitutions:
  sensor: my_room_temperature
  driver: none

packages:
  climate:
    url: https://github.com/CZYK-Solutions/esphome-diesel-heater-climate
    files: [esphome.yaml]
  heater:
    url: https://github.com/CZYK-Solutions/esphome-vevor-diesel-heater-ble
    files: [esphome.yaml, heater-control.yaml]
    ref: release/v0
  power:
    url: https://github.com/CZYK-Solutions/heater-control
    files: [esphome/alternating.yaml, esphome/power_controller.yaml]
    ref: main
```

It is a simple PI controller, meant as a starting point. What it adds, how to tune it with
`power_kp` and `power_ki`, and how to add your own steps or replace it:
[Power controller](https://github.com/CZYK-Solutions/heater-control/blob/main/esphome/README.md#power-controller).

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
