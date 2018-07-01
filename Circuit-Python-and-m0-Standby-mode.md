I want to use the sun and a fairly small battery to power my outdoor devices that use either Adafruit's feather or itsy bitsy m0 express.  Wouldn't it be great if we could say to Circuit Python - hey - please use the least amount of power as possible.  Well, we can't and hence my journey to take a first step, putting the m0 into standby mode and waking on an interrupt.  Sure, there are more peripherals and such.  This - as I said - is a first step.

I do not have formal education on how to do this, so I found learning to be a bit daunting.  What


Easy to write a routine that can put the chip into deep state and have it "Wait for an interrupt" but now onto getting it's friends to wake up on the interrupt.
* From _[Reducing Power Consumption on Arduino Zero...](https://youtu.be/wmWqkJ97Zsc?t=184)_ I found out the 32kHz ultra-low-power internal oscillator (OSCULP32K) is left on when in standby mode.  Good news!  A suitable heartbeat exists after I tell the chip to standby...Also at this part of the video he talks through the amount of current used up by the different peripherals.  He mentioned this is in an app note, but I couldn't find the app note.
* in Arduino, you do an attachInterrupt()... so need the equivalent for SAMD21 will have to do with the EIC.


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
from https://www.avrfreaks.net/forum/samr21-clock-low-cost-and-power
0.4-32MHz crystal oscillator (XOSC)
-32.768kHz internal oscillator (OSC32K)
-32kHz ultra-low-power internal oscillator (OSCULP32K)
-8MHz high-accuracy internal oscillator (OSC8M)
-48MHz Digital Frequency Locked Loop (DFLL48M)
-96MHz Fractional Digital Phased Locked Loop (FDPLL96M)
