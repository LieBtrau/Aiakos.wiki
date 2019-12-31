## Introduction
The key fob needs to be securely paired to the garage controller.  The Hörmann remote has this problem tackled by limiting the transmit signal strength of the key fob.  However it's still vulnerable to eavesdropping during the pairing phase.  
It's more secure to use a proper key agreement protocol such as ECDH.   It allows to setup a shared secret key between the key fob and the garage door controller in a secure way.  So even when someone's eavesdropping during the linking phase, it's nearly impossible to find out the shared secret.
The ECDH algorithm is vulnerable to man-in-the-middle attacks, because it's not authenticated.  

A standard way to authenticate devices at this phase is to use out of band signalling.  The Bluetooth Consortium found three ways for authenticating a device to a central: 
* passkey entry
* numerical comparison
* out-of-band signalling  

The first two require a display and/or a keyboard.  These are not available on the key fob.  This leaves us the out-of-band signalling.  Many ways are possible for this:
* NFC : Emerging technology, simply swipe the key fob along the garage door controller.  Many smartphones are now also equipped with NFC.  So for future feature addon, the smartphone could be used as key fob, authenticating it through the NFC interface.  The NFC-reader is quite expensive and takes up a lot of space.  Using it only for device pairing is a waste of resources.
* Wired UART connection: simple implementation, but requires a connector (water ingress in the key fob), and a cable.  So it's quite cumbersome for the customer, but it doesn't take much effort to program.
* IR: The customer has to align the key fob and the garage door controller (which will be built in the Hörmann unit). 
An alternative is to use the "talking to strangers" approach.  The public keys could be exchanged using OOB, prior to authentication.  If the public keys are too long, a hash of the public key can be sent.

# Key Agreement Protocols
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

## Bluetooth Key Agreement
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

## Preprogrammed Shared Secret Key

This will be used.  The ATMEGA328 simply has too limited RAM resources to fit all the needed functionality.  It was either using another processor and start from scratch, or cutting away some of the functionalities.

The [AVR411 application note from Atmel](http://www.atmel.com/Images/Atmel-2600-AVR411-Secure-Rolling-Code-Algorithm-for-Wireless-Link_Application-Note.pdf) uses this form.  The application note uses symmetric keys for establishing the local secret key.  In this implementation asymmetric keys will be used to establish the local secret key.
In the AVR411, setting up the local secret key goes out from the assumption that both devices already share a secret key.
How to get that shared secret key in these devices?  If we give all devices the same factory default shared secret key, then the compromise of one device will compromise all the others as well.  This is what's called "low resiliency".
The shared secret key is only used in setting up the local secret key between two distinct devices.  The Hoermann implementation circumvents this weakness by limiting the radiated power of the remote when setting up the local secret key.  
The AVR411 application note uses rolling code to prevent replay attacks, but the code scheme is still vulnerable to [jam-and-replay attacks](http://spencerwhyte.blogspot.be/2014/03/delay-attack-jam-intercept-and-replay.html) or [Hackaday](https://hackaday.com/2016/03/06/rf-hacking-how-to-bypass-rolling-codes/).  In our implementation, the authenticated key agreement scheme explained below will be used to avoid this vulnerability.  The drawback is that the remote as well as the garage door controllers need to be transponder devices (i.e. capable of receiving and transmitting).  More messages will be sent, which will increase current consumption (especially important for the remote).

## Authenticated key agreement protocol
This describes an elegant way of setting up a shared secret key between two parties, with the help of a third party, the certification authority.  This requires the use of certificates, which generates extra overhead.  Especially the key fob is quite resource constrained.

### Based on symmetric keys
Used terms:
* A : identity of party A
* B : identity of party B
* Na : nonce generated by A
* Nb : nonce generated by B
* MACab : message authentication code created with key that is shared with A & B
* MACs : message authentication code created with session key
* MACa1 : message authentication code created with part a1 of secret that is shared with A & B
* MACa2 : message authentication code created with part a2 of secret that is shared with A & B
* Eab : encryption with key that is shared with A & B

#### Aiakos (authenticated text exchange in this project)
    A <- B : B
    A -> B : Na
    A <- B : Nb | PAYLOAD | MACab( Na | PAYLOAD | Nb | B )
    Optional : A -> B : MACab(Na | Nb)

The garage controller is party A.  Party B is the key fob.  B sends its ID to A to start the authentication.  When A receives that ID, it can start look in its database for the key that it shares with B.  In the mean time A sends a fresh random nonce Na to B.
B answers with some payload and a MAC.  In this way, the key fob needs to authenticate before the garage controller needs to send any cryptographic information.  When A receives the MAC, it checks the validity and will then accept the payload.  At this instant the key fob is authenticated to the garage controller.
If two-way authentication is needed, then the garage controller needs to reply to the third message with a MAC of Na and Nb.

#### MAP1 (authentication protocol)
    A -> B : A,Na
    A <- B : Nb,MACs(B,A,Na,Nb)
    A -> B : MACs(A,Nb)
    Session key Ks = MACab(Na,Nb)
   [A Minimal Protocol for Authenticated Key Distribution in Wireless Sensor Networks](http://www98.griffith.edu.au/dspace/bitstream/handle/10072/11508/41316.pdf;sequence=1)
#### MAP2 (authenticated text exchange)
    A -> B : Na,text1
    A <- B : text2,MACab(B,A,Na,text1,Nb,text2)
    A -> B : text3,MACab(A,Nb,text3)
#### AKEP1 (authenticated key exchange)
    A -> B : Na
    A <- B : B,A,Na,Nb,MACa1(B,A,Na,Nb)   
    A -> B : A,Nb,MACa1(A,Nb)
    Session key = MACa2(Nb)
    where a1,a2 is shared secret    
[Entity Authentication and Key Distribution](http://cseweb.ucsd.edu/~mihir/papers/eakd.pdf)
[Handbook of applied cryptography](http://cacr.uwaterloo.ca/hac/about/chap12.pdf)
#### 2PAKDP (authenticated key exchange)
    A -> B : Na
    A <- B : MACab(Na,Nb,B),Eab(MACab) ^ Nb
    A -> B : MACab(Na,Nb)
    where Nb is session key  
[Scalability and Flexibility in authentication services: The Kryptoknight Approach](http://isi.edu/div7/publication_files/scalability_and_flex.pdf)
### Based on asymmetric keys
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