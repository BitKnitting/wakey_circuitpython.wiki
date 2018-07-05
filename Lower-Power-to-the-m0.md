# Thanks to Those That Went Before
* @sommersoft (adafruit discord) has been EXTREMELY helpful in climbing this learning mountain.  Both with insights and code.  THANK YOU!  
* @Dan Halbert (adafruit discord) has been very helpful on this...and always seems to be kind and informative in his answers.  THANK YOU!  

# Overview 
Status:  Hmmm...hmmmm...the itsy bitsy does not wake up when I apply 3.3V to pin D12.  There is a good chance I'm doing something _really (really) dumb_....
## The Code
* [mymodule.c](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/mymodule.c) - is explained below.  
* I test on an itsy bitsy m0 express running Circuit Python rc 1.  My test script is [code.py](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/code.py)
  
I feed my dogs twice a day.  I know when to feed them because one of our dogs starts nudging me when it is time. 
 Imagine if during the times I am waiting around to feed our dogs the only thing I was able to do was run  as fast as I can.  My dogs wouldn't care, but I would be using an excessive amount of energy - perhaps enough to run out and collapse.  Better if I sit in my comfy chair and wait for our dog to interrupt me.  

This is what we'll be doing with the m0.  We'll get it sitting in a nice comfy chair (standby mode) and then interrupt it (dog nudge) when we want it to do something for us.

Our challenge is how do we tell the CPU to go to sleep and wake up?  
We'll put the m0 into standby mode and then wake it up by applying a HIGH to one of the gpio pins.

# EIC
Before putting the m0 into standby, we need to configure the External Interrupt Controller (EIC - [Chapter 20 - p. 336 in the datasheet](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf)).  The Interrupt with the EIC correct configured will nudge the m0 out of its comfy sleep (standby mode).  Configuring means ensuring the EIC is alive and the right bits are set within the registers used to "talk" to the EIC.
## The Clock
The EIC needs a heartbeat (i.e.:  20.5.3 Clocks notes: _A generic clock (GCLK_EIC) is required to clock the peripheral. This clock must be configured and enabled in the Generic Clock Controller before using the peripheral._ ).
  
Setting up a clock means:
* Setting up a clock source.
* Setting up a GCLK.
* Setting up the interrupt to use the GCLK.  
### Setting up our Clock Source  
So what does the datasheet mean by a clock source?
[13.1 Clock Distribution (p. 87) shows us:](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf):  
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/SamD_clocks.png" alt="text" width=600></p>   
A clock source is any one of the oscillators listed in a green box.  The SYSCTRL register is there for us to talk to one of them.    
    
We'll be using the OSCULP32K.  This one was chosen because (from 16.6.5 32kHz Ultra Low Power Internal Oscillator): _The OSCULP32K provides a tunable, low-speed and ultra-low-power clock source._
Notice [in the datasheet 15.6.2.8 - Sleep Mode Controller - p. 124](https://cdn.sparkfun.com/datasheets/Dev/Arduino/Boards/Atmel-42181-SAM-D21_Datasheet.pdf) notes: _**All clock sources are stopped, except those where the RUNSTDBY bit is set**._    
Yet check out table 16-1 (p. 151):
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/behavior_of_oscillators.png" alt="text" width=400></p>   
  
**_HMMMMM_** so what is is? Table 16-1 says our OSCULP32K chugs along in standby mode. Yet elsewhere we read **all clock sources are stopped in standby mode**. I see this as a "bug" in the documentation.   Given what we can set in it's registry entry:
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/OSCULP32K_register.png" alt="text" width=550></p>   
it does appear the OSCULP32K is "always on" since there is no way to tell it to go into standby mode.  On to the GCLK.    
  
### Setting up our GCLK  
The fancy-shmanzy m0 has 8 GCLKs. There is so much flexibility that I have to ask... _huh?_  
Speaking of _huh?_ Notice how table 15-3 points out if we are to use standby mode, we need to use an asynchronous wake-up source:
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/Sleep_mode_entry_exit_table.png" alt="text" width=600></p>   
  
p. 87 notes: _The Generic Clock Generator 0, also called GCLK_MAIN, is the clock feeding the Power Manager used to generate synchronous clocks_. 
  
based on this, we'll be using GCLK 1.  Hmm...not sure what tells the GCLK to act asynchronously....
* Setup the Generator Division  
Sadly for this exercise, I do not have training in embedded systems.  If I did, I would be familiar with a division factor.  I'm not, so I'll rely on someone else's code...danger!...(see table 14-11 Division Factor)
```
GCLK->GENDIV.reg = GCLK_GENDIV_DIV (1); 
```
* Enable the Generator
(see p. 97)  
```  
    GCLK->GENCTRL.reg = GCLK_GENCTRL_ID (1) | GCLK_GENCTRL_SRC (GCLK_SOURCE_OSCULP32K) |
                        GCLK_GENCTRL_RUNSTDBY | GCLK_GENCTRL_GENEN;
```
* Setting up our interrupt
(see 14.8.3 Generic Clock Control register (p. 106))  
```
GCLK->CLKCTRL.reg = GCLK_CLKCTRL_ID_EIC | GCLK_CLKCTRL_CLKEN | GCLK_CLKCTRL_GEN_GCLK1;
```  
  
*  Enable the clock peripheral?
I'm not sure this is needed as it points to the AHB or APBx clock domain (see 15.6.2.6)...but I'm thinking it doesn't hurt:  
  
```
PM->APBAMASK.bit.EIC_ = true;
```  

## Configure the Pin
For this exploration, we'll use Circuit Python's pin D12 on the Itsy Bitsy m0 express.  The circuitpython/circuitpython/ports/atmel-samd/boards/itsybitsy_m0_express/pins.c file lets us know how the gpio pins are mapped:    
  
```
    { MP_ROM_QSTR(MP_QSTR_D12), MP_ROM_PTR(&pin_PA19) },
```
I don't understand all that is going on here, but stuff like Circuit Python's pulseIn that uses external interrupts sets the PMUX pin function this way:   
   
```
gpio_set_pin_function(pin_PA19.pin, GPIO_PIN_FUNCTION_A);
```
  
There are some configuration steps we need to do with the EIC:
* enable the interupt
```
EIC->INTENSET.reg = pin_PA19.extint_channel << EIC_INTENSET_EXTINT_Pos;
```  
* wake up from sleep mode   
```
EIC->WAKEUP.reg = pin_PA19.extint_channel << EIC_WAKEUP_WAKEUPEN_Pos;
```  
* configure how the interrupt is activated  
Does the interrupt occur on the rising, falling edge..or both?  Or does it happen when the logical level voltage invokes a HIGH(1) or a LOW(0)?  We're going to trigger an interrupt on HIGH. 
  
20.6.8 Sleep Mode Operation notes: _In sleep modes, an EXTINTx pin can wake up the device if the corresponding condition matches the configuration in CONFIGy register._  It is not obvious to me what the "y" means...so checking circuitpython/ports/atmel-samd/peripherals/samd/external_interrupts.c looks like to get to the "right" configuration register, we do this nifty:    
  
```
    uint8_t config_index = eic_channel / 8;
    uint8_t position = (eic_channel % 8) * 4;
```
where our eic_channel is pin_PA19.extint_channel.  
    
Moving right along, we get:  
  
```
EIC->CONFIG[config_index].reg = EIC_CONFIG_SENSE0_HIGH << position;
```  
  
# Start the Engines
Almost there...!!! NOW:  
* Enable the Nested Vector Interrupt Controller (NVIC - see 10.2 p. 34).  
circuitpython/ports/atmel-samd/peripherals/samd/samd21.external_interrupts.c includes the function:  
```
void turn_on_cpu_interrupt(uint8_t eic_channel) {
    // Ignore the channel since the CPU interrupt line is shared.
    (void) eic_channel;

    NVIC_DisableIRQ(EIC_IRQn);
    NVIC_ClearPendingIRQ(EIC_IRQn);
    NVIC_EnableIRQ(EIC_IRQn);
}
```  
  
might as well use it.  

* Enable EIC
From 20.6.2.2: _The EIC is enabled by writing a one to the Enable bit in the Control register (CTRL.ENABLE)._ external_interrupts.c includes a helper function we'll use:  
  
```
void eic_set_enable(bool value) {
    EIC->CTRL.bit.ENABLE = value;
    while (EIC->STATUS.bit.SYNCBUSY != 0) {}
}
```
# GO TO SLEEP
Finally!
```
void go_to_sleep() {
  SET_BIT(SCB->SCR,2);
  __WFI();
}  
```  
 

  

