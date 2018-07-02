I want to use the sun and a fairly small battery to power my outdoor devices that use either Adafruit's feather or itsy bitsy m0 express.  Wouldn't it be great if we could say to Circuit Python - hey - please use the least amount of power as possible.  Right now we can't.  But as we all know, challenges bring (learning) opportunities...and hence my (at many times bumbling) journey to travel to aa first step, putting the m0 into standby mode and waking on an interrupt.  After a rest at this beautiful stage, perhaps I'll travel on to turning off more of the peripherals and ICs.  Until...until...wow!  Let the sun in and lower that power!!!
  
Before I begin this journing, I should warn you I have no formal training.  If you do and you read stuff that I could "do better" PLEASE let me know - "happyday_mjohnson" "at" "gmail.com".  If you know as much as I do, please join this excursion.
# What We Will Do
What I want to do is set the m0 into it's deepest sleep mode and wake up when an interrupt (like a button, or anything that will raise the voltage to HIGH) on pin D12 comes into a itsy bitsy m0 express.  I've loaded circuitpython 3 rc0 onto the itsybitsy.  We will write a C module that we'll call in circuitpython that will:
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
## Interrupt Priority
[This video titled _Lecture 10: Interrupt Enable and Interrupt Priority_](https://youtu.be/K0vmH2YGbOY?t=380) helped me better understand how the m0 handles prioritization of interrupts.  The challenge I have now is how much do I care?  I do not have a feeling for what the other peripherals around me need and such.  What is a good value? Give it a very high priority like 0?  Give it a priority like I see many of the examples like 2?  I just don't know.  So when I just don't know, I squeeze my eyes real hard say "la la la la" with fingers plugged into my ears...and..ignore the step until I can't ignore it any more....

Now there are two steps left:
* Arm device.
* Trigger an interrupt.
If I understand these steps, they take care of themselves when I apply 3.3V to pin D12.
# Put m0 into Standby mode
Now that we've enabled the D12 interrupt, it's time to put the m0 to sleep.  The instructions to do this are made clear in [_The basics of low-power programming on the Cortex-M0 (Joseph Yiu)_](https://www.embedded.com/print/4230085).  
  
We need to know about:
* [SCB - System Control Block](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0497a/CIHFDJCA.html)...A block (of registers) that... "_provides system implementation information, and system control_."
* SCR - System Control Register - Contains control bits related to m0's sleep function.  The important bit is bit2.  When this bit is 1, the chip is in Deep sleep.  if 0, normal sleep.   
* Whether to wait for an interrupt ([WFI](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/BABFEFIG.html)) or event ([WFE](http://infocenter.arm.com/help/index.jsp?topic=/com.arm.doc.dui0552a/CHDEAAHJ.html) ) to wake up.  Here's what I did: 
```
#define SET_BIT(REG, BIT)     ((REG) |= (BIT))  

SET_BIT(SCB->SCR,2);
  __WFI();
```



Sure, there are more peripherals and such.  This - as I said - is a first step.

I do not have formal education on how to do this, so I found learning to be a bit daunting.  What


Easy to write a routine that can put the chip into deep state and have it "Wait for an interrupt" but now onto getting it's friends to wake up on the interrupt.
* From _[Reducing Power Consumption on Arduino Zero...](https://youtu.be/wmWqkJ97Zsc?t=184)_ I found out the 32kHz ultra-low-power internal oscillator (OSCULP32K) is left on when in standby mode.  Good news!  A suitable heartbeat exists after I tell the chip to standby...Also at this part of the video he talks through the amount of current used up by the different peripherals.  He mentioned this is in an app note, but I couldn't find the app note.
* in Arduino, you do an attachInterrupt()... so need the equivalent for SAMD21 will have to do with the EIC.

from 



In my low_power_sleep function:
* uint32_t current_primask_value = __get_PRIMASK();
* get the current PRIMASK value and store it in a variable.  I'll reset the PRIMASK when I exit.
* set PRIMASK to 0 using __set_PRIMASK(0);
# Welcoming Interrupts into our Circuit Pyton App
## Let The Interrupts In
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
## NVIC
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



Another question one may have is how enable interrupts and set up their corresponding Interrupt Service Routine (ISR). To do this, we have to consider the Nested Vector Interrupt Controller (NVIC), which is a peripheral of the Cortex-M0+ Processor. Each of the SAM D21's peripheral instances has an interrupt line connected to the NVIC. The core_cm0plus.h file provides the functions shown in Figure 7 allowing the programmer to enable/disable interrupts, set/clear their pending state, and prioritize them.

1. what is the pin number?
2.
void NVIC_EnableIRQ	(	IRQn_Type 	IRQn	)	 is in core_cm0.h
3. global enable
/**
  \brief   Get Priority Mask
  \details Returns the current state of the priority mask bit from the Priority Mask Register.
  \return               Priority Mask value
 */
__STATIC_INLINE uint32_t __get_PRIMASK(void)

cmsis_armcc.h

*atomic = __get_PRIMASK();

__set_PRIMASK(uint32_t priMask)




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

/**
  \brief   Get Base Priority
  \details Returns the current value of the Base Priority register.
  \return               Base Priority register value
 */
__STATIC_INLINE uint32_t  __get_BASEPRI(void)
{
  register uint32_t __regBasePri         __ASM("basepri");
  return(__regBasePri);
}
from https://community.arm.com/iot/embedded/b/embedded-blog/posts/cutting-through-the-confusion-with-arm-cortex-m-interrupt-priorities
base priority and nvic set priority.
  #define NVIC_SetPriority            __NVIC_SetPriority
  #define NVIC_GetPriority            __NVIC_GetPriority
/**
  \brief   Set Base Priority
  \details Assigns the given value to the Base Priority register.
  \param [in]    basePri  Base Priority value to set
 */
__STATIC_INLINE void __set_BASEPRI(uint32_t basePri)
{
  register uint32_t __regBasePri         __ASM("basepri");
  __regBasePri = (basePri & 0xFFU);
}

circuit python itsybitsy pin mapping (circuitpython/circuitpython/ports/atmel-samd/boards/itsybitsy_m0_express/pins.c)
:
```
STATIC const mp_rom_map_elem_t board_global_dict_table[] = {
    { MP_ROM_QSTR(MP_QSTR_D0), MP_ROM_PTR(&pin_PA11) },
    { MP_ROM_QSTR(MP_QSTR_RX), MP_ROM_PTR(&pin_PA11) },

    { MP_ROM_QSTR(MP_QSTR_D1), MP_ROM_PTR(&pin_PA10) },
    { MP_ROM_QSTR(MP_QSTR_TX), MP_ROM_PTR(&pin_PA10) },

    { MP_ROM_QSTR(MP_QSTR_D2), MP_ROM_PTR(&pin_PA14) },
    { MP_ROM_QSTR(MP_QSTR_D3), MP_ROM_PTR(&pin_PA09) },
    { MP_ROM_QSTR(MP_QSTR_D4), MP_ROM_PTR(&pin_PA08) },
    { MP_ROM_QSTR(MP_QSTR_D5), MP_ROM_PTR(&pin_PA15) },
    { MP_ROM_QSTR(MP_QSTR_D6), MP_ROM_PTR(&pin_PA20) },
    { MP_ROM_QSTR(MP_QSTR_D7), MP_ROM_PTR(&pin_PA21) },
    { MP_ROM_QSTR(MP_QSTR_D8), MP_ROM_PTR(&pin_PA06) },
    { MP_ROM_QSTR(MP_QSTR_D9), MP_ROM_PTR(&pin_PA07) },
    { MP_ROM_QSTR(MP_QSTR_D10), MP_ROM_PTR(&pin_PA18) },
    { MP_ROM_QSTR(MP_QSTR_D11), MP_ROM_PTR(&pin_PA16) },
    { MP_ROM_QSTR(MP_QSTR_D12), MP_ROM_PTR(&pin_PA19) },

    { MP_ROM_QSTR(MP_QSTR_D13), MP_ROM_PTR(&pin_PA17) },
    { MP_ROM_QSTR(MP_QSTR_L), MP_ROM_PTR(&pin_PA17) },  // a.k.a D13

    { MP_ROM_QSTR(MP_QSTR_A0), MP_ROM_PTR(&pin_PA02) },
    { MP_ROM_QSTR(MP_QSTR_A1), MP_ROM_PTR(&pin_PB08) },
    { MP_ROM_QSTR(MP_QSTR_A2), MP_ROM_PTR(&pin_PB09) },
    { MP_ROM_QSTR(MP_QSTR_A3), MP_ROM_PTR(&pin_PA04) },
    { MP_ROM_QSTR(MP_QSTR_A4), MP_ROM_PTR(&pin_PA05) },
    { MP_ROM_QSTR(MP_QSTR_A5), MP_ROM_PTR(&pin_PB02) },

    { MP_ROM_QSTR(MP_QSTR_MOSI), MP_ROM_PTR(&pin_PB10) },
    { MP_ROM_QSTR(MP_QSTR_MISO), MP_ROM_PTR(&pin_PA12) },
    { MP_ROM_QSTR(MP_QSTR_SCK), MP_ROM_PTR(&pin_PB11) },

    { MP_ROM_QSTR(MP_QSTR_SCL), MP_ROM_PTR(&pin_PA23) },
    { MP_ROM_QSTR(MP_QSTR_SDA), MP_ROM_PTR(&pin_PA22) },

    { MP_ROM_QSTR(MP_QSTR_APA102_MOSI), MP_ROM_PTR(&pin_PA01) },
    { MP_ROM_QSTR(MP_QSTR_APA102_SCK), MP_ROM_PTR(&pin_PA00) },
    { MP_ROM_QSTR(MP_QSTR_I2C), MP_ROM_PTR(&board_i2c_obj) },
    { MP_ROM_QSTR(MP_QSTR_SPI), MP_ROM_PTR(&board_spi_obj) },
    { MP_ROM_QSTR(MP_QSTR_UART), MP_ROM_PTR(&board_uart_obj) },
};
```
