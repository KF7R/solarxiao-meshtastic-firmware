# SolarXiao Advanced E22P firmware

Custom Meshtastic firmware for the **SolarXiao Advanced Plus** carrier with an E22P radio.

## Download

**2.8.4.24904d0 Beta** (2026-12-25), built from [official Meshtastic v2.8.4.24904d0](https://github.com/meshtastic/firmware/releases/tag/v2.8.4.24904d0)

| Install over | File |
| --- | --- |
| USB | [UF2](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0.uf2) |
| Bluetooth | [OTA ZIP](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0-ota.zip) (keep it zipped) |

Use GitHub's **Download raw file** button. See also [checksums](SHA256SUMS.txt) and [build metadata](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0.mt.json).

> This build passed compile and file checks but has not been tested on hardware. Try it on a node you can reach by USB first.

> **Use only the files from this repository.** The firmware reports itself as XIAO_NRF52_KIT (88), target `seeed_xiao_nrf52840_kit`, so an updater may offer the official Seeed XIAO firmware. That version lacks the SolarXiao settings.

## Before you update

- Back up your configuration and keys.
- New US nodes default to LongTurbo when the region is first picked on the device screen. LongTurbo and LongFast nodes cannot hear each other. Existing presets are kept.
- Upgrading from 2.7 gives the node a new node number and turns off public position and telemetry broadcasts.

## Install over USB

1. Double-tap the XIAO reset button to enter the UF2 bootloader.
2. Copy the `.uf2` file to the drive that appears and wait for the restart.
3. Check that the node reports `2.8.4.24904d0`, then check the region, GPS and I2C devices.

## Install over Bluetooth

1. Connect in Meshtastic Android and open Firmware Update.
2. Choose the local/custom firmware option and select the `-ota.zip`.
3. Keep the phone close and the device powered until it restarts.

The package needs SoftDevice **S140 7.3.0**. If the node does not already report XIAO_NRF52_KIT, install over USB first. If the app cannot finish the update, see the [OTAFIX notes on Nordic DFU apps](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX#recommended-ota-dfu-settings); the device appears as `XIAO_DFU` in DFU mode.

## Wiring

From the designer's Advanced Plus schematic dated 2026-10-03:

| Function | XIAO assignment |
| --- | --- |
| Radio CS / IRQ | D4 / D1 |
| Radio RESET / BUSY | D2 / D3 |
| Radio SPI SCK / MISO / MOSI | D8 / D9 / D10 |
| GPS module RX / TX | D6 / D7 |
| GPS enable | D0, active high |
| I2C SDA / SCL | 30 / 31 (NFC1 / NFC2) |

Radio EN is tied to 3.3 V on the carrier, and D5 is not used. DIO2 switches transmit; DIO3 supplies the 1.8 V TCXO.

| Connector pin | U17 (GPS) | U14 (I2C) |
| --- | --- | --- |
| 1 | GPS enable (D0) | GND |
| 2 | GPS RX (D6) | 3.3 V |
| 3 | GPS TX (D7) | SDA |
| 4 | GND | SCL |
| 5 | 3.3 V | – |

The Adafruit Ultimate GPS (product 746) connects as EN 1, RX 2, TX 3, GND 4, VIN 5. For other modules, check the supply voltage before using pin 5. These are schematic numbers, so confirm the physical pin order before applying power. GPS runs at 9600 baud and is optional.

## Transmit power

The build uses an 8 dB PA gain allowance and a 22 dBm chip limit, from the [published Spicy E22P recipe](https://github.com/ascendr/firmware/blob/cb718ee5ff294739232a5efefd4b53c8f6720af8/variants/nrf52840/seeed_xiao_nrf52840_kit/variant.h).

- **Set transmit power to 30 dBm for full power in normal mode.** That drives the chip at 22 dBm; a setting of 18 drives it at 10 dBm.
- Licensed mode skips the gain correction but keeps the 22 dBm chip limit.
- These values are not calibrated for this board. Measure the actual RF output and supply behavior.

The firmware cannot reliably show solar charging, because the charger's status pins are not connected to the XIAO.

## Build it yourself

Run the [build workflow](https://github.com/KF7R/solarxiao-meshtastic-firmware/actions/workflows/build.yml), or let it run when the workflow file changes. It patches official Meshtastic commit `24904d026546b3cab49344010a1948474e725d2f` with the SolarXiao settings, builds it and checks the files. The published files were built locally from the same steps, so checksums may differ.

## References

- [Designer hardware](https://github.com/wehooper4/Meshtastic-Hardware/tree/main/XaioSeries/SolarXaio)
- [Advanced Plus schematic](https://github.com/wehooper4/Meshtastic-Hardware/blob/main/XaioSeries/SolarXaio/Advanced/Plus/Schematic_SolarXaio_ADV%2B_2026-10-03.pdf)
- [XIAO I2C/GPS upstream PR](https://github.com/meshtastic/firmware/pull/8866)
