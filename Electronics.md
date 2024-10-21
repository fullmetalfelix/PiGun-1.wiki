# Overview

Inside a PiGun there are two electronic boards. 
The first one, located in the handle divides and distributes power to the different components.
The second one is the main board, located in the underbarrel area, which hosts the Pi Zero and other circuitry needed for PiGun operation.



# Power Supply Board

The power supply board is so simple that we did not find it reasonable to design a dedicated PCB.


![parts required for the power supply board](imgurl)

> [!IMPORTANT]  
> * Any voltage regulator could do, as long as it fits in the handle.
> * The M2 mounting holes on the PiGun handle part are positioned to match the holes on this perfboard.


1. solder four male headers on the perfboard, to host the LM
> [!IMPORTANT] 
> The headers must be positioned to fit in the through holes of the LM board.
2. solder wire connector
3. solder the wires connecting the LM input and output to the wire connector
4. solder the LM board to the male headers
> [!NOTE] 
> This is very inelegant because the LM will be permanently attached to the board, but with female headers it will stick out too much and the handle would not close properly.




# Main Board


## PiGun 1F PCB

The repo includes a PCB design that can be submitted to a manufacturer (like JLPCB or Aisler) and shipped at a moderate cost. 
This design does not include sockets, connectors or other components: you will have to solder them yourself on the PCB. However, the wiring is printed in the PCB copper layers.



## Full DIY Solution

Before designing a PCB, early PiGun prototypes featured a home-made main board, soldered on a perforated board.


> [!IMPORTANT] 
> The M2 mounting holes on the PiGun are positioned to match the holes on this perfboard.

The headers must be positioned to fit in the through holes of the LM board.



Good luck!






