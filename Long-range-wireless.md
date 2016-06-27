For remote communication between the garage door and the key fob, a solution has been chosen using wireless modules in the ISM-band.
Modules in three different ISM bands have been investigated:
* [2.4GHz Modules](2.4GHz Modules)
* [868MHz Modules](868MHz Modules)
* [434MHz Modules](434MHz Modules)

Well I guess some of these modules have enough range.  If it isn't enough for you, you could use LoRa-modules instead.  They're not too expensive and will give you plenty (>1km?) of range.

There are also Arduino compatible devices that can be equipped with a wireless module:
* [Moteino](http://lowpowerlab.com/moteino/#specs)
  * Can be equipped with HopeRF RFM95 & RFM96 (LoRa), RFM69W, RFM69HW
  * Lots of programming examples for Arduino (supported by RadioHead library)
* [Miniwireless](http://www.anarduino.com/miniwireless/)
  * Comparable to Moteino
* [panStamp AVR](http://www.panstamp.com/products/wirelessarduino)
  * Uses TI CC1101 RF interface
  * 868/915MHz only
