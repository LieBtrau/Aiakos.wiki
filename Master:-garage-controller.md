#Main application
##Master
The unique master device is the root of the security system.  If this device has been compromised, then all other devices will be compromised  too.  So it must be kept safely.  It should also have some kind of access control such as a password or fingerprint scanner.
###Generating public/private keypair
The master uses a true random number generator to generate a unique public/private keypair for every device.  Using a truly random number generator instead of a normal one will prevent attackers from guessing private keys of the devices.  The master writes this public/private keypair to the (preferably OTP) memory of the device.
###Generating device signature
The master will read the unique (preferably read-only) serial number from the device.  This serial number and the public key of the device will be hashed, then signed with the private key of the master.
The master then writes the signature and its own public key to (preferably OTP) memory of the device.
###Conclusion
All the devices contain the following before being released to customers:

* a unique serial number
* a unique public/private keypair
* a signature signing the above mentioned data
* the public key of the master

##Garage Controller
###Functionality
* Always waiting for incoming data
* Command mode
	* Ignore learn mode messages
	* Verify MAC of incoming message
		* Find serial number of the remote in the local list of remotes
		* Get the symmetric secret key belonging to that remote
		* Check in rolling window if message counter is accepted
		* Check validity of the message by checking the MAC
		* Update the list with the message counter for that remote
		* Execute the command requested by the remote
* Learn mode
	* User puts device in learn mode
	* Ignore command mode messages
	* Erase the list of known remotes
	* Authenticate remotes and establish a symmetric secret key with them
	* Add authenticated remotes to the garage controller
	* Update counter of valid keys in EEPROM
	* Leave learn mode by user action or after timeout

###Needed memory
* number of known transmitters
* array with transmitter info
	* serial number of transmitter (72bit = 9bytes)
	* symmetric secret key associated with that transmitter (256bit = 32bytes)
* private keyring: contains private key of the controller
* public keyring: 
	* CA's public key, write protected
	* certificate, signed by CA
		* unique serial number
		* public key of the garage controller
		* signature (signs all of the forementioned using the private key of CA)
* Info of remotes can be stored in a ["database"](http://playground.arduino.cc/Code/DatabaseLibrary).



#Wireless
##2.4GHz Modules
###NRF24L01+
Probably created by: [Seeedstudio](http://www.seeedstudio.com/depot/s/nRF24L01%252B%2520Module.html?search_in_description=0) and copied by [iteadstudio](http://imall.iteadstudio.com/im120606002.html)
* Chinese module from Banggood has the SI24R1 chip.  Is this NRF24L01 or NRF24L01+? Appears to be NRF24L01+ because it works also on 250Kbps.
* It seems that seeedstudio brought out an improved version with a 3V3-regulator on board.  Probably there had been some
complaints about power integrity for this module.
I added a 100nF and a 10uF elco on the supply pins of the module.
* The range is disappointing.  2m outside of my closed garage door the reception is gone.  Inside in the house, the reception is ok downstairs, but on the first floor, when I move away from the stairs, reception is gone quickly.
* NRF24: 2.4G -> 2.525G in 127 steps of 1MHz
	* Channel 100: OK
	* Channel 127 doesn't work
* Libraries
	* [TMRh20 library](https://github.com/TMRh20/RF24)
	* [Stanleyseow library](https://github.com/stanleyseow/RF24)
	* [Airspayce library](http://www.airspayce.com/mikem/arduino/NRF24/)
* Pin connection: On Arduino Due & Uno: pin 8=CE=pin 3 of RF24-module, pin 10=CSN=pin 4 of RF24-module

Hmm...Maybe 2.4GHz modules are not ideal after all.  Let's try 868MHz modules.  That's what Hoermann uses also.

###XBeePro 
* +10dBm output, -100dBm input
* Range is about 25m from indoors in the garage to the outdoor unit.

###MRF24J40MA 
* 2.4GHz, output 0dBm, input -95dBm, 400ft?
* Distributors
	* RS: €9.70
	* Farnell: €8.43, [Link](http://be.farnell.com/microchip/mrf24j40mat-i-rm/module-rf-module-2-4-ghz-ieee-802/dp/2315747) (at Farnell only available per 10pcs), [Link](http://be.farnell.com/microchip/mrf24j40ma-i-rm/rf-module-txrx-250kbps-pcb-ant/dp/1630202)
	* Mouser: €7.44

###MRF24J40MB
* 2.4GHz, output +20dBm, input -95dBm, 4000ft?
* [RS: €15](http://benl.rs-online.com/web/p/rf-transceivers/6811168/)

###RFM73-S
* Manufacturer: HopeRF
* 2.4GHz, output +3dBm, input -97dBm for 250KSPS, 70m? open air
* [RS: €3.00](http://benl.rs-online.com/web/p/telemetry-modules/7932002/)
* Libraries: 
	* [RadioHead](http://www.airspayce.com/mikem/arduino/RadioHead/index.html)
	* [Voti](http://www.voti.nl/rfm73/)
	* [Tindie](https://www.tindie.com/products/Heye/arduino-clone-with-24ghz-wireless/)

##868MHz Modules
###MRF89XAM8A-I/RM
* 3V3 only
* RS: €6.88, Farnell: €7.63, Mouser: €7.92, Digikey: €7.95
* 915MHz band version of this module: MRF89XAM9A-I/RM (Farnell: €7.63)
* Output: +12.5dBm, input: -107dBm (OOK, 2kbps)
* 1uA current consumption in sleep, 5ms to go from sleep to TX/RX
* More results on Google than HopeRF, but HopeRF has more links to libraries etc.  Maybe Microchip is more popular for professionals, 
while HopeRF modules are more used by hobbyists.
* Below is the only useful code that could be found on the internet.  It has to be rewritten from scratch due to the Microchip copyright notice.
	* [MRF89XA.c](https://github.com/x893/Microchip/blob/master/Microchip/Transceivers/MRF89XA/MRF89XA.c)
	* [MRF89XA headers](https://github.com/x893/Microchip/tree/master/Microchip/Include/Transceivers/MRF89XA)
	* [Simple application, incomplete code](http://www.microchip.com/wwwregister/default.aspx?ReturnURL=http://www.microchip.com/wwwproducts/Devices.aspx?dDocName=en548019&DownloadDocLink=4F47C92917033199A94C14F24CE299BEDE02EDEC72CBE8C75628CEB0B60C1E3D33CAAEF0AA36F5BF667ABD973B73FF3C74BEDEAD7796DAE57B1363E0D7E380A23B83645C2BBBD0A89BA619CCE50FC019DA40DBBADBE3284C49193F5E4A42BA6FDAFB7FBE16B33D31CACDB09654A8DA367F6181875D2A4FB54C8ECBFEFB32658905B86D7BD1D2DFBAF8EDF86E048E6FDA989786C157D1CBFD2D400C9BAF6AE725)
* Hardware
	* Convert the Arduino Uno to 3V3.  Warning: The Arduino 16MHz clock doesn't run stable on 3V3.  A possibility is to lower the clock to 8MHz.  Don't forget to update your makefile with this value too.
	* Reset line of the module must be HiZ, pull up to reset the module.
	* Range of this module is comparable with the original Hörmann remote

###HM-TRLR-S
* LoRa
* LoRa sensitivity: -139dBm, Max TX output: 20dBm
* Digikey: €57(!)
* 434MHz, 868MHz and 915MHz types
* no on-board antenna
* 3V3 operation only

###HOPERF RFM96 & RFM92 modules
* LoRa
* 

###HOPERF RFM69HW-868-S2
* 3V3 operation
* sensitivity: -120dBm, Max TX output: 20dBm
* also available in 433MHz & 915MHz version
* [RS: €8.3](http://benl.rs-online.com/web/p/telemetry-modules/7931992/)
* Probably compatible with SX1231 (currently in Hoermann remote)

###TRM-868-EUR
* sensitivity: -102dBm, Max TX output: +13dBm
* Available at Mouser.be: €28,20 (expensive!)
* The module with professional 868MHz antenna hung upside down in garage (antenna vertical).
* The module in the street has a 82mm wire soldered to it.
* The range is satisfying with the factory default settings.
* Tests have been done with the low power mode (also +13dBm) to see what's the influence on the range.  Effect is considerable.
* The range is comparable to that of the original remote of the door.  In the datasheet it's not clear what's difference in 
current consumption between DTS & LP-mode.

#Microcontroller modules
* [Moteino](http://lowpowerlab.com/moteino/#specs)
* [Miniwireless](http://www.anarduino.com/miniwireless/)
* [Arduino Mini](http://arduino.cc/en/Main/ArduinoBoardMini)
	* Arduino Pro Mini has a smaller footprint, but a less performant MCU.  Maybe make one myself keeping best of both worlds.
	* No wireless module included.
* [panStamp AVR](http://www.panstamp.com/products/wirelessarduino)

#Miscellaneous
* [AVR protecting the internal code R+W protect](http://electronics.stackexchange.com/questions/106041/avrdude-set-lock-bits-to-avoid-reading-flash-through-spi-atmega328p).  Well, this is open source, so no much use trying to protect the firmware.  For storing keys in program area, this can be useful however.  To store keys more securely, use the ATECC108(A).