Reset RN4020 settings

     SF,1
     AOK

Set the RN4020 in central role

    SR,80000000
    AOK

Start scanning for peripherals

    F
    AOK                                                                             
    0E0A14092414,0,-35

Stop scanning

    X
    AOK

Make connection with the PebbleBee

    E,0,0E0A14092414
    AOK                                                                
    Bonded                                                                          
    Connected                                                                       
    ConnParam: 0190,0000,03E8                                                       
    Connection End

The PebbleBee returns the following parameters:
* connection interval = time between connection events = 0.5s
* slave latency = the number of events that can be skipped by the peripheral (e.g. to save power)
* supervision timeout = after this timeout the connection is considered lost if nothing has been received = 10s

Start a new connection to the PebbleBee
    E

The "LC" command requests the services that the peripheral serves

    1803                                //Linkloss Alert
      2A06,000B,0A                      //Alert level: read+write
      2A06,FFFF,20                      //Alert level: indicate
    1802                                //Immediate Alert
      2A06,000E,04                      //Alert level: write without response
    1804                                //Tx Power
      2A07,0011,02                      //Tx Power Level: read
    180F                                //Battery Service
      2A19,0014,02                      //Battery Level: read
      2A19,0015,10                      //Battery Level: notify
    180A                                //Device information                        
      2A25,0018,02                      //Serial number: read
      2A26,001C,02                      //Firmware revision: read
      2A27,001A,02                      //Hardware version: read
      2A28,001E,02                      //Software revision: read
      2A29,0020,02                      //Manufacturer name: read 
      2A50,0022,02                      //PnP_ID: read
    END                                                                             
    ConnParam: 0190,0000,03E8