# The Challenge
I run my outdoor projects on a solar/rechargeable battery setup.  I want to use Circuitpython with [Adafruit's Itsy Bitsy m0 Express](https://www.adafruit.com/product/3727) instead of the Arduino IDE.  Circuitpython does not support low power use (i.e.: putting the SamD21 in standby mode).
# The Exploration
I was able to extract Arduino's attachInterrupt() code into a library call its methods within an Arduino IDE script (.ino file).  By doing this, I am able to familiarize/solidify my knowledge on the steps needed to be taken to have the Itsy Bitsy wake up when an interrupt happens.
# The setup
The code to explore breaking out of sleep on an interrupt:
* uses Arduino GPIO pin 12 / Circuitpython pin D12
* responds to a change of HIGH and LOW.  Through my testing as well as comments that seemed a bit vague to me until I tested, I found the EIC does not need a GCLK set up as long as the interrupt response expects either a HIGH or LOW.  RISING, FALLING, CHANGE...are not considered.
# The Steps
## Setup the NVIC
  
```
NVIC_DisableIRQ(EIC_IRQn);
NVIC_ClearPendingIRQ(EIC_IRQn);
NVIC_SetPriority(EIC_IRQn, 0);
NVIC_EnableIRQ(EIC_IRQn);
```
### Note on Circuitpython Source
.../peripherals/samd/external_interrupts.c has the function:   
  
```

* Itsy Bitsy m0 Express
* Arduino IDE
I will be adapting Arduino's attachInterrupt() to test breaking out of the m0's sleep mode when an external interrupt happens on a pin. I was able to extract the code and get it to work within an Arduino library running on [Adafruit's Itsy Bitsy m0 Express](https://www.adafruit.com/product/3727).

# Resources
* [Sam D21 datasheet](https://github.com/BitKnitting/wakey_circuitpython/blob/master/docs/Atmel-42181-SAM-D21_Datasheet.pdf)
* [Arduino core attachInterrupt source]( 

# Preparing For Sleep
Before going into standby mode, the m0 and peripherals need to be set up.
## Preparing the NVIC
The NVIC (Nested Vector Interrupt Controller) needs to be told the  EIC (External Interrupt Controller)
We also need to let the NVIC (Nested Vector Interrupt Controller) to connect the hw part with the sw.
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/NVIC.png" alt="from youtube video: https://www.youtube.com/watch?v=jP1JymlHUtc&index=17&list=PLPW8O6W-1chwyTzI3BHwBLbGQoPFxPAPM" width=350></p> 

# The Source Code
* [The circuitpython c module (mymodule.c)](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/mymodule.c)
* [The circuitpython code I used - code.py](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/code.py)
# What We Will Do
We'll set the m0 into it's deepest sleep mode and wake up when an interrupt (like a button, or anything that will raise the voltage to HIGH) on pin D12 comes into a itsy bitsy m0 express.  I've loaded circuitpython 3 rc0 onto the itsybitsy.  We will write a C module that we'll call in circuitpython that will:
* Tell the m0 to please react to an interrupt coming into pin D12.
* Put the m0 to sleep until the interrupt happens.  Once the interrupt happens, the circuitpython script will continue.
# Reacting to an Interrupt
In this [reference](http://users.ece.utexas.edu/~valvano/Volume1/E-Book/C12_Interrupts.htm) I was provided a five step plant to enabling an interrupt:
1) global enable, PRIMASK
2) NVIC enable
3) interrupt priority level must be higher than current level executing, BASEPRI
4) Arm  device, To arm  a device means to allow the hardware trigger to interrupt.  Each potential interrupting trigger has a separate arm bit.
5) hardware event trigger.  
OKIDOKEY...umm..sure...how hard can it be? hmmm.....
## Global enable
The Priority Mask Register (PRIMASK) is the "gatekeeper" for whether interrupts are allowed into the CPU (in this case the Cortex m0 on the itsy bitsy).  
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/PRIMASK.png" alt="from youtube video: https://www.youtube.com/watch?v=jP1JymlHUtc&index=17&list=PLPW8O6W-1chwyTzI3BHwBLbGQoPFxPAPM" width=450></p> 
When PRIMASK is set to 0 (cleared), interrupts are allowed.   I found these methods to get/set the PRIMASK:  
  
```
GET:
  uint32_t original_PRIMASK_value;
  original_PRIMASK_value = __get_PRIMASK();
SET:
  __set_PRIMASK(0);   // Now interupts can come into the CPU.
```
## NVIC Enable
We also need to let the NVIC (Nested Vector Interrupt Controller) to connect the hw part with the sw.
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/NVIC.png" alt="from youtube video: https://www.youtube.com/watch?v=jP1JymlHUtc&index=17&list=PLPW8O6W-1chwyTzI3BHwBLbGQoPFxPAPM" width=350></p> 
We want to wake up based on a pin (let's say the D12 pin of the itsy bitsy m0 express) based on an interrupt - the voltage on the pin goes from LOW to HIGH when we apply 3.3V to the pin.  This means we need to find the mapping for D12.  I found the circuitpython/circuitpython/ports/atmel-samd/boards/itsybitsy_m0_express/pins.c file in the path I am building the .uf2 to have the mappings, in this case:  
  
```
    { MP_ROM_QSTR(MP_QSTR_D12), MP_ROM_PTR(&pin_PA19) },
```
I used this c code:
```
NVIC_EnableIRQ(PIN_PA19);
```
## Enabling the EIC
We also need to enable the EIC (External Interrupt Controller).  [The SAMD21 datasheet (section 20.6.2.1)](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf) says the steps to do this are:
The EIC must be initialized in the following order:
1. Enable CLK_EIC_APB
2. If edge detection or filtering is required, GCLK_EIC must be enabled
3. Write the EIC configuration registers (EVCTRL, WAKEUP, CONFIGy)
4. Enable the EIC

Oh...and just in case...:  When NMI is used, GCLK_EIC must be enabled after EIC configuration (NMICTRL)....Umm sure...(as in I'll ignore this one for now).
### Enable CLK_EIC_APB
Section 20.5.3 Clicks notes: _The EIC bus clock (CLK_EIC_APB) can be enabled and disabled in the Power Manager, and the default state of CLK_EIC_APB can be found in the Peripheral Clock Masking section in “PM – Power Manager” on page 117._  Table 15-1 shows CLK_EIC_APB is Enabled by default.  

## Interrupt Priority
[This video titled _Lecture 10: Interrupt Enable and Interrupt Priority_](https://youtu.be/K0vmH2YGbOY?t=380) helped me better understand how the m0 handles prioritization of interrupts.  The challenge I have now is how much do I care?  I do not have a feeling for what the other peripherals around me need and such.  What is a good value? Give it a very high priority like 0?  Give it a priority like I see many of the examples like 2?  I just don't know.  So when I just don't know, I squeeze my eyes real hard say "la la la la" with fingers plugged into my ears...and..ignore the step until I can't ignore it any more....
## Two Steps Left
Now there are two steps left:
* Arm device.
* Trigger an interrupt.
If I understand these steps, they take care of themselves when I apply 3.3V to pin D12.
# Put m0 into Standby mode
Now that we've enabled the D12 interrupt, it's time to put the m0 to sleep.  The instructions to do this are made clear in [_The basics of low-power programming on the Cortex-M0 (Joseph Yiu)_](https://www.embedded.com/print/4230085).  
## The Clock 
What isn't all that clear to me is what heartbeat will be there?  (_BTW: I think of the clock/oscillator as a "heartbeat"...it just helps me get my head around this CPU stuff._)
  
[The Sam D21 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/40001882A.pdf) states under the Sleep Mode Controller section (16.6.2.8): _All clock sources are stopped, except those where the RUNSTDBY bit is set.
Regulator operates in low-power mode._   
But [borked lab]() notes: _Also, the EIC needs a running clock in standby if you want edge detection based interrupts to occur or if set to logic level interrupt with filtering. **Purely logic level interrupts do not require a clock**._
Here I get confused...  what about a clock?  What about the EIC (External Interrupt Controller)?  Is the EIC ready to go?....  
  ....argh....
  
after bumbling a bit within the circuitpython code, I noted pulseIn.c has the function: ```turn_on_external_interrupt_controller```.  The code for this function is located in "samd/external_interrupts.":
```
void turn_on_external_interrupt_controller(void) {
    MCLK->APBAMASK.bit.EIC_ = true;

    // We use the 48mhz clock to lightly filter the incoming pulse to reduce spurious interrupts.
    connect_gclk_to_peripheral(GCLK_PCHCTRL_GEN_GCLK1_Val, EIC_GCLK_ID);
    eic_set_enable(true);
}
```
turning caution as well as any knowledge of what this code does to the wind (other than hoping it starts up a clock and does the "right thing" to the EIC)...I add this function to our code...and...hmmm...we don't see the interrupt!

## STANDBY MODE
  
We need to know about:
* [SCB - System Control Block](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0497a/CIHFDJCA.html)...A block (of registers) that... "_provides system implementation information, and system control_."
* SCR - System Control Register - Contains control bits related to m0's sleep function.  The important bit is bit2.  When this bit is 1, the chip is in Deep sleep.  if 0, normal sleep.   
* Whether to wait for an interrupt ([WFI](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/BABFEFIG.html)) or event ([WFE](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/CHDEAAHJ.html) ) to wake up.  Here's what I did: 
```
#define SET_BIT(REG, BIT)     ((REG) |= (BIT))  

SET_BIT(SCB->SCR,2);
  __WFI();
```



