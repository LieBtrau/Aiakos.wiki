# Bluetooth Low Energy Module
* If we wake it once every 900ms, up to 1 year battery life on a coin cell should be possible
* The FMP (find me protocol) could be most useful to verify that the dongle is still in range.

## Manufacturers
* Olimex MOD-nRF8001
 * €10
 * many other modules for hobbyists also feature the Nordic nRF8001.
 * [SDK from Nordic with Arduino example](https://github.com/NordicSemiconductor/ble-sdk-arduino)
* BlueCreation BC118
 * 1mm pitch
* SiliconLabs BLE112-A-V1
* Microchip RN4020 : possible quite some work to port the library to Atmel MCU
* MikroElektronika MIKROE-1597
* Broadcom BCM20736S, BCM20737S -> lacking documentation
* Panasonic (ball grid array -> not suited for manual placement)
 * ENW-89820A3KF -> BlueRadios stack
 * ENW-89835A1KF -> need to write code for the TI MCU on the module

* [LF section](LF section): Describes the low frequency functionality to wake up the mobile unit.
