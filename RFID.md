## General
The key of my bike has an attached EM4100-compatible RFID-tag.
## Hardware
The RDM630 doesn't work on 3V3, 5V is absolutely needed.
## Firmware
Checking validity of RFID: store hashed version of key value in secure EEPROM.  Upon detecting key, calculate hash of the read key
and compare with the hashed version in the EEPROM
## Links
* [Buy link](http://www.banggood.com/125KHz-EM4100-RFID-Card-Read-Module-RDM630-UART-Compatible-Arduino-p-921141.html)
* [Datasheet](http://seeedstudio.com/depot/datasheet/RDM630-Spec..pdf)
* [Source code](http://marioboehmer.blogspot.be/2011/01/rfid-with-arduino.html)