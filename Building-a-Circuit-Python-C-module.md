# Goal
Call the [zzz() function](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-up-SamD21-Through-an-Interrupt#go-to-sleep) from Circuit Python.
# Resources
* [samd21 datasheet](http://ww1.microchip.com/downloads/en/DeviceDoc/40001882A.pdf)
* The [micropython documentation has an excellent section](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html) on writing a module.  If you are following along, you'll want to understand/follow the steps outlined.
* Follow [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  This gets a fork of the CircuitPython source on our local machine.
* [Debugging the SAMD21 with GDB](https://learn.adafruit.com/debugging-the-samd21-with-gdb/overview)
# Steps 
* Fork Circuit Python (CP)
* Create Wakey CP module
# Circuit Python source code
I followed [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  I want to make changes so I forked the project from ```https://github.com/adafruit/circuitpython.git```   
``` 
$ MacBook-Pro-3:wakey_circuitpython margaret$ mkdir circuitpython
$ MacBook-Pro-3:wakey_circuitpython margaret$ cd circuitpython
$ MacBook-Pro-3:circuitpython margaret$ git submodule add https://github.com/BitKnitting/circuitpython.git  
MacBook-Pro-3:circuitpython margaret$ git submodule update --init --recursive

```
# Create Wakey CP Module
## Wakey Code
The Wakey code is an evolution of the code used in [Wake Up SamD21 Through An External Interrupt](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-Up-SamD21-Through-an-External-Interrupt).
### Code To Go From CP to C
A really great explanation of this is given in [the micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html).  The bottom part of ```wakey.c```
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
