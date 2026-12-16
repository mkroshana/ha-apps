# Changelog

## 0.18.2-modbus-usb.1

- Initial release forked from [hassio-addons/app-nut v0.18.2](https://github.com/hassio-addons/app-nut/releases/tag/v0.18.2).
- Compiled `networkupstools/libmodbus` (`rtu_usb` commit `e70f8c4a2ea91b30eafa0c8c68b99e2a69e5a1e8`) with `--with-libusb` and NUT `2.8.5` so `apc_modbus` supports USB connections natively.
- Set default device configuration to `name: apc-ups`, `driver: apc_modbus`, `port: auto`.
- Added pre-built `amd64` and `aarch64` GHCR container images.
