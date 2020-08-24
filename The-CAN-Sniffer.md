When testing with the Kunteng-Display, you can't see any parameters at runtime. Therefore it is necessary to listen to the CAN-communication between the BMT and the motor with an extra sniffer for debugging / logging.
 
There is one suggestion based on an ESP32 module from aut0mat3d:  
[https://github.com/aut0mat3d/BXBTL](https://github.com/aut0mat3d/BXBTL)

A second possibility is to use a second BluePill-Board with a second CAN-Transceiver and the firmware of the branch "Sniffer"  
[https://github.com/stancecoke/BionX_Minimal_Translator/tree/Sniffer](https://github.com/stancecoke/BionX_Minimal_Translator/tree/Sniffer)

Of cource you can use any commercial CAN sniffer as well.

