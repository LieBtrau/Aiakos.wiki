# RFM69W-433-S2
HopeRF has some modules with comparable specs.  Their roadmap is quite complicated.  More info can be found on this [forum](http://forum.anarduino.com/posts/list/5.page) or on the [Moteino website](http://lowpowerlab.com/moteino/#transceivers).
* TX: +13dBm
* RX: -120dBm @ 1kbps
* SPI interface
* 19.7 x 16 x 2mm
* [RS-online: €7.70](http://benl.rs-online.com/web/p/telemetry-modules/7931995/)

For longer range, [LoRa modules](http://www.aliexpress.com/item/2-pcs-LOra-Spreading-High-Sensitivity-XL1276-D01-Wireless-Module-SX1278-SX1276-Wireless-Transceiver-Module/32322666735.html?spm=2114.01010208.3.23.j1DTui&ws_ab_test=searchweb201556_6,searchweb201602_5_10017_10005_10006_10034_10021_507_10022_508_10020_10018_10019,searchweb201603_6&btsid=5b00769e-ad09-4844-a90f-325f65dd11f0) can be used.  For this garage door application, I doubt that such a long range is really useful.  In case they are used, it would be useful to limit the output power.  You don't want to open your garage when you can't see it yet.  
I've tested these modules now and the result is quite impressive.  The XL1276-D01s have at least twice the range of the TRM-868-EUR, which was already had a good range.  The test was done in an urban area.  One module hanging from the ceiling of my garage with the garage door closed.  All the other modules lost connection when moving the other module behind a neighbouring house.

For firmware implementation of these HopeRF & Semtech modules, the excellent [RadioHead library](http://www.airspayce.com/mikem/arduino/RadioHead/) can be used.