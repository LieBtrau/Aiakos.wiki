# Issues
* **Question**: When there's a button mounted on my bike, everyone can push it when my bike is parked outside.  How do I prevent these non-authenticated requests?  
**Answer**: The bike only has an ability to wake up the key fob.  This wake up range is only about 1m.  When the key fob is out of range nothing happens.  
* **Question**: How to prevent that someone can open the garage door when he steals the bike and reverse engineers its circuitry?  
**Answer**: Same answer as previous question.  The bike only has wake up functionality. It doesn't contain security sensitive info such as an access key.  It has no way of direct communication to the garage controller.  
* **Question**: How to prevent that someone can pair a foreign transmitter to the receiver in the garage and make the receiver think that it's a legitimate device?  
**Answer**: Pairing can only be done through means of physical access to the garage controller.
 * The garage controller must be put in learning mode to pair the key fobs.  This learning mode is enabled by pushing a key on the garage controller.  In learning mode, all long range wireless communication is disabled.  
 * Pairing key fobs to the garage controller is done by means of NFC.  The garage controller and the key fob set up a shared secret key without ever having to send unencrypted key information to each other.  More info can be found on [Authentication](Authentication).  
* **Question**: How to prevent that someone captures the RF-signal and launches a replay-attack?
**Answer**: Replay attacks will be circumvented by using a challenge/response principle.  The protocol used is known as Kryptoknight 2-PAP.  The garage controller sends a challenge to the key fob.  The key fob does some calculation on it using the shared secret key and sends the result back.  The garage controller does the same operation.  When the results match, the requested action will be executed.  
* **Question**: How to prevent that someone captures the RF-signal and predicts the next valid message?  
**Answer**:  
 * The challenge sent by the garage controller must be truly random, so the next challenge can't be predicted.  
 * The challenge must be sufficiently long, so that it's unlikely a challenge being used twice.  

# Security of the LF communication
[Relay Station Attack](https://en.wikipedia.org/wiki/Smart_key#Keyless_Go)
![Relay Station Attack](https://upload.wikimedia.org/wikipedia/commons/thumb/2/2b/RelayStationAttack.jpg/220px-RelayStationAttack.jpg)
It can't be prevented that someone presses the key on the bike and wakes the key fob if it's within range.  Once the key fob is awake it will send data to the garage controller.  The garage controller will send data back on the HF-communication channel.  HF-communication between the key fob and the garage controller is vulnerable to a [relay station attack](https://en.wikipedia.org/wiki/Relay_attack).  
A solution to this problem is the use of distance bounding.  This is a set of protocols in which an attacker can't prove that he is closer than he really is, only further.  It works by measuring the round trip time of the signals and subtracting the processing time from it.  It's important that the processing time is as constant as possible.  Subtracting the processing time from the round trip time leaves us the propagation time.  When the user is within two meter from the car, the propagation time should be maximum 2 * 2m / c = 12ns.  
**Question**: How can we accurately measure that with our simple hardware?  
**Answer**: There's no easy way.  An extra security measure is needed to wake up the key fob remotely.  When riding the bike, the bike is unlocked and the key sits in the lock.  There's an RFID tag attached to its key chain.  With an RFID reader we can check that the RFID is present before waking up the key fob.  The LF-wake up code for the key fob could be a hashed version of the RFID tag serial number.  In this way, no secret code would have to be stored inside the waking system of the bike.  This system is not completely safe.  The LF-code to wake the key fob is always the same.  Once the attacker manages to record this key code, the additional security of the RFID is gone.
* [Relay Attacks on Passive Keyless Entry and Start Systems in Modern Cars](http://www.isoc.org/isoc/conferences/ndss/11/pdf/2_1.pdf): 10 different cars tried, all of them could be opened by the relay attack.  If car manufacturers don't have a solution for protecting their valuable assets, how would I find one?

# Authentication
[Authentication](Authentication)