# SolarXiao Advanced E22P — Meshtastic 2.8.4

Standalone build repository for the SolarXiao Advanced Plus carrier. Firmware reports **XIAO_NRF52_KIT (88)** and build target **seeed_xiao_nrf52840_kit** so clients can recognize it. The application still uses the SolarXiao-specific E22P, GPS, I2C and PA settings.

This repository contains the current SolarXiao Advanced firmware, its build workflow and documentation.

The workflow checks out official Meshtastic commit `24904d026546b3cab49344010a1948474e725d2f` (v2.8.4.24904d0), patches the XIAO kit variant with the SolarXiao settings, and builds `seeed_xiao_nrf52840_kit`.

## Download

Current build: **2.8.4.24904d0 Beta** (2026-12-25)

| USB application | Bluetooth application | Checksums |
| --- | --- | --- |
| [UF2](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0.uf2) | [OTA ZIP](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0-ota.zip) | [SHA256SUMS.txt](SHA256SUMS.txt) |

Use GitHub's **Download raw file** button and keep the OTA ZIP intact. [Identity metadata](firmware-seeed_xiao_nrf52840_kit-2.8.4.24904d0.mt.json) is also included.

This build was compiled locally with PlatformIO 6.2.0 from the same patch and verification steps as the workflow below; the local build also used `-fmacro-prefix-map` to keep the build machine's folder path out of the binary. It uses 8 dB PA gain allowance and a 22 dBm chip cap. Flash: 739,200 / 815,104 bytes; static RAM: 97,136 / 248,832 bytes. RF output has not been measured.

### Changes to know about in 2.8.4

- New US nodes default to LongTurbo when the region is first picked on the device screen. LongTurbo and LongFast nodes cannot hear each other. Existing presets are kept.
- Upgrading from 2.7 gives the node a new node number and turns off public position and telemetry broadcasts. Back up keys and configuration first.
- See the [upstream release notes](https://github.com/meshtastic/firmware/releases/tag/v2.8.4.24904d0).

## Build with GitHub Actions

Open [GitHub Actions](https://github.com/KF7R/solarxiao-meshtastic-firmware/actions/workflows/build.yml), select a successful run, and download **SolarXiao-2.8.4-XIAO-NRF-KIT-D0-GPS-USB-BLE**. Extract the outer artifact ZIP. It holds the UF2, the inner `-ota.zip`, metadata, checksums and install notes. Artifacts expire; the files above do not.

A second artifact contains the ELF/HEX, generated board sources, build log and validation record. The workflow verifies XIAO hardware identity, GPS/I2C/PA definitions, UF2 family and address bounds, application-only DFU manifest, S140 7.3.0 requirement (0x0123), CRC16, and application bytes against the HEX/UF2.

Builds run when the workflow changes or via **Run workflow** on main. Compilation and file checks do not establish on-device operation or successful BLE transfer.

## Wiring

Based on the designer's Advanced Plus schematic dated 2026-10-03:

| Function | XIAO assignment |
| --- | --- |
| Radio CS / IRQ | D4 / D1 |
| Radio RESET / BUSY | D2 / D3 |
| Radio SPI SCK / MISO / MOSI | D8 / D9 / D10 |
| GPS module RX / TX | D6 / D7 |
| I2C SDA / SCL | logical 30 / 31, NFC1 / NFC2 |
| GPS enable | D0, active high |

Radio EN is tied to 3.3 V on the carrier; D5 is not used. DIO2 controls T/RCTRL; DIO3 supplies the 1.8 V TCXO reference. NFC GPIO configuration is enabled. UART GPS starts at 9600 baud with no L76K-specific default. D0 provides active-high GPS enable control: high when active, low during hard sleep. The build patches the upstream GPS enable-pin check to support valid GPIO number zero.

U17 GPS connector schematic numbering: 1 D0 (active-high GPS enable), 2 GPS RX (MCU D6), 3 GPS TX (MCU D7), 4 GND, 5 3.3 V. Verify the chosen GPS breakout's supply requirements before using pin 5; connector numbering is not a physical viewing-order diagram.

U14 I2C connector numbering: 1 GND, 2 3.3 V, 3 SDA, 4 SCL.

The Adafruit Ultimate GPS breakout (product 746) uses all five connections: EN to pin 1, RX to pin 2, TX to pin 3, GND to pin 4, and VIN to pin 5. Its active-high enable matches this build. Verify physical pin orientation before applying power. Firmware can be installed without a GPS; leave fixed position enabled until live GPS coordinates are wanted.

## Power and limitations

This build follows the published Spicy E22P configuration: `TX_GAIN_LORA = 8` dB and `SX126X_MAX_POWER = 22` dBm. **Set requested transmit power to 30 dBm for the intended full-power operating point in normal mode**; requested 30 maps to chip drive 22, and requested 18 maps to chip drive 10. Licensed mode bypasses gain correction but retains the 22 dBm cap. The 8 dB allowance comes from the author's configuration, not a calibration of this board. Actual RF output and supply behavior under TX must be measured. Source: [published Spicy E22P recipe](https://github.com/ascendr/firmware/blob/cb718ee5ff294739232a5efefd4b53c8f6720af8/variants/nrf52840/seeed_xiao_nrf52840_kit/variant.h).

Lower power settings are not calibrated. The solar charger's status outputs are not connected to the MCU; the inherited XIAO charge detector cannot reliably indicate solar charging. Battery ADC settings remain inherited from the XIAO kit.

A successful build and UF2 checks establish compilation and file structure, not on-device performance. This 2.8.4 build has not been flashed or tested on hardware, including with a GPS receiver.

## Flash

Back up your configuration first. Double-tap the XIAO reset button to enter its UF2 bootloader and copy only the SolarXiao `.uf2` to the bootloader drive. Reconnect after it restarts, select the appropriate region, enable GPS, and inspect GPS/I2C detection.

## BLE OTA

The verified device bootloader is **0.9.2-OTAFIX2.3-BP1.4**, Board-ID **nRF52840-SeeedXiaoSense-v1**, SoftDevice **S140 7.3.0**. The package targets S140 7.3.0 and starts the application at **0x27000**.

If the node does not already report them, install this application over USB first so the node reports XIAO_NRF52_KIT and the stock XIAO build-target name. For subsequent updates, connect in Meshtastic Android, open Firmware Update, choose the local/custom firmware option and BLE, and select the application `-ota.zip`. Keep the device powered and phone nearby until the update and reboot finish.

Use the custom package from this repository. An official stock XIAO firmware download lacks the SolarXiao-specific settings. The outer GitHub artifact ZIP and OTAFIX bootloader ZIP are not application DFU packages.

If your Android version cannot complete the update, [OTAFIX documents Nordic DFU apps](https://github.com/oltaco/Adafruit_nRF52_Bootloader_OTAFIX#recommended-ota-dfu-settings); the device advertises as `XIAO_DFU` in BLE DFU mode.

## References

- [Designer hardware](https://github.com/wehooper4/Meshtastic-Hardware/tree/main/XaioSeries/SolarXaio)
- [Advanced Plus schematic](https://github.com/wehooper4/Meshtastic-Hardware/blob/main/XaioSeries/SolarXaio/Advanced/Plus/Schematic_SolarXaio_ADV%2B_2026-10-03.pdf)
- [XIAO I2C/GPS upstream PR](https://github.com/meshtastic/firmware/pull/8866)
