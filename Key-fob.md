The remote is the device that allows owners to gain access to their property.  The device functions as a battery-operated wireless key.  Every key is unique, but multiple keys can be assigned to a single property.
The remote has a number of security features to prevent unauthorized access to the property:

* Every transmitted message should be unique.  This prevents replay-attacks.
* When a transmitted message is known, it should be virtually impossible to predict the next transmitted message.
* Every device can uniquely be identified (e.g. using a serial number)

## Functionality
* Normal operation: Sleep until woken by an RF-field, provide authentication info after wake-up
* Secure pairing with garage controller
* Push button for manual wake-up and transmission
* buzzer or LED for audible or visual feedback during pairing and access.

## Requirements
* It must be small
* Preferably using standard protocols so that it's easier to use it later on in other projects and make it talk to COTS hardware.
* Long range transceiver module
* Low power.  Preferably 3V3, not 5V.  AVR needs 5V to run at 16MHz, on 3V3 it can only take 8MHz.
* Sufficient calculation power to do ECDH in less than a second.  AVR-16MHz takes 800ms to do 192bit-ECDH.  STM32-72MHz does the same operation in 50ms.

## Wireless module choice
[Long range wireless](https://github.com/LieBtrau/Aiakos/wiki/Long-range-wireless)

# Wake-up receiver
To reduce power consumption, the use of sleep modes is needed.  The system should only be awake when communication is needed.  Two options are possible:
* Polling mode: wake up at regular intervals and check if startup is needed.  In this case there would still be a lot of intervals when waking up was not needed.  The Bluetooth Low Energy standard is very suitable for this.  Many modules and chipsets are available (TI CC2540, NordicSemi, CSR, ...).  
The RN4020 from Microchip is a standalone BLE-module with a UART interface.  No BT-stack data is needed on the host processor.  It's also relatively easy to solder by hand.
 * Power consumption can be kept low if the module is kept in deep sleep constantly.  All BT-communication works in this mode, but the UART baudrate is limited to 2400baud.
 * If the advertisement interval is set to 1-2 seconds, the module will consume very little power and still it accepts connections within a matter of seconds.
 * As the BTLE will only be used to wake up the key fob, it will not be in active ("high" power) mode for a long time.
 * The RN4020 has a GPIO that becomes high when there's a BLE-connection.  It can be used to wake up the host processor from power down mode.
 * The RN4020 can support the "Find Me Profile" so that the key fob can easily be found.
 * The RN4020 supports authentication, so that only the bounded peer can wake up the key fob, if desired.
* Interrupt mode is another option.  The detection of an LF-field wakes up the module.  A [3D LF wakeup receiver](https://github.com/LieBtrau/Aiakos/wiki/LF-section) can be used.  This method is widely used in automotive industries.  A constant power consumption as low as 10µW can be achieved.
 * Power consumption in key fob will be smaller than BLE.
 * Wake up from sleep will be faster than BLE.
 * Consumes a lot of power on TX-side to generate the LF-field.
 * Relatively simple hardware without extras.
 * Takes more PCB space, certainly on the TX-side.
 * 3D LF wakeup receiver is not secure
 * No extras like "FindMe"-profile.

# Battery
## Supply voltage
The RN4020 consumes much less power on 1.8V than on 3.3V.  Some MCU's operate from 1.8V onwards (e.g. ATTiny).  The LF wake up receiver needs at least 2.4V.  Which leads to choosing a supply voltage around 3V.

## Energy needed
The fob should work at least two years on a single charge.

## Indicator
There should be a battery low indicator.  For NiMH batteries the detection point could be around 1.2V/cell.  It depends on the application.  For some high power applications (like my front light), the limit should be at 1.28V/cell.

## Battery options
For rechargeable batteries, the best energy cost ratio is for AA: 17.1KJ/€.  The downside is that two of them would be needed, which take up a lot of space.  
I would opt for non-rechargeable batteries.  This is an application where the power is consumed in little bits over a long period in time.  This is not the strong point of NiMH with its big self discharge.  NiMH is more suitable for bigger loads over shorter periods of time.  
NiMH suffers from high self discharge.  Li-ion technology has much lower self discharge.

| Option | Size | Rechargeable  | Total voltage  | Cost | Energy | Energy cost ratio | Max. current drain 2 years |
|---|---|---|---|---|---|---|---|
| 2x GP85AAAHC | AAA | yes | 2.4V-2.8V | €5.16 | 7.3KJ | 1.4KJ/€ | 37µA |
| 2x GP210AAHCB-C4 | AA | yes |  2.4V-2.8V | €9.04 | 20.2KJ | 2.2KJ/€ | 107µA |
| 2x Varta V4003 | AAA  | no | 3V | €1.56 |  13.0KJ | 8.3KJ/€ | 68µA |
| 2x Varta V4006 | AA | no | 3V | €1.64 | 28.1KJ | 17.1KJ/€ | 148µA |
| CR-2032/BN | 2032 | no | 3V | €0.92 | 2.4KJ | 2.6KJ/€ | 13µA |

# Processor
## Requirements
* 3V3 not 5V in order to limit power consumption
* small module
* easy to solder by hand (pitch >= 1.27mm)
* Enough processing power to calculate ECDH in less than a second.
* supported by Arduino STM32 SDK.
* SPI peripheral
* cheap

## Choice
* Arduino Pro Mini
    * [AliExpress](http://www.aliexpress.com/item/ProMini-ATmega328P-3-3V-Compatible-for-Arduino-Pro-Mini/32525927539.html)
    * Only has 1 serial port.  At least two are needed : 1 for BLE and 1 for wired pairing. A third one could be used for debug.
* NUCLEO-F103RB:
    * STM32F1 MCU
    * 3V3
    * embedded ST-Link
    * 128K flash
    * good STM32duino support
    * Nucleo-64 form factor: big PCB (70 x 80 mm)
* NUCLEO-F303K8: 
    * Nucleo-32 form factor (18.5 x 50.3 mm)
    * 3V3
    * embedded ST-Link
    * 64K flash
    * very little STM32duino support