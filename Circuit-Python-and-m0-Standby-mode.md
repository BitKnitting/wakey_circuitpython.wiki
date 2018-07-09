# Goal
Port Arduino IDE's attachInterrupt to CircuitPython.  Verify using code.py to call the c module I wrote to put the chip into standby mode and then exit standby mode on a LOW interrupt on pin D12.  The hardware is the Itsy Bitsy m0 Express.  I am modifying CircuitPython rc0.

# CHALLENGE
Arduino code works.  This leads me to believe the registry setup to get out of standby mode via an external interrupt is correct.

The Circuit Python code does not work.  As I see it, the code does the same registry setup.  Has the same external event handler...but something is amiss.  Right now I can't find it?


# The Code
* [my Arduino library "replacement" for attachInterrupt](https://github.com/BitKnitting/wakey_circuitpython/blob/master/Arduino/ExtInt_lib/Extint_lib.cpp)
* [my Circuit Python C module similar to attachInterrupt](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/mymodule.c)
* [my .ino test file](https://github.com/BitKnitting/wakey_circuitpython/blob/master/Arduino/iterrupt_test_extint/iterrupt_test_extint.ino)
* [my code.py test file](https://github.com/BitKnitting/wakey_circuitpython/blob/master/src/code.py)https://github.com/BitKnitting/wakey_circuitpython/blob/master/Arduino/iterrupt_test_extint/iterrupt_test_extint.ino)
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
(note there is source code in Circuit Python to do this in .../atmel-samd/peripherals/samd/external_interrupts.c:  
  
```
void turn_on_cpu_interrupt(uint8_t eic_channel) {
    // Ignore the channel since the CPU interrupt line is shared.
    (void) eic_channel;

    NVIC_DisableIRQ(EIC_IRQn);
    NVIC_ClearPendingIRQ(EIC_IRQn);
    NVIC_EnableIRQ(EIC_IRQn);
}  
```  
The only thing missing is setting the priority.  @sommersoft answered my question on Adafruit's discord forum:  
  
**Q: why is eic_channel passed in?**  
A:   _The functions in 'peripherals/samd' are designed to be standard API across both the SAMD21 and SAMD51. The SAMD21 only has a single EIC_IRQn, whereas the SAMD51 has one IRQ per EIC channel (EIC_0_IRQn, EIC_1_IRQn, ...)._

A: The functions in 'peripherals/samd' are designed to be standard API across both the SAMD21 and SAMD51. The SAMD21 only has a single EIC_IRQn, whereas the SAMD51 has one IRQ per EIC channel (EIC_0_IRQn, EIC_1_IRQn, ...).
  
## Enable EIC
```  
  
EIC->CTRL.bit.ENABLE = 1;
while (EIC->STATUS.bit.SYNCBUSY == 1) { }
```  
## Enable EIC's wakeup for the pin
Here's where pin mapping comes in....I left mapping pins to it's own section below.  Given what we learned from pin mapping and continuing our example of using D12 of the Itsy Bitsy, the external interrupt pin is 3.  To turn on the right bit of the WAKEUP register:  
  
```
// Enable wakeup capability on pin in case being used during sleep
uint32_t extint_mask = 1 << 3;
EIC->WAKEUP.reg |= extint_mask;
```
## Assign pin to EIC
....ugh...this gets into pin multiplexing stuff that I conceptually get but do not have a strong pragmatic feel for.  I will rely on the Arduino IDE:  
```
pinPeripheral(pin, PIO_EXTINT);  
``` 
or the Circuit Python:  
  
```
gpio_set_pin_function(pin_PA19.pin, GPIO_PIN_FUNCTION_A);
```
I don't have a clue about GPI_PIN_FUNCTION_A and how this sets pin PA19 to EIC.  I wish I did.
## Configure Trigger
I noted this earlier, if we aren't setting up a clock for the EIC to use when the m0 is in standby mode, an external interrupt will only be triggered on a HIGH or LOW.  For the exploration, we'll set the EIC's configuration bit to sense on a LOW.  There are two config registers.  Which one is handling our external interrupt depends on:  
  
```
uint8_t config_index = extint / 8;
```  
  
PA19's external interrupt is 3, so the config_index is 0.  Next, within this CONFIG register, we need to mask the right bit.  This is done with:  
  
```
uint8_t position = (extint % 8) * 4;  
```  
position = 12. Note, Arduino's attachInterrupt calculates the config_index and position a tad differently, but get the same results:  
  
```
    if (in > EXTERNAL_INT_7) {
      config = 1;
      pos = (in - 8) << 2;
    } else {
      config = 0;
      pos = in << 2;
    }  
```
So setting PA19's trigger to LOW:  
```
EIC->CONFIG[config_index].reg |= EIC_CONFIG_SENSE0_LOW_Val << position;  
```  
## Enable the Interrupt
```
EIC->INTENSET.reg = EIC_INTENSET_EXTINT(extint_mask);
```
Note: The extint_mask was figured out earlier.
## Set up the EIC Interrupt Handler
I found the trigger does not occur unless the external interrupt handler is present.  Here is the one I copied from attachInterrupt:  
  
```
void EIC_Handler(void)
{
  // Calling the routine directly from -here- takes about 1us
  // Depending on where you are in the list it will take longer

  // Loop over all enabled interrupts in the list
  for (uint32_t i=0; i<nints; i++)
  {
    if ((EIC->INTFLAG.reg & ISRlist[i]) != 0)
    {
      // Call the callback function
      //ISRcallback[i]();
      // Clear the interrupt
      EIC->INTFLAG.reg = ISRlist[i];
    }
  }
}
```
The two important things that happen within the external interrupt handler:
* A callback can be called.
* The Interrupt Flag Status (INTFLAG), which gets set when the LOW or HIGH is detected is cleared.  For our exploration, we'll not use a callback.  The INTFLAG that needs to be cleared is external interrupt 3.  I simplified my Arduino library:  
```
void EIC_Handler(void)
{
  EIC->INTFLAG.reg = inMask;
}
```  
  
## Go To Sleep
Now the m0 can be put into standby.  When a LOW is triggered on pin 12 (Arduino) or D12 (CircuitPython), the code should continue to run after the standby code.


# Mapping Pins
Something we must be aware of is pin mappings between the UI (Circuit Python, Arduino IDE), the m0 (uses a PAXX labeling), and external interrupt numbers.  I find it a tad confusing.  The resources I used helped me gain a better understanding.  Mapping resources include:
* [Arduino IDE's variant.cpp](https://github.com/arduino/ArduinoCore-samd/blob/master/variants/arduino_zero/variant.cpp)
* unfortunately, there is not a beautiful pinout diagram.  However, I found [the one for the Feather m0 Express](https://cdn-learn.adafruit.com/assets/assets/000/046/247/original/arduino_feather_M0_Express_Pinout_v1.2-1.png?1504885659) to provide the info I needed.
### Arduino Pin Mapping
We'll use Arduino IDE/circuitpython pin 12/D12 to show an example of mapping.  Looking at the table in variants.cpp:  
  
```
 * +------------+------------------+--------+-------------------------------------------------
 * + Pin number +  Digital High    |  PIN   | external interrupt mapping
 * +------------+------------------+--------+-------------------------------------------------
 * | 12         | ~12              |  PA19  | EIC/EXTINT[3]   
```
Setting registries revolve around mapping between these pins.  Arduino includes an array of pin descriptions.  The pin description structure is defined in WVariants.h:  
   
```
/* Types used for the table below */
typedef struct _PinDescription
{
  EPortType       ulPort ;
  uint32_t        ulPin ;
  EPioType        ulPinType ;
  uint32_t        ulPinAttribute ;
  EAnalogChannel  ulADCChannelNumber ; /* ADC Channel number in the SAM device */
  EPWMChannel     ulPWMChannel ;
  ETCChannel      ulTCChannel ;
  EExt_Interrupts ulExtInt ;
} PinDescription ;
```
[Arduino's attachInterrupt](https://github.com/arduino/ArduinoCore-samd/blob/master/cores/arduino/WInterrupts.c) executes this line to map the Arduino Pin into an external interrupt pin:
   
```
EExt_Interrupts in = g_APinDescription[pin].ulExtInt;
```  
If we use Arduino pin 12, this becomes ```g_APinDescription[12].ulExtInt```  
  
Looking at the PinDescription array in variant.cpp, entry 12 is:
```
 { PORTA, 19, PIO_TIMER_ALT, (PIN_ATTR_DIGITAL|PIN_ATTR_PWM|PIN_ATTR_TIMER_ALT), No_ADC_Channel, PWM0_CH3, TCC0_CH3, EXTERNAL_INT_3 }, // TCC0/WO[3]
```  
This mapping tells us that Arduino pin 12 is:
* PA19 to the m0
* External interrupt pin 3
* on Port A (I don't understand this to the point I should).
### Circuit python Pin Mapping
Taking a look at how the Arduino IDE handles pin mapping is helpful in understand Circuit python's pin mapping.  .../atmel-samd/boards/itsybitsy_m0_express/pins.c gives the mapping between the Circuit Python pin naming to the m0 pin name.  Following with the pin 12 as an example:  
  
```
{ MP_ROM_QSTR(MP_QSTR_D12), MP_ROM_PTR(&pin_PA19) },
```  
Based on our Arduino knowledge, we can safely say Circuit Python's mapping of D12 is identical to the Arduino's mapping of pin 12.  So what is Circuit Python's equivalent PinDescription structure?  Frankly, Circuit Python is "goopy" in my understanding.  I did find in .../peripherals/samd/samd21/pins.c:  
   
```
#if defined(PIN_PA19) && !defined(IGNORE_PIN_PA19)
PIN(PA19, EXTINT_CHANNEL(3), NO_ADC, NO_TOUCH,
    SERCOM(1, 3),
    SERCOM(3, 3),
    TC(3, 1),
    TCC(0, 3));
#endif
```  
which is identical to what we saw in the Arduino IDE's pin mapping.  i.e.: the external interrupt channel is 3.

At this point, I feel like I'm falling through a rabbit hole when it comes to this stuff....





