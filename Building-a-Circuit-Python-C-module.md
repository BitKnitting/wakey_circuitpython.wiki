# Goal
Call the [zzz() function](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-up-SamD21-Through-an-Interrupt#go-to-sleep) from Circuit Python.
# Resources
* [samd21 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/40001882A.pdf)
* The [micropython documentation has an excellent section](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html) on writing a module.  If you are following along, you'll want to understand/follow the steps outlined.
* Follow [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  This gets a fork of the CircuitPython source on our local machine.
* [Debugging the SAMD21 with GDB](https://learn.adafruit.com/debugging-the-samd21-with-gdb/overview)
# Steps 
* Get a local copy of Circuit Python (CP) 3.0
* Create Wakey CP module
# Circuit Python source code
I followed [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  I want to make changes so I forked and cloned the project from ```https://github.com/adafruit/circuitpython.git```  within a folder OUTSIDE of the wakey_circuitpython repo.  After much head banging, it became clear there was knowledge I did not have on how to use submodules in order to next repos.  Nesting repos became a GREATER challenge because circuitpython is built on many (many) submodules.  I'm leaving gaining a better understanding of git submodules for another day.

# Create Wakey CP Module
* Add entries Into mpconfigport.h
* Add C code
## mpconfigport.h entries
The file needs to be evolved to include info on our module.  Add:  
```
extern const struct _mp_obj_module_t usb_hid_module;
extern const struct _mp_obj_module_t wakey_module;
```
And:  
```
    { MP_OBJ_NEW_QSTR(MP_QSTR_usb_hid),(mp_obj_t)&usb_hid_module }, \
    { MP_OBJ_NEW_QSTR(MP_QSTR_wakey),(mp_obj_t)&wakey_module }, \
    TOUCHIO_MODULE \
    EXTRA_BUILTIN_MODULES  
```
### Code To Go From circuitpython to C  
A really great explanation of this is given in [the micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html).  The bottom part of [```wakey.c```](https://github.com/BitKnitting/circuitpython/blob/master/ports/atmel-samd/wakey.c) has most of the wrapping needed to build a Python module:    
```
// zzz() takes in the (CircuitPython) pin
// that will be configured to wake up the mo from standby
// mode when...
STATIC MP_DEFINE_CONST_FUN_OBJ_1(zzz_obj, zzz);

/*
* Wakey module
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
### Code To Configure External Interrupt and set SamD21 Into Standby
The zzz() function is an evolution of the code used in [Wake Up SamD21 Through An External Interrupt](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-Up-SamD21-Through-an-External-Interrupt).
Steps:  
* Map circuitpython pin to SamD21 pin structure
* Configure the callback
* Configure the EIC
* go to sleep
### Pin Mapping
Through these lines:  
  
```
  mcu_pin_obj_t *pin = MP_OBJ_TO_PTR(pin_in);
  digitalio_digitalinout_obj_t int_pin;
  common_hal_digitalio_digitalinout_construct(&int_pin, pin);
```
A pin referenced from circuitpython gets mapped into a structure that has pin info we'll need to configure the EIC.  For example, here are the Itsy Bitsy CP pins:  
```
>>> dir(board)
['D0', 'RX', 'D1', 'TX', 'D2', 'D3', 'D4', 'D5', 'D6', 'D7', 'D8', 'D9', 'D10', 'D11', 'D12', 'D13', 'L', 'A0', 'A1', 'A2', 'A3', 'A4', 'A5', 'MOSI', 'MISO', 'SCK', 'SCL', 'SDA', 'APA102_MOSI', 'APA102_SCK', 'I2C', 'SPI', 'UART']  
```

  
```
## Module Code

The easiest way to add our feature is to use Atmel's External Interrupt driver code.  This code is not included within circuitpython's ASF4 code.  
### Missing Files
To figure out what files are added in support of the EIC driver, I:
* created two Atmel Start projects. One project did not include the External IRQ driver.  The other did.
* downloaded the two projects into a folder and unzipped.
* ran ```diff -rq stark external_IRQ``` 

```
Files stark/AtmelStart.gpdsc and external_IRQ/AtmelStart.gpdsc differ
Files stark/armcc/Makefile and external_IRQ/armcc/Makefile differ
Files stark/atmel_start_config.atstart and external_IRQ/atmel_start_config.atstart differ
Only in external_IRQ/config: hpl_eic_config.h
Files stark/config/peripheral_clk_config.h and external_IRQ/config/peripheral_clk_config.h differ
Files stark/driver_init.c and external_IRQ/driver_init.c differ
Files stark/driver_init.h and external_IRQ/driver_init.h differ
Files stark/examples/driver_examples.c and external_IRQ/examples/driver_examples.c differ
Files stark/examples/driver_examples.h and external_IRQ/examples/driver_examples.h differ
Files stark/gcc/Makefile and external_IRQ/gcc/Makefile differ
Only in external_IRQ/hal: documentation
Only in external_IRQ/hal/include: hal_ext_irq.h
Only in external_IRQ/hal/include: hpl_ext_irq.h
Only in external_IRQ/hal/src: hal_ext_irq.c
Only in external_IRQ/hpl: eic
```
* Copied ```hal_ext_irq.h```, ```hpl_ext_irq.h``` to ```.../circuitpython/ports/atmel-samd/asf4/samd21/hal/include```
* Copied ```hal_ext_irq.c``` to ```.../circuitpython/ports/atmel-samd/asf4/samd21/hal/src```
* Copied the ```eic``` folder inside the ```hpl`` folder: ```.../circuitpython/ports/atmel-samd/asf4/samd21/hpl```
### Makefile
* Added ``` -Iasf4/$(CHIP_FAMILY)/hpl/eic \``` to ```INC``` variable.
* Added ```hal/src/hal_ext_irq.c \``` to ```SRC_ASF``` variable.
* Added ```hpl/eic/hpl_eic.c \``` to ```SRC_ASF``` variable.
### Test Make
