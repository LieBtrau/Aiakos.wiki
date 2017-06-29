# Properties
ProTrinket has several advantages with respect to Arduino Pro Mini, Arduino Micro and Arduino Nano:  
1. 3V & 5V version  
2. USB connection for easy programming (No debug functionality :-( )  
3. Small  
4. One side PBA, so can be soldered onto a baseboard  
5. Same ATMEGA328P as on Arduino Uno  
6. < $10  
It also has some drawbacks:  
1. It works on 12MHz, not 16MHz.  
2. Serial communication on 115200baud doesn't work reliable (with the RN4020)  
3. It can take several reset pushes to get into the USB-bootloader mode.  Adafruit suggests a bootloader upgrade.  It works better to reset the board by touching the reset pin with a wire connected that is connected to GND on the other end.

# Pinout
[Adafruit website](https://learn.adafruit.com/introducing-pro-trinket/pinouts)  
![Pinout of the ProTrinket 3V](https://cdn-learn.adafruit.com/assets/assets/000/025/646/medium640/adafruit_products_pro5.png?1432753967)

# Command line
## Building code
> arduino --verify --board adafruit:avr:protrinket3 --pref target_package=adafruit --pref build.path=$HOME/build --pref target_platform=avr --pref board=protrinket3 $HOME/git/Aiakos-bike/Aiakos-bike.ino --verbose

## Uploading code using USB-connection and Arduino toolchain
USB Connection can only be used for programming, not for serial debug output.  
Don't forget to push the reset button before programming.  
Example:  
> arduino --upload --board adafruit:avr:protrinket3 --pref target_package=adafruit --pref build.path=/home/ctack/build --pref target_platform=avr --pref board=protrinket3 /home/ctack/git/arduino-as3933/examples/test1/test1.ino --pref programmer=arduino:usbtinyisp --verbose

Capture the avrdude command line and use it as the "run" configuration in QtCreator.  This avoids the annoying "recompile" when executing the "arduino --upload" command.  
Example:  
> avrdude -C/home/ctack/Downloads/arduino-1.6.9/hardware/tools/avr/etc/avrdude.conf -v -patmega328p -cusbtiny -Uflash:w:/home/ctack/build/test1.ino.hex:i 

## Uploading code using FTDI-connection and Arduino toolchain
Example:  
> arduino --upload --board adafruit:avr:protrinket3ftdi --pref target_package=adafruit --pref build.path=/home/ctack/build --pref target_platform=avr --pref board=protrinket3ftdi  /home/ctack/git/Aiakos/Nucleo/Nucleo.ino --port /dev/ttyUSB0 --verbose

Capture the avrdude command line and use it as the "run" configuration in QtCreator.  This avoids the annoying "recompile" when executing the "arduino --upload" command.  
Example:  
> avrdude -C/home/ctack/Downloads/arduino-1.6.9/hardware/tools/avr/etc/avrdude.conf -v -patmega328p -carduino -P/dev/ttyUSB1 -b115200 -D -Uflash:w:/home/ctack/build/Nucleo.ino.hex:i 

# Library compatibility
## SoftwareSerial
Works at 115200baud.  Remember that data can not be sent and received at the same time.  So making a loopback connection from RX to TX in order to test communication will not work.