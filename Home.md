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
Although the RN4020 is a low power module, it still consumes 1.5mA in receiving state.
* [LF section](LF section): Describes the low frequency functionality to wake up the mobile unit.
