# Glossary
* CP = Circuit Python
# Resources
* [samd21 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/40001882A.pdf)
* The [micropython documentation has an excellent section](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html) on writing a module.  If you are following along, you'll want to understand/follow the steps outlined.
* Follow [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  This gets a fork of the CircuitPython source on our local machine.
* [Debugging the SAMD21 with GDB](https://learn.adafruit.com/debugging-the-samd21-with-gdb/overview)
# Scenario
I am using Adafruit's ItsyBitsy m0 Express for my project.  It runs on a battery.  For the majority of the time, the CP code sits around. Every once and awhile - about twice a day - a motion detector sets off an interrupt.  The CP code does a few things, then goes back to waiting around.  Frankly, a pretty easy (potentially boring) job.  Perfect for the ItsyBitsy...  unfortunately ...
# Challenge
While it is sitting there, the code quickly gobbles up the battery's energy.  Its as if the code is constantly running on a treadmill, going nowhere, but depleting all energy.  This means I have to recharge, and recharge, and recharge, and recharge....the battery.  Recharging is work I want to avoid.  But ... challenges bring opportunities ...
# Opportunity
Write a CP module extension in C that exposes a method that can put the Itsy Bitsy's SamD21G18A chip into standby (aka deep sleep) mode.  By doing so, the code gobbles up far less energy.  Far less energy consumption means I don't have to charge the battery as often.
# What to do
Our goal is to get the following CP to work:  
```
import board
import wakey
wakey.zzz(board.D12)
```
The zzz function will config the EIC to wake up when an interrupt happens on D12.
* Write the C code "goo" that maps CP method calls to C Functions.
* Write a C Function that initializes / configures the SamD21G18A to go into standby mode and wake up when an external interrupt occurs.  For example, a motion detector detects a motion and changes the voltage on one of the GPIO pins.
* Wrap the C Function within the C "goo".  
* Stuff the C "goo" with the function into the CP build.
* Use the function from within CP.
* Be kind.
# Grab a Copy of CP
I want to start with the latest stable release.  This is CircuitPython 3.0.1  (tag = 3.0.1, commit = 182a8d7)
* Make a repos folder on my Mac and cd into it.
* ```$ $   git clone --recursive -j8 https://github.com/adafruit/circuitpython.git ```
* ```$ cd circuitpython```
* ```$ git checkout tags/3.0.1 ```  
After doing this and attempting to build, I got:  
```
$ make BOARD=itsybitsy_m0_express DEBUG=1
Use make V=1, make V=2 or set BUILD_VERBOSE similarly in your environment to increase build verbosity.
/bin/sh: tools/gen_usb_descriptor.py: Permission denied
make: *** [autogen_usb_descriptor.intermediate] Error 126  
```
To overcome this, I:  
```
$ git fetch https://github.com/adafruit/circuitpython.git pull/1123/head:pr_112
From https://github.com/adafruit/circuitpython
 * [new ref]             refs/pull/1123/head -> pr_112
$  git checkout pr_112
```
At this point, I had modified the Makefile and mpconfigport.h files:  
```
error: Your local changes to the following files would be overwritten by checkout:
	ports/atmel-samd/Makefile
	ports/atmel-samd/mpconfigport.h
Please commit your changes or stash them before you switch branches.
```
So I stashed them... I mention this here because I hadn't used ```git stash``` before.
# Write the C module "goo"
[The micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html) gives an excellent tutorial/intro on what to do.  I call my module ```wakey.c```:  
```
STATIC mp_obj_t zzz(mp_obj_t pin_in) {
  // TBD: Here is where we write the C code that initializes/configs the EIC and puts the SamD21 to sleep.
  // TBD: A callback that gets executed when an interrupt happens on the pin_in.
  return mp_const_none;
}
// zzz() takes in the (CircuitPython) pin
// that will be configured to wake up  from standby
// mode when...
STATIC MP_DEFINE_CONST_FUN_OBJ_1(zzz_obj, zzz);

/*
* Wakey module has function zzz 
*/
// Dictionary of globals
STATIC const mp_map_elem_t wakey_module_globals_table[] = {
    { MP_OBJ_NEW_QSTR(MP_QSTR___name__), MP_OBJ_NEW_QSTR(MP_QSTR_Wakey) },
    { MP_OBJ_NEW_QSTR(MP_QSTR_zzz), (mp_obj_t)&zzz_obj },
};
STATIC MP_DEFINE_CONST_DICT(wakey_module_globals, wakey_module_globals_table);
// Define the module
const mp_obj_module_t wakey_module = {
    .base = { &mp_type_module },
    .globals = (mp_obj_dict_t*)&wakey_module_globals,
};
```
# Write the C Function
Now that we have the Python module wrapper code written, on to writing zzz().
```
STATIC mp_obj_t zzz(mp_obj_t pin_in) {
  assert_pin(pin_in,false);
  // We need the GPIO pin mapping as the SamD21 sees it (in the data sheet) along with 
  // the EIC channel.  The mcu_pin_obj_t has pin.number and pin.extint_channel - just what we need.
  mcu_pin_obj_t *pin = MP_OBJ_TO_PTR(pin_in);
  config_EIC(pin->number,pin->extint_channel);
```
## Configure the EIC
```
void config_EIC(uint8_t pin,uint8_t channel) {

  // Configure the GPIO
  gpio_set_pin_direction(pin, GPIO_DIRECTION_IN);
  gpio_set_pin_pull_mode(pin,GPIO_PULL_DOWN);
  gpio_set_pin_function(pin, GPIO_PIN_FUNCTION_A);

  // Configure the EIC registers
  
  // The first one we'll configure is the WAKEUP register.  Let the SamD21 know we want to be woken
  // up when an interrupt happens on this pin.
  uint32_t extint_mask = 1 << channel;
  EIC->WAKEUP.reg |= extint_mask;

  // We'll start using functions CP graciously provides for external interrupts to "simplify" setting
  // EIC registers and the callback.  

  // Let's configure how we want the interrupt to be triggered.  We'll set it to trigger when the
  // voltage rises from LOW to HIGH.
  // (see ports/atmel-samd/peripherals/samd/external_interrupts.c)

  turn_on_eic_channel(channel,EIC_CONFIG_SENSE0_RISE_Val,EIC_HANDLER_WAKEY); 

  // Note: EIC_HANDLER_WAKEY identifies our callback function to the system-wide EIC interrupt handler, 
  // EIC_Handler() (see ports/atmel-samd/peripherals/samd/samd21/external_interrupts.c)
  // We need to let external_interrupt_handler() know about wakey_interrupt_handler(uint8_t channel) 
  // (see ..peripherals/samd/external_interrupts.c)
  // ALSO - turn_on_eic_channel() calls turn_on_cpu_interrupt().  This function lets NVIC know to keep
  // an eye out for traffic coming in from the EIC.

  // Enable the Interrupt.
  hri_eic_set_INTEN_reg(EIC, extint_mask);

  // Associate the clock with the EIC and set the CTRL bit to Enable.
  turn_on_external_interrupt_controller();

```
Couple of "OH - that's how it's done":
* The EIC_Handler
   * startup_samd21.c identifies as ```*pfnEIC_Handler = (void *)EIC_Handler```
   * EIC_Handler function is defined in ```peripherals/samd/samd21/external_interrupts.c```
   * EIC_Handler calls the ```external_interrupt_handler``` which is a different c source than the step above.  This ```external_interrupts.c``` is located one folder up at ```peripherals/samd/external_interrupts.c```
   * The ```external_interrupt_handler``` needs to be modified to call back our call back function, e.g.:  
```
void external_interrupt_handler(uint8_t channel) {
    uint8_t handler = channel_handler[channel];
    if (handler == EIC_HANDLER_PULSEIN) {
        pulsein_interrupt_handler(channel);
    } else if (handler == EIC_HANDLER_INCREMENTAL_ENCODER) {
        incrementalencoder_interrupt_handler(channel);
    } else if (handler == EIC_HANDLER_WAKEY) {
        wakey_interrupt_handler(channel);
    }
    EIC->INTFLAG.reg = (1 << channel) << EIC_INTFLAG_EXTINT_Pos;
} 
```
## Put the SamD21 into standby mode
```
void time_to_sleep(void){
  __DSB(); // Complete any pending buffer writes.
  SCB->SCR |= SCB_SCR_SLEEPDEEP_Msk;
  __WFI();
}
```
## Handle Wake Up
When the CPU wakes up, CP will get a call to ```EIC_Handler```.  Earlier, we had tied in our callback function:  
```
// Callback
void wakey_interrupt_handler(uint8_t channel) {

  volatile uint32_t flags = hri_eic_read_INTFLAG_reg(EIC) & hri_eic_read_INTEN_reg(EIC);
  hri_eic_clear_INTFLAG_reg(EIC, flags); 
}
```