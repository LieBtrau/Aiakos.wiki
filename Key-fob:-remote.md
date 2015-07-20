The remote is the device that allows owners to gain access to their property.  The device functions as a battery-operated wireless key.  Every key is unique, but multiple keys can be assigned to a single property.
The remote has a number of security features to prevent unauthorized access to the property:

* Every transmitted message should be unique.  This prevents replay-attacks.
* When a transmitted message is known, it should be virtually impossible to predict the next transmitted message.
* Every device can uniquely be identified (e.g. using a serial number)

## Functionality
* Normal operation: Sleep until woken by an RF-field, provide authentication info after wake-up
* Secure pairing with garage controller

## Requirements
* It must be small
* Preferably using standard protocols so that it's easier to use it later on in other projects and make it talk to COTS hardware.
* Range should only a be a few meters.
* Low power.
* Certified module

## Choice
These requirements leaded to opting for a Bluetooth low energy module.  With the current "Internet of Things"-hype, they're quite common.  The RN4020 from Microchip is relatively easy to solder and has a simple UART interface.
* [Bluetooth modules](Bluetooth module)

# Wake-up receiver
Although the RN4020 is a low power module, it still consumes 2.3mA at 3.3V in central role when no connection 
is present.  That's too much too make it live for a year on a button cell.  The use of sleep modes is needed.  The module should only be awake when communication is needed.  Either we use external intelligence to wake it up at predefined intervals -> polling mode.  In this case there would still be a lot of intervals when waking up was not needed.  Interrupt mode is a better option, but requires extra hardware.  The detection of an LF-field could wake up the module.
* [LF section](LF section): Describes the low frequency functionality to wake up the mobile unit.

# Battery
## Supply voltage
The RN4020 consumes much less power on 1.8V than on 3.3V.  Some MCU's operate from 1.8V onwards (e.g. ATTiny).  The LF wake up receiver needs at least 2.4V.  Which leads to choosing a supply voltage around 3V.
## Energy needed
The fob should work at least a year on a single charge.
## Battery options
For rechargeable batteries, the best energy cost ratio is for AAA: 1.2V * 850mAh / €2.58 = 1.4KJ/€.  The downside is that two of them would be needed, which take up a lot of space.

| Option | Size | Rechargeable  | Total voltage  | Cost | Energy | Energy cost ratio |
|---|---|---|---|---|---|---|
| 2x GP85AAAHC | AAA | yes | 2.4V-2.8V | €5.16 | 7.3KJ | 1.4KJ/€ |
| 2x GP210AAHCB-C4 | AA | yes |  2.4V-2.8V | €9.04 | 20.2KJ | 2.2KJ/€ |
| 2x Varta V4003 | AAA  | no | 3V | €1.56 |  13.0KJ | 8.3KJ/€ |
| 2x Varta V4006 | AA | no | 3V | €1.64 | 28.1KJ | 17.1KJ/€ |
| CR-2032/BN | 2032 | no | 3V | €0.92 | 2.4KJ | 2.6KJ/€ |

#Processor
The RN4020 can execute scripts so for some applications additional intelligence is not really needed.  The RN4020 however can not wake itself from sleep.
##Requirements
* Number of pins: 7 for LF wake up receiver, 6 for bluetooth module, 2 for power, 1 for reset

##Options
Let's limit the options to microcontrollers that I'm familiar with.
* Atmel AVR family: Arduino compatible, many libraries on the internet, simple to program
 * ATTiny85: not enough pins
 * ATmega328P: probably over specced, but it's a widely used part (on Arduino etc.)
* ST STL32M0 family: easy to debug, cheap development kit, complex, package (0.5mm pitch) hard to solder on low quality PCB, big package.

##Choice
ATmega328P:
* [Adafruit Pro Trinket 3V3](https://www.adafruit.com/products/2010)

###Needed memory
* symmetric secret key (256bit = 16bytes)
* private keyring: contains private key of the remote (192bit = 24bytes)
* public keyring: 
	* CA's public key, write protected (=2*24bytes)
	* 1 certificate per verified remotey, signed by CA = 105bytes
		* unique serial number (72bit = 9bytes)
		* public key of the remote (2*24bytes)
		* signature (signs all of the forementioned using the private key of CA)=2*24bytes
