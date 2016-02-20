##2.4GHz Modules
###Bluetooth Low Energy
* [Bluetooth modules](Bluetooth module)
* RN4020
 * UART interface possible through a Microchip proprietary protocol
 * +7dBm output, -92.5dBm sensitivity
 * [RN4020 Characteristics](RN4020 Characteristics)
 * [PebbleBee RN4020 Communication](PebbleBee RN4020 Communication)

###NRF24L01+
Probably created by: [Seeedstudio](http://www.seeedstudio.com/depot/s/nRF24L01%252B%2520Module.html?search_in_description=0) and copied by [iteadstudio](http://imall.iteadstudio.com/im120606002.html)
* Chinese module from Banggood has the SI24R1 chip.  Is this NRF24L01 or NRF24L01+? Appears to be NRF24L01+ because it works also on 250Kbps.
* It seems that seeedstudio brought out an improved version with a 3V3-regulator on board.  Probably there had been some
complaints about power integrity for this module.
I added a 100nF and a 10uF elco on the supply pins of the module.
* The range is disappointing.  2m outside of my closed garage door the reception is gone.  Inside in the house, the reception is ok downstairs, but on the first floor, when I move away from the stairs, reception is gone quickly.
* Only use this module for wireless remotes: TV-remote, wireless mouse, wireless keyboard, ...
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
* Integrated antenna, conforms to ETSI standard.
* 3V3 only
* RS: €6.88, Farnell: €7.63, Mouser: €7.92, Digikey: €7.95
* 915MHz band version of this module: MRF89XAM9A-I/RM (Farnell: €7.63)
* Output: +12.5dBm, input: -107dBm (OOK, 2kbps)
* Dimensions: 28 x 18 mm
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

###ST SPSGRF-868
* available at Mouser: €9.88
* TX +11.6dBm, RX -118dBm
* FCC, IC, and CE certified solution
* 11.5 x 13.5mm

###ST SP1ML-868
* available at Digikey: €16.04
* +11.6dBm TX, sensitivity ?
* FCC, IC, CE certified
* 14 x 13.4mm
* Actually a SPSGRF-868 with integrated STM32L1 MCU, also has UART interface

###SiLabs EZRadioPRO SI4463 modules
* available at [AliXpress](http://www.aliexpress.com/item/1pcs-SI4463-Wireless-Module-868MHZ-NRF905-SI443238-CC11101/32339645840.html?spm=2114.01020208.3.28.A4qSLy&ws_ab_test=201407_2,201444_6,201409_3)
* 14x17.5mm
* +20dBm TX, -133dBm RX
* Helical coil antenna easily detuned by nearby metal objects.

###HOPERF RFM69HW-868-S2
* Available at Digikey: €10.34
* 3V3 operation
* sensitivity: -120dBm, Max TX output: 20dBm
* also available in 433MHz & 915MHz version
* [RS: €8.3](http://benl.rs-online.com/web/p/telemetry-modules/7931992/)
* Probably compatible with SX1231 (currently in Hoermann remote)
* no integrated antenna, no ETSI compliance
* 19.7 x 16mm

###TRM-868-EUR
* sensitivity: -102dBm, Max TX output: +13dBm
* Available at Mouser.be: €28,20 (expensive!)
* The module with professional 868MHz antenna hung upside down in garage (antenna vertical).
* The module in the street has a 82mm wire soldered to it.
* The range is satisfying with the factory default settings.
* Tests have been done with the low power mode (also +13dBm) to see what's the influence on the range.  Effect is considerable.
* The range is comparable to that of the original remote of the door.  In the datasheet it's not clear what's difference in 
current consumption between DTS & LP-mode.
* no integrated antenna, no ETSI compliance

#Microcontroller modules
* [Moteino](http://lowpowerlab.com/moteino/#specs)
* [Miniwireless](http://www.anarduino.com/miniwireless/)
* [Arduino Mini](http://arduino.cc/en/Main/ArduinoBoardMini)
	* Arduino Pro Mini has a smaller footprint, but a less performant MCU.  Maybe make one myself keeping best of both worlds.
	* No wireless module included.
* [panStamp AVR](http://www.panstamp.com/products/wirelessarduino)
