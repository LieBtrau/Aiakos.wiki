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


#Miscellaneous
* [AVR protecting the internal code R+W protect](http://electronics.stackexchange.com/questions/106041/avrdude-set-lock-bits-to-avoid-reading-flash-through-spi-atmega328p).  Well, this is open source, so no much use trying to protect the firmware.  For storing keys in program area, this can be useful however.  To store keys more securely, use the ATECC108(A).