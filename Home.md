# Bluetooth Low Energy Module
* If we wake it once every 900ms, up to 1 year battery life on a coin cell should be possible
* The [Proximity Profile](https://developer.bluetooth.org/TechnologyOverview/Pages/PXP.aspx) could be most useful to verify that the dongle is still in range.

## Manufacturers
* CSR CSR1012
 * Microchip RN4020
 * Used on the [PebbleBee Bluetooth Honey](https://pebblebee.com/product/bluetooth-honey/)
 * module to module communication possible
 * possible quite some work to port the library to Atmel MCU
 * no need to reprogram module firmware, just setup the parameters
 * Available from [Mouser](http://www.mouser.be/ProductDetail/Microchip-Technology/RN4020-V-RM/?qs=sGAEpiMZZMsF1ODjcwEocHyCFP%2fwHEaf%2fRIhh6nv4Qk%3d) and [Digikey](http://www.digikey.com/product-detail/en/RN4020-V%2FRM/RN4020-V%2FRM-ND/4899943)
* Nordic nrf85122
 * Used on the [Relayr Wunderbar](https://github.com/relayr)
 * Order from seeedstudio, redbearlabs
 * RFD22301 : has Arduino libraries (BT LE only for communication with Android and iOS), available from Mouser
 * free tools available to compile firmware for this module
 * [RFDuino](http://www.rfduino.com/product/rfd22301-rfduino-ble-smt/index.html)
 * Using nrf51822 and high level API
* Nordic nrf8001
 * €10
 * Available as module: 
  * MikroElektronika MIKROE-1597
  * Olimex MOD-nRF8001
 * only to be used in peripheral mode
 * [SDK from Nordic with Arduino example](https://github.com/NordicSemiconductor/ble-sdk-arduino)
 * Modules
  * [BLEduino](http://bleduino.cc/)
* BlueCreation BC118
 * 1mm pitch
* SiliconLabs BLE113
 * Modules
  * [FemtoduinoBLE](http://staging.femtoduino.com/spex/femtoduino-ble)
   * Using TI CC2540 and BGlib
   * Arduino[Arduino BGlib](https://github.com/jrowberg/bglib)
* SiliconLabs BLE112-A-V1
 * Based on TI CC254x, only to be programmed with expensive IAR compiler.
 * Modules
  * [BLE Shield](http://www.mkroll.mobi/?page_id=1124)
* Broadcom BCM20736S, BCM20737S -> lacking documentation
* Panasonic (ball grid array -> not suited for manual placement)
 * ENW-89820A3KF -> BlueRadios stack
 * ENW-89835A1KF -> need to write code for the TI MCU on the module

#Inductive implementation
* [LF section](LF section): Describes the low frequency functionality to wake up the mobile unit.
