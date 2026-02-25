# Repository Archived

This repository is **archived** and kept only for curiosity and historical reference.

Active development has moved to:
`https://github.com/JYewman/rointe_integration`

Please use that project instead of this one.

## Important migration note

When you move from this integration to the newer one, Home Assistant will treat it as a
new installation. All devices will get new entity IDs, so you must update any
existing automations, scripts, and dashboards that referenced the old IDs.

# rointe-hass

A minimal integration for Rointe radiators in Home Assistant. 🏡

**Supported Devices**
- Series-D Radiators
- Belize and Olympia Radiators (Nexa support untested)
- Series-D Towel rails
- Oval Towels (Nexa support untested)
- Thermostats

## Features
- Ability to control the temperature
- Provides a sensor with the current temperature, as measured by the device.
- Choose between presets (Eco, Comfort) or Manual Mode
- Notification of firmware updates available (not working in Nexa)
- Energy data (Current power and consumed energy) (not working in Nexa)

## Installation
Please follow these steps:

1. Copy `custom_components/rointe` into your Home Assistant `custom_components` directory.
2. If you previously vendored the SDK, remove any old `custom_components/rointesdk` folder.
3. Restart Home Assistant (it should auto-install the `websocket-client` dependency).
4. Add the integration from Settings -> Devices & Services -> Add Integration -> *Rointe Heaters*.
5. Select **Nexa** as the API type in the config flow.

