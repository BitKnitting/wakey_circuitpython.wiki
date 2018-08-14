# Goal
Call the [zzz() function](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-up-SamD21-Through-an-Interrupt#go-to-sleep) from Circuit Python.
# Steps 
* Be able to build Circuit Python + code that supports the EIC (External Interrupt Controller)
# Build Circuit Python + EIC code
I'll need:
* Circuit Python source code
* External Interrupt code that does what is done in the [Wake Up SamD21 Through an Interrupt code](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-up-SamD21-Through-an-Interrupt).
## Circuit Python source code
I followed [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  I want to make changes so I forked the project from ```https://github.com/adafruit/circuitpython.git```   
``` 
$ MacBook-Pro-3:wakey_circuitpython margaret$ mkdir circuitpython
$ MacBook-Pro-3:wakey_circuitpython margaret$ cd circuitpython
$ MacBook-Pro-3:circuitpython margaret$ git submodule add https://github.com/BitKnitting/circuitpython.git  
MacBook-Pro-3:circuitpython margaret$ git submodule update --init --recursive

```
## External IRQ Driver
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
