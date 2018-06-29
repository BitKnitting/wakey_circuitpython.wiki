My goal is to write a module that puts the itsy bitsy m0 into deep sleep.  It is then woken up by an RST HIGH.
When awake, the LED starts flashing.


Important things on the m0:
* [SCB - System Control Block](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0497a/CIHFDJCA.html)...A block (of registers) that... "_provides system implementation information, and system control_."
* SCR - System Control Register - Contains control bits related to m0's sleep function.  The important bit is bit2.  When this bit is 1, the chip is in Deep sleep.  if 0, normal sleep.   
* Whether to wait for an interrupt ([WFI](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/BABFEFIG.html)) or event ([WFE](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/CHDEAAHJ.html) ) to wake up.  
  
For more info, see _[The basics of low-power programming on the cortex-m0](https://www.embedded.com/print/4230085)_.
```
SCB->SCR = 1<<2;
__WFI();
```
CMSIS (Cortext Microcontroller Software Interface Standard)
```
#define SET_BIT(REG, BIT)     ((REG) |= (BIT))

#define CLEAR_BIT(REG, BIT)   ((REG) &= ~(BIT))

#define READ_BIT(REG, BIT)    ((REG) & (BIT))
```
