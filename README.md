# Toshiba Shorai P2 — ESPHome & Home Assistant

An independent, field-tested ESPHome configuration for local integration of a Toshiba Shorai P2 air conditioner with Home Assistant. This project documents a working installation and configuration extensions; it is not a new Toshiba protocol implementation or an official Toshiba product.

## Tested environment

| Item | Tested configuration |
| --- | --- |
| Indoor unit | RAS-B13P2KVSG-E |
| Outdoor unit | RAS-13P2AVSG-E |
| Controller | ESP32 DevKit V1 (ESP32-WROOM-32) |
| Framework | ESP-IDF |
| ESPHome | 2026.11.2 |
| Upstream component | `toshiba_suzumi` from pedobry/esphome_toshiba_suzumi |
| Upstream revision | `main` at build time; exact commit not recorded |
| Home Assistant interface | ESPHome native API with encryption |
| Test date | December 2026 |

## Features observed

- Local, two-way climate integration with Home Assistant.
- Automatic discovery of supported air conditioner features.
- Heating, Eco mode, temperature feedback, air direction and power-level controls.
- Ionizer control and exposed defrost-related entities.
- Native energy (Wh) and power (W) readings, outdoor temperature and timer information.
- Compressor load, coil temperatures and error-code diagnostics.
- Bluetooth LE proxy with a Home Assistant enable/disable switch and Wi-Fi reconnection handling.
- Wi-Fi signal, uptime, available heap and largest free heap block diagnostics.
- ESPHome OTA update configuration and encrypted native API.

Entity availability does not establish that every exposed command or diagnostic value has been independently validated.

## Observed operating snapshot

| Metric | Value |
| --- | ---: |
| Operating mode | Heat / Eco |
| Target / reported room temperature | 21 / 21 °C |
| Outdoor temperature | 1 °C |
| Reported electrical power | 209.9 W |
| Reported energy | 713 Wh |
| Reported compressor load | 21.2% |
| Free memory | 104,228 B |
| Largest free memory block | 73,728 B |
| Wi-Fi RSSI | -25 dBm |
| Uptime | 11,284 s |

These are observations from one installation, not guaranteed performance specifications or calibrated energy measurements.

## Configuration notes

The project uses the upstream Toshiba component as an ESPHome external dependency rather than vendoring its source. The configuration combines ESP-IDF, native API encryption, automatic capability discovery, BLE proxy control and diagnostic sensors.

The Bluetooth switch restores its saved state after a reboot. In this installation, an apparent restoration problem was resolved by allowing the default delayed flash write to complete before restarting. No custom flash-write interval or additional boot synchronization was required.

For reproducible builds, record and pin the exact upstream Git commit after confirming it matches a tested firmware build. A moving `main` branch is not a reproducible release.

## Known limitations

- Compatibility is reported for one P2 installation, not all Toshiba models.
- The diagnostic model string differs from the commercial indoor-unit model number.
- Compressor current and fan-speed values require further validation; they should not be treated as calibrated measurements.
- Long-term reliability, all operating modes and energy measurement accuracy have not been independently established.
- Hardware installation and electrical safety verification must be performed by a qualified HVAC technician. This repository does not provide an internal wiring or service procedure.

## Security and privacy

Keep API encryption keys, Wi-Fi credentials, fallback access-point credentials and any OTA secrets out of the public repository. Use a private `secrets.yaml` and publish only placeholder examples. Rotate any credentials that have previously been disclosed. Remove serial numbers, MAC addresses, local IP addresses and other identifying details from screenshots before publishing them.

## Credits and upstream projects

- **Petr Dobry / pedobry** — original Toshiba ESPHome component and protocol implementation: https://github.com/pedobry/esphome_toshiba_suzumi (GPL-3.0; see the upstream LICENSE).
- **automatous-io and contributors** — Shelly Gen4 ESPHome project, source of inspiration for the BLE proxy switch and reconnection behavior: https://github.com/automatous-io/shelly-gen4-esphome (Apache-2.0).
- **ESPHome contributors** — ESPHome framework: https://github.com/esphome/esphome (see its LICENSE for component-specific terms).

The local contribution consists of the P2 compatibility report, configuration integration, diagnostic additions and installation observations. All upstream authors retain copyright in their respective work.

## License

The intended license for the repository's original software/configuration contributions is GNU General Public License v3.0. The full GPL-3.0 license text is included in `LICENSE`; Apache-2.0 is included in `licenses/Apache-2.0.txt`. See `THIRD_PARTY_NOTICES.md`.

Third-party material remains subject to its original license. If upstream code or configuration excerpts are redistributed, preserve applicable copyright and attribution notices, include the relevant license texts and any applicable NOTICE file, and identify modifications. The original component is not bundled here. No precompiled firmware is distributed by this source configuration package.

Third-party photographs and wiring illustrations are not included; their redistribution permissions must be checked separately.

Toshiba, Carrier, Shelly and Home Assistant names are used for identification only. This independent project is not affiliated with or endorsed by those organizations.

## Software setup

1. Use ESPHome Device Builder (tested with 2026.11.2).
2. Copy `toshiba-shorai.yaml` into your ESPHome configuration directory. Merge the entries from `secrets.example.yaml` into your private `secrets.yaml` and replace every placeholder. Generate an API key using a cryptographically secure random generator (32 bytes, Base64).
3. Validate and compile the YAML. Use the ESPHome integration in Home Assistant and the matching API key. For installation inside the air conditioner, use a qualified HVAC technician.
4. Check the discovered entities and verify that the Bluetooth switch retains its state after the normal flash-write delay.

The public configuration is sanitized from the working installation; it has not been rebuilt independently.

## Home Assistant screenshots

### Climate controls

![Climate controls](screenshots/controls.webp)

### Energy monitoring and sensors

![Energy monitoring and sensors](screenshots/sensors.webp)

### Device configuration

![Device configuration](screenshots/configuration.webp)

### Extended diagnostics

![Extended diagnostics](screenshots/diagnostics.webp)
