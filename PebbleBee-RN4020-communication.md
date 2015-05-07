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
