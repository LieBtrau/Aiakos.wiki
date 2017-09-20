For the short range communication, a Bluetooth Low Energy (BLE) connection will be used instead of the 125KHz LF-wakeup receiver mentioned below.  The BLE connection has many advantages over an LF-wakeup system:
- lower power (no high current transmitter needed)
- complete system (RX+TX module) is cheaper
- key fob and bike part can use the same communication modules
- communication can be authenticated and encrypted
- modules are smaller
- can communicate with ubiquitous smartphone and laptops

The info below is maintained here for your reference.

You can find more info [here](http://www.digikey.com/en/articles/techzone/2011/mar/low-frequency-radio-in-active-rfid-systems) about the reasons why an LF-section is desired.

# Base station
## Antenna driver
Using integrated solution, such as ATA5279 was no option because these chips are hard to get.  Building a discrete H-bridge the other option.
* ATA5279 125KHz antenna driver, boost converter up to 40V, not at digikey, mouser, RS
* Microchip AN1391 has an example of a discrete driver circuit
* AS3932 evaluation kit also features a discrete driver
* DS21986A Microchip

## Antenna
According to "RF430F5978EVM User Guide" it's possible to wake up the receiver from a 2m distance using a simple PCB coil on the [mrd2evm LF-generator](http://www.ti.com/tool/mrd2evm).  If that doesn't yield the required range, then a standard coil can be used:
* Sumida AS705-125A-XH, available at Digikey.  Remark that this antenna is already tuned to 125kHz, so no series capacitor is needed in the driver.

# Mobile unit
## 3D LF Wake up receiver
The mobile unit should be responding to remote commands without the user having to push buttons on it.  Low power communication systems (BluetoothLE etc.) still use too much power (mA's) to keep them listening continously on a single button cell battery.  Passive Keyless Entry (PKE) systems generally use a very low power (uA's) 3D LF wake-up receiver.  A 3D LF receiver is connected to three coils oriented in X, Y and Z direction so that the receiver can capture the magnetic field of the transmitter, no matter how it's oriented.  When the 3D LF receiver detects the desired code sequence, it wakes up the MCU, which can then send a UHF-response.
It might well be that the sensitivity of the MCP2030 is enough for this application.  We'll only know by trying.

* **AS3933**
 * sensitivity: 80µVRMS
 * 10µW listening mode
 * available at Mouser, Digikey
 * see also AN1391 (2011 version) from Microchip for a schematic.
 * Available in TSSOP16: AS3933-BTST
 * The correlator can be disabled, which is not recommended because of the false wake-ups.  On my desk the wake up pin triggers continuously with disabled correlator, even though there's no 125KHz coil around.
* Microchip MCP2030: the MCP2030 is the AFE of the PIC16F639 as separate chip
 * Available at Mouser, RS
* Microchip PIC16F639
 * cheapest solution
 * MCU with limited resources
 * Sensitivity: 3000µVpp, 5uA standby current
* AS3932, sensitivity: 100µVRMS, 2.7µA listening mode
* ATA5282, only 2.8mV sensitivity

## Antenna
The receiver must be able to detect magnetic field changes in three directions.  Either you choose separate coils (X, Y coils are identical but mounted at a right angle, Z coil is another type).  Or you could choose for an integrated 3D antenna.  The integrated antenna is both cheaper and takes less PCB space than a discrete solution.
* Sumida CAS143-47, available at Digikey

## Antenna tune circuit
* bring Q-factor of coil down to 23-29 to enable communication.