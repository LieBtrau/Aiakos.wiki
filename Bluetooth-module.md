# Bluetooth Low Energy Module
* If we wake it once every 900ms, up to 1 year battery life on a coin cell should be possible
* The [Proximity Profile](https://developer.bluetooth.org/TechnologyOverview/Pages/PXP.aspx) could be most useful to verify that the dongle is still in range.

## Bluetooth trackers
* Tile : most popular tracking device, good ratings
* [TinyFinder from TrackOn](http://trackon.nl/bluetooth-tracker/)
    * Cheap: €13.5 (+sending=€20)
    * Uses Nordic nrf51822
    * iOS + Android
* [Bluetooth Honey from PebbleBee](https://pebblebee.com/product/bluetooth-honey/)
    * Expensive: €28.5
    * Uses CSR1010
    * battery life: up to 3 years on a CR2430 (mine lasted a few months, according to reviews I'm not the only one)
    * Android application doesn't seem to work well, newer versions are working better but the functionality has greatly been reduced.
    * BT services: battery level, immediate alert, link loss, tx power
* Duet Protag: €33
    * Android + iOS
    * Uses CSR1010 (see [FCC](http://fccid.net/document.php?id=2510672))
    * battery life: 6months (CR2016)
* Gigaset G-Tag: €20
    * Android + iOS
    * not FCC compliant
    * BT services: battery level
* Kensington Proximo: €22
    * iOS only
    * Uses TI CC2541 (see [FCC](http://fccid.net/number.php?fcc=GV3M01159&id=980842#axzz3XsboQJsy))

## Manufacturers
* CSR CSR8510
    * Used on the LairdTech BT800 (USB only)
* CSR CSR1012
    * Microchip RN4020
    * Used on the [PebbleBee Bluetooth Honey](https://pebblebee.com/product/bluetooth-honey/)
    * module to module communication possible
    * quite some work to port the library to Atmel MCU
    * no need to reprogram module firmware, just setup the parameters
    * Available from [Mouser](http://www.mouser.be/ProductDetail/Microchip-Technology/RN4020-V-RM/?qs=sGAEpiMZZMsF1ODjcwEocHyCFP%2fwHEaf%2fRIhh6nv4Qk%3d) and [Digikey](http://www.digikey.com/product-detail/en/RN4020-V%2FRM/RN4020-V%2FRM-ND/4899943)
    * Module has no reset input
* Nordic nrf52832
    * Adafruit Feather nRF52 Bluefruit : includes MCU, which can be debugged.
        * [debugging with STLINK](https://pcbreflux.blogspot.com/2016/09/nrf52832-first-steps-with-st-link-v2.html)
    * Seeed module : [Digikey 1597-1434-ND](https://www.digikey.com/product-detail/en/seeed-technology-co-ltd/317030213/1597-1434-ND/6578366)
* Nordic nrf85122
    * Peripheral role only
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
     * Only the custom MelodySmart and Mesh profiles, so can't be used with COTS bluetooth trackers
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