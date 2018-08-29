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
* Write the C code "goo" that maps CP method calls to C Functions.
* Write a C Function that initializes / configures the SamD21G18A to go into standby mode and wake up when an external interrupt occurs.  For example, a motion detector detects a motion and changes the voltage on one of the GPIO pins.
* Wrap the C Function within the C "goo".  
* Stuff the C "goo" with the function into the CP build.
* Use the function from within CP.
* Be kind.
# Grab a Copy of CP
I want to start with the latest stable release.  This is CircuitPython 3.0.1  (tag = 3.0.1, commit = 182a8d7)
* Make a repos folder on my Mac and cd into it.
* ```$ git clone https://github.com/adafruit/circuitpython.git```
* ```$ cd circuitpython```
* ```$ git fetch --all --tags --prune ``` ([from stackoverflow](https://stackoverflow.com/questions/35979642/how-to-checkout-remote-git-tag/35981459))
* ```$ git checkout tags/3.0.1 ```