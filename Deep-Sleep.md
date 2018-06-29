My goal is to write a module that puts the itsy bitsy m0 into deep sleep.  It is then woken up by an RST HIGH.
When awake, the LED starts flashing.

Excellent write up on m0 power saving "how to".
Important things on the m0:
* [SCB - System Control Block](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0497a/CIHFDJCA.html)...A block (of registers) that... "_provides system implementation information, and system control_."
* SCR - System Control Register