# Home Assistant App: Network UPS Tools (APC Modbus USB)

A fork of [hassio-addons/app-nut](https://github.com/hassio-addons/app-nut) (`v0.18.2`) built with [networkupstools/libmodbus (`rtu_usb`)](https://github.com/networkupstools/libmodbus/tree/rtu_usb) and NUT `2.8.5` so the `apc_modbus` driver works natively over **USB** on modern APC Smart-UPS units inside Home Assistant OS.

See [DOCS.md](DOCS.md) for prerequisites, configuration examples, and options documentation.

## Credits

- Upstream app: [hassio-addons/app-nut](https://github.com/hassio-addons/app-nut) by Dale Higgs (MIT License).
- USB Modbus support: [networkupstools/libmodbus (`rtu_usb`)](https://github.com/networkupstools/libmodbus/tree/rtu_usb) (LGPL-2.1-or-later) and [networkupstools/nut](https://github.com/networkupstools/nut) (GPL-2.0-or-later).

## AI Disclaimer

This app's packaging, `Dockerfile` modifications, CI workflow, and documentation were created with AI assistance, reviewed and tested on real hardware (`APC Smart-UPS 750` over USB on Home Assistant OS), and are provided as-is under the MIT License.
