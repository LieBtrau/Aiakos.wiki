# Pictures
## Inside
The PCB is half-Euro card format: 80x100mm.  That is the maximum that the free version of Eagle will allow you to make.

<a href="https://github.com/LieBtrau/Aiakos/raw/master/Documentation/Pictures/20170501_215207.jpg">
  <img src="https://github.com/LieBtrau/Aiakos/blob/master/Documentation/Pictures/20170501_215207.jpg" alt="Internal PCB: top" width="250">
</a>
<a href="https://github.com/LieBtrau/Aiakos/raw/master/Documentation/Pictures/20170501_215125.jpg">
  <img src="https://github.com/LieBtrau/Aiakos/blob/master/Documentation/Pictures/20170501_215125.jpg" alt="Internal PCB: bottom" width="250">
</a>

## Outside
A salvaged box for mounting a full Euro card is used to hold the PCB.  A front panel, salvaged from a 19" rack power supply, has now a hole for the antenna and one for the stereo jack.

<a href="https://github.com/LieBtrau/Aiakos/raw/master/Documentation/Pictures/20170501_215628.jpg">
  <img src="https://github.com/LieBtrau/Aiakos/blob/master/Documentation/Pictures/20170501_215628.jpg" alt="Internal PCB: bottom" height="250">
</a>
<a href="https://github.com/LieBtrau/Aiakos/raw/master/Documentation/Pictures/20170501_215646.jpg">
  <img src="https://github.com/LieBtrau/Aiakos/blob/master/Documentation/Pictures/20170501_215646.jpg" alt="Internal PCB: bottom" height="250">
</a>
<a href="https://github.com/LieBtrau/Aiakos/raw/master/Documentation/Pictures/20170501_215820.jpg">
  <img src="https://github.com/LieBtrau/Aiakos/blob/master/Documentation/Pictures/20170501_215820.jpg" alt="Internal PCB: bottom" height="250">
</a>


# Main application

The unique master device is the root of the security system.  If this device has been compromised, then all other devices will be compromised  too.  So it must be kept safely.  It will be mounted on top of the motor that controls the garage door.

### Generating public/private keypair
The master uses a true random number generator to generate its unique public/private keypair.  Using a truly random number generator instead of a pseudo one will make it harder for attackers to guess private keys of the devices.  The master writes this public/private keypair to its EEPROM.

## Garage Controller
### Functionality
* Always waiting for incoming data
* Command mode
	* Ignore learn mode messages
	* Verify MAC of incoming message
		* Find serial number of the remote in the local list of remotes
		* Get the symmetric secret key belonging to that remote
		* Check validity of the message by checking the MAC
		* Execute the command requested by the remote
* Learn mode
	* User puts device in learn mode
	* Ignore command mode messages
	* Erase the list of known remotes
	* Authenticate remotes and establish a symmetric secret key with them
	* Add authenticated remotes to the garage controller
	* Update counter of valid keys in EEPROM
	* Leave learn mode by user action or after timeout

### Needed memory
* number of known transmitters
* array with transmitter info
	* serial number of transmitter (72bit = 9bytes)
	* symmetric secret key associated with that transmitter (256bit = 32bytes)
* private keyring: contains private key of the controller
* public keyring: 
	* public key of the garage controller

# Hardware
## Stereo jack cable assembly
* Stereo jack connector: CUI Inc. SJ5-43502PM
* Wire to board socket: JST XHP-4

| JST XHP-4 | Cable | Stereo jack |
|-----------|-------|-------------|
| 1         | Sleeve| 4           |
| 2         | Ring2 | 3           |
| 3         | Ring1 | 2           |
| 4         | Tip   | 1           |

## R0
* [Schematic](https://drive.google.com/file/d/0B5_mAlpV8IjvNW9jMl9nUWJKeDg/view?usp=sharing)
* Assembly Drawings:
    * [Top](https://drive.google.com/open?id=0B5_mAlpV8IjvbTVLUlo2UnFjOGc)
    * [Bottom](https://drive.google.com/file/d/0B5_mAlpV8IjvMW5OaUZkOEpINkU/view?usp=sharing)
* PCB Films:
    * [Top](https://drive.google.com/open?id=0B5_mAlpV8IjvTnY0dG5kS2RBSFk)
    * [Bottom](https://drive.google.com/open?id=0B5_mAlpV8IjvbkhvUFpsU1Uwem8)
* [Drill plan](https://drive.google.com/open?id=0B5_mAlpV8IjvT1ZCcUFLQ0UySms)
* [BoM](https://drive.google.com/open?id=0B5_mAlpV8IjvNzdFdVNRRG1xdEk)

### Current consumption
#### Before optimization
24V * 35.2mA = 845mW
* After DCDC-converter: 8.95V * 72.4mA = 648mW  
Efficiency DCDC-converter = 77%  
This corresponds to efficiency values from the datasheet.   There's not much to win here.  

#### Trying to reduce power consumption without changing run mode of the SAM3X
* Throttling down from 84MHz to 21MHz in run mode : 8.95V * 47.9mA = 428mW
* Turning of 13 peripherals: 8.95V * 44.7mA = 400mW
* Throttling down to 2.6MHz yielded a current of 31.5mA.  It's too slow for this application.
* Throttling up to 10.5MHz: 8.95V * 37.8mA = 338mW
* Keeping IC6 in reset by adding a jumper on pins 5-6 of ICSP1: 8.95V * 34.9mA = 312mW
* Power LED off : 8.95 * 33.9mA = 303mW

#### Using low power modes
* Using wait mode: Current consumption is still 29mA on 8.95V, which is 260mA.  Disappointing...
* Using backup mode: 14.5mA on 8.95V = 130mW.  Current consumption is acceptable, but when exiting the backup mode, the SAM3X performs a reset.

Measuring current on LoRa module: 11.1mA on 3.3V = 36mW

#### Final solution
In the setup function, the clock of the unused peripherals is disabled.  During pairing mode, the MCU runs at a full 84MHz, so that intensive asymmetric key operations are executed fast.  During normal operation, when the MCU is waiting for a wireless request to come in, the MCU is throttled down to 2.6MHz.  When a message comes in, the MCU speed is brought up to 84MHz to process the command.  Afterwards the MCU frequency is restored to 2.6MHz.
Power consumption in idle mode 12.48mA on 24V, which equals 300mW.  On yearly basis, this will consume 9.45MJ, or 2.63kWh.  Assuming a cost of €0.019/kWh, this will cost about €0.05/year.