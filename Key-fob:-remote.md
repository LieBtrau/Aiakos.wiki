The remote is the device that allows owners to gain access to their property.  The device functions as a battery-operated wireless key.  Every key is unique, but multiple keys can be assigned to a single property.
The remote has a number of security features to prevent unauthorized access to the property:

* Every transmitted message should be unique.  This prevents replay-attacks.
* When a transmitted message is known, it should be virtually impossible to predict the next transmitted message.
* The serial number of the device is unique and write protected.  This prevents attackers from making copies of keys by reprogramming other remote devices.
###Functionality
* Sleep until a key is pressed
* Start the authentication algorithm to establish the symmetric secret key
* Send the command to the controller to operate the garage door
	* get serial number from ATECC108A
	* get counter value from Arduino EEPROM
	* add command byte to message
	* calculate MAC using ATECC108A

###Needed memory
* symmetric secret key (256bit = 16bytes)
* private keyring: contains private key of the remote (192bit = 24bytes)
* public keyring: 
	* CA's public key, write protected (=2*24bytes)
	* 1 certificate per verified remotey, signed by CA = 105bytes
		* unique serial number (72bit = 9bytes)
		* public key of the remote (2*24bytes)
		* signature (signs all of the forementioned using the private key of CA)=2*24bytes
