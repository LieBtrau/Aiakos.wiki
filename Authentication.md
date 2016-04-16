Two protocols will be described here: 
* Key agreement protocol : which deals with new key fobs being registered to the system.
* Authenticated requests : handling requests of key fobs that have been previously registered to the system.

# Key Agreement
## Introduction
A secure way is needed to link a key fob to the garage controller.  The Hörmann remote has this problem tackled by limiting the transmit signal strength of the key fob.  However it's still vulnerable to eavesdropping during the linking phase.  Bluetooth found three ways for authenticating the key fob to the garage controller: passkey entry, numerical comparison and out-of-band signalling.  The first two require a display and/or a keyboard.  These are not available on the key fob.  This leaves us the out-of-band signalling.  Many ways are possible for this:
* **NFC** : Emerging technology, simply swipe the key fob along the garage door controller.  Many smartphones are now also equipped with NFC.  So for future feature addon, the smartphone could be used as key fob, authenticating it through the NFC interface.
* Wired UART connection: simple implementation, but requires a connector (water ingress in the key fob), and a cable.  So it's quite cumbersome for the customer, but it doesn't take much effort to program.
* IrDA: The customer has to align the key fob and the garage door controller (which will be built in the Hörmann unit).  No implementation found on Arduino.

Using out-of-band signalling such as NFC doesn't prevent eavesdropping, so an extra layer of security is needed.  This will be done using cryptographic operations.  The ECDH algorithm allows to setup a shared secret key between the key fob and the garage door controller in a secure way.  So even when someone's eavesdropping during the linking phase, it's nearly impossible to find out the shared secret.
The ECDH algorithm is vulnerable to man-in-the-middle attacks, but the nature of NFC with the close proximity of the two communicating devices practically excludes such an attack.
 
## NFC-SEC-01
Description of how to setup up a common secret key using NFC between two parties that have not previously met.  There's no protection against MITM.
* [NFC-SEC Overview](http://ecma-international.org/activities/Communications/tc47-2008-089.pdf)
* [ECMA-385](http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-385.pdf)
 * Only the Shared Secret Service (SSE) will be set up.
 * The Secure Channel Service (SCH) with encrypted data transfers is not necessary in this application and will not be implemented.
* [ECMA-386](http://www.ecma-international.org/publications/files/ECMA-ST/ECMA-386.pdf)
 * Key agreement: Curve P-192 as specified in FIPS 186-4
  * Private key = 192bit = 24 bytes
  * Public key = 2 * 192bit = 48 bytes
  * For generating the nonces, a good random number generator is needed.  The ATSHA204A has one.  The ATECC508A also has one and it includes ECDH calculation.  This could off load the ECDH-task from the slow Arduino MCU.
 * Message Authentication Code (MAC) calculation needs NFCID3 of the target.  That is not supported in the
MiFare Classic or NT3H1101 tags.

## Alternative key agreement protocols that have been investigated but will not be used
### Bluetooth Key Agreement
Bluetooth uses ECDH to establish a shared secret key between two parties that have not met before.  As mentioned previously: ECDH doesn't provide authentication, hence it's vulnerable to man-in-the-middle attacks.  There are three ways to prevent such attacks: 
* using OOB (out of band signals)
* NC (numerical comparison) : requires display on keyfob
* Passkey entry (PE) : requires display on keyfob and keypad on garage controller

To go in further detail: using OOB, three EIR Datatypes are possible: Bluetooth local name, optional Simple Pairing Hash and optional Randomizer.
Bluetooth Core V4.0 §7.2.2 and following explain in detail how Bluetooth pairing with OOB works.  
The Bluetooth implementation of using NFC to establish a shared secret is quite complicated if you have to start from scratch like in this project.  So there has been opted for a simpler implementation.

* [NFCForum_AD_BTSSP_1_0](http://members.nfc-forum.org/resources/AppDocs/NFCForum_AD_BTSSP_1_0.pdf)
* [Implementation in RF430](http://www.ti.com/lit/an/sloa187/sloa187.pdf)
* [TI implementation](http://www.ti.com/lit/an/sloa169/sloa169.pdf)
* [Bluetooth core specification V4.0](https://www.bluetooth.org/docman/handlers/downloaddoc.ashx?doc_id=229737)

### Preprogrammed Shared Secret Key
The [AVR411 application note from Atmel](http://www.atmel.com/Images/Atmel-2600-AVR411-Secure-Rolling-Code-Algorithm-for-Wireless-Link_Application-Note.pdf) uses this form.  The application note uses symmetric keys for establishing the local secret key.  In this implementation asymmetric keys will be used to establish the local secret key.
In the AVR411, setting up the local secret key goes out from the assumption that both devices already share a secret key.
How to get that shared secret key in these devices?  If we give all devices the same factory default shared secret key, then the compromise of one device will compromise all the others as well.  This is what's called "low resiliency".
The shared secret key is only used in setting up the local secret key between two distinct devices.  The Hoermann implementation circumvents this weakness by limiting the radiated power of the remote when setting up the local secret key.  
The AVR411 application note uses rolling code to prevent replay attacks, but the code scheme is still vulnerable to [jam-and-replay attacks](http://spencerwhyte.blogspot.be/2014/03/delay-attack-jam-intercept-and-replay.html).  In our implementation, the authenticated key agreement scheme explained below will be used to avoid this vulnerability.  The drawback is that the remote as well as the garage door controllers need to be transponder devices (i.e. capable of receiving and transmitting).  More messages will be sent, which will increase current consumption (especially important for the remote).

### Authenticated key agreement protocol
This describes an elegant way of setting up a shared secret key between two parties, with the help of a third party, the certification authority.  This requires the use of certificates, which generates extra overhead.  Especially the key fob is quite resource constrained.

#### Parties & Objects
3 Parties:
* Alice (remote)
* Bob (door)
* CA (Certification authority)

Setting up a session key between Alice & Bob (Computer Networks, §8.7.5):
* Ea, Eb = public key or encryption function of that key with A's or B's public key respectively
* Ra, Rb = nonce (=big random number) generated by A or B respectively
* Ks = shared session key
* cert(x) = certificate of subject x

***
	A -> B : cert(B)?    

A wants to get Eb

	A <- B : cert(B)    

A checks with the CA's public key if cert(B) is valid  
A generates a nonce Ra  
A encrypts its identity and the nonce using the public key of B.  

	A -> B : Eb(A,Ra), cert(A)    

B decrypts Eb(A,Ra) with its private key.  
B checks with the CA's public key if cert(A) is valid.  
If it is, then B generates a message for A that includes the nonce of Ra, a nonce generated by B: Rb and
a truly randomly generated secret symmetric key: Ks.  All of this will be encrypted with A's public key.  

	A <- B : Ea(Ra,Rb,Ks)    

A decrypts with its private key.
A checks if Ra is the same.
A encrypts Rb with the secret symmetric key.

	A -> B : Ks(Rb)    

B knows now that A also got Ks

# Authenticated requests
Once the shared secret key is set up, requests from the key fob will be handled by using the Kryptoknight 2-PAP protocol.  More information on this can be found [here](http://isi.edu/div7/publication_files/scalability_and_flex.pdf).

### Asymmetric key Algorithm implementation in firmware on AVR microcontrollers.
* *[NanoEcc](https://github.com/iSECPartners/nano-ecc)*
 * Very simple implementation
 * Included Arduino example
 * base on Micro-ECC, but the NanoECC-generated keys are not compatible with Micro-ECC.
 * Generating ECC-keys offline (on computer, not on the target system): code added for that
 * secp256r1 Curve -> 10s for ECDSA sign or verify on Arduino Uno
 * secp192r1 Curve -> 4s for sign ECDSA, 4.6s for verify ECDSA on Arduino Uno
* [IETF Securing smart objects](http://tools.ietf.org/html/draft-aks-crypto-sensors-01#section-9)
* [AVR Cryptolib](https://trac.cryptolib.org/avr-crypto-lib/browser) Documentation is lacking
* [TinyECC for TinyOS](http://discovery.csc.ncsu.edu/software/TinyECC/)
* [µNaCl](http://munacl.cryptojedi.org/atmega.shtml)
 * High level API (hides all of the crypto math)
 * Lacks a good RNG.
* Hardware random number generator (needed to generate symmetric secret keys)
 * The ATSHA204 has a built in hardware random number generator.
 * [Hardware random number generation on AVR](https://code.google.com/p/avr-hardware-random-number-generation/)
 * [Arduino RNG](https://gitorious.org/benediktkr/ardrand/source/db826463ec1bc96e5d073d2957fac1bc137d5b02:)
 * [Quality of RNG on Arduino](http://www.academia.edu/1161820/Ardrand_The_Arduino_as_a_Hardware_Random-Number_Generator)  

* [Relic toolkit](https://github.com/relic-toolkit/relic)
 * Better documentation
 * Build Instructions Relic Toolkit

        >sudo apt-get install gcc-avr avr-libc    
	unzip relic-master.zip to folder relic-master    
	mkdir -p relic-build/    
	cd relic-build    
	../relic-master/preset/avr-ecc-80k.sh ../relic-master/    
	make    
	make doc    
	sudo make install    
