#Radio transmitter module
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
Although the RN4020 is a low power module, it still consumes 2.3mA at 3.3V in central role when no connection is present.  That's too much too make it live for a year on a button cell.  The use of sleep modes is needed.  The module should only be awake when communication is needed.  Either we use external intelligence to wake it up at predefined intervals -> polling mode.  In this case there would still be a lot of intervals when waking up was not needed.  Interrupt mode is a better option, but requires extra hardware.  The detection of an LF-field could wake up the module.
* [LF section](LF section): Describes the low frequency functionality to wake up the mobile unit.
