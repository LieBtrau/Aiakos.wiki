# Communication setup: problem solving
* Make hardware setup as on [PebbleBee RN4020 communication](PebbleBee RN4020 communication)
* Check if pin 12 is high, this indicates that the module is active
* remove and reconnect the pull-up on pin 7, you should see a lot of CMD END sequences on the UART output  
* When using the Arduino Due as USB to UART converter, then only connect the Arduino Due TX to the RN4020 after opening the serial port.  There's some pulse on that line after reset that makes the RN4020 command interpreter hang.

# Current consumption
* Using firmware version 1.20

| Operating state  | Current consumption at 3.3V | Current consumption at 1.8V
|---|---|---|
| idle (no RF command or connection)  |  2.26mA |  |
| after executing "O" command (enter dormant state), SW-pin high  | 3.3uA  |  |
| after disconnecting SW-pin (needs a 10k pull down)  |  1.1uA |  |

Current drops almost accordingly to dropping the voltage to 1.8V.  This won't be tested for now, because the RN4020 won't be powered on 1.8V because:
* batteries with a clamp voltage in the range of 1.8V are uncommon
* the LF-wake up circuitry needs at least 3V, adding a step-down for the RN4020 and/or MCU will not be very efficient.

# Firmware version
The modules are delivered with firmware version 1.10.  They need to be updated to make them fully functional.
This can be done:
* before assembling the RN4020 on the PCB, using some fixture
* after PCB assembly, test points are needed, MCU-pins of key fob must be in HiZ state.

The RN4020 is default working at 115200 baud, before trying to upgrade, make sure flow control is on and verify that it's working properly.
Upgrading can be done by easily by [sending binary files using minicom](http://www.dannysung.com/wmain/linux/tips/sending-binary-files-via-minicom/).

#Setting up MLDP communication
    Central: SR,1A000000  
    Central: R,1  
    Peripheral: SR,12000800
    Peripheral: R,1  
    Peripheral: A
    Central: F
    Central: X
    Central: E,0,xxxxxxxxxxxx
    Central: I
    Peripheral: I

To switch back to CMD mode, toggle pin 8 high and then low again.

#Communication range
* Setting TX-power to minimum still gives a range of about 3m line of sight.

#Deep sleep vs. Dormant
* Deep sleep
 * UART communication at 2400bps still possible
 * Controlled by WAKE_SW (needs a 10k pull down)
 * Advertising continues
 * RAM contents saved
* Dormant
 * No communication possible, consumes least power
 * Controlled by WAKE_HW
 * How long does it take to go to active mode?
* [RN4020 power states](http://microchip.wikidot.com/ble:rn4020-power-states)

#Module to module communication
* Module 1
```
    SF,1
    SS,C0000000   
    SR,82000000   
    R,1
``` 
* Module 2
```
    SF,1   
    SS,30000000   
    SR,22000000   
    R,1   
```