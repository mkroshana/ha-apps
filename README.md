# Home Assistant Apps

Custom Home Assistant Apps (Add-ons) repository with pre-built `amd64` and `aarch64` images hosted on GitHub Container Registry (`ghcr.io`).

[![Open your Home Assistant instance and show the add add-on repository dialog with a specific repository URL pre-filled.](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fmkroshana%2Fha-apps)

Or add this repository URL manually in **Settings → Apps → App Store → ⋮ → Repositories**:

```text
https://github.com/mkroshana/ha-apps
```

## Available Apps

| App | Architectures | Description | Docs |
|---|---|---|---|
| **Network UPS Tools (APC Modbus USB)** (`nut_apc_modbus`) | `amd64`, `aarch64` | NUT `2.8.5` built with `networkupstools/libmodbus` (`rtu_usb`) so `apc_modbus` works over USB alongside all standard NUT drivers | [DOCS.md](nut_apc_modbus/DOCS.md) |

### Why `nut_apc_modbus` exists

Upstream [hassio-addons/app-nut](https://github.com/hassio-addons/app-nut) compiles against Debian's stock `libmodbus` package, which supports `apc_modbus` only over Serial or TCP ([PR #449](https://github.com/hassio-addons/app-nut/pull/449)). Modern APC Smart-UPS units (e.g. Smart-UPS 750 / 1000 / 1500) connected over USB fall back to `usbhid-ups`, omitting load (`ups.load`), wattage (`ups.realpower`), input/output voltage, output current, and temperature telemetry.

This fork compiles NUT against the `networkupstools/libmodbus` `rtu_usb` branch with `--with-libusb` so `apc_modbus` works natively over a USB cable inside Home Assistant OS.

## Credits & Licenses

- Based on [hassio-addons/app-nut](https://github.com/hassio-addons/app-nut) (MIT License, Copyright © 2018-2026 Dale Higgs).
- Bundles [networkupstools/libmodbus (`rtu_usb`)](https://github.com/networkupstools/libmodbus/tree/rtu_usb) (LGPL-2.1-or-later) and [networkupstools/nut](https://github.com/networkupstools/nut) (GPL-2.0-or-later).
- See [LICENSE](LICENSE) for full details.

## AI Disclaimer

This repository's packaging, `Dockerfile` modifications, GitHub Actions workflow, and documentation were created with AI assistance, reviewed and tested on real hardware (`APC Smart-UPS 750` over USB on Home Assistant OS), and are provided as-is under the [MIT License](LICENSE).
