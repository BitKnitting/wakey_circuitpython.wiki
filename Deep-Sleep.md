My goal is to write a module that puts the itsy bitsy m0 into deep sleep.  It is then woken up by an RST HIGH.
When awake, the LED starts flashing.

[The basics of low-power programming on the Cortex-M0](https://www.embedded.com/print/4230085)
Excellent write up on m0 power saving "how to".
Important things on the m0:
* [SCB - System Control Block](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0497a/CIHFDJCA.html)...A block (of registers) that... "_provides system implementation information, and system control_."
* SCR - System Control Register - Contains control bits related to m0's sleep function.  The important bit is bit2.  When this bit is 1, the chip is in Deep sleep.  if 0, normal sleep. For more info, see [_The basics of low-power programming on the cortex-m0](https://www.embedded.com/print/4230085) 
