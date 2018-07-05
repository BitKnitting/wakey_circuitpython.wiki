## Setup The Clock
The External Interrupt Controller needs to be kept alive while the m0 goes into standby mode. [The SamD21 datasheet](15.6.2.8 - Sleep Mode Controller - p. 124]https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf) notes: _All clock sources are stopped, except those where the RUNSTDBY bit is set._

[13.1 Clock Distribution (p. 87)](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf):  
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/SamD_clocks.png" alt="text" width=600></p>   
  
## Setup EIC's clock
* Setup Clock Source
We will use the "32kHz Ultra Low Power Internal Oscillator (OSCULP32K)"
