I want to add C functions as a Python module. I am using an Itsy Bitsy m0 Express.
The makefile is located in [ports/atmel-samd](https://github.com/adafruit/circuitpython/tree/master/ports/atmel-samd).
# Build Circuit Python
The first thing I did was to follow [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  Things I did differently:
* Forked the version of circuitpython tagged 3.0.0-rc.0 .  I wanted to start with the latest release candidate of circuitpython 3.  After this, I cloned to a local copy and then ran ```git submodule update --init --recursive``` as Dan documented.
* Used the instructions located [here](https://learn.adafruit.com/adafruit-feather-m0-express-designed-for-circuit-python-circuitpython/uf2-bootloader-details) to replace the bootloader.

# Test 1 - Repro "Adding a Module"

The code I used/modified for these tests are located [here](https://github.com/BitKnitting/wakey_circuitpython).

For this test, I want to follow the steps to add a module that is outlined in [the Micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html). I closely followed the steps.  I did not do the step about modifying the esp8266.ld file. 

I created the mymodule.c file within the atmel-samd/mymodule directory I created. The only difference was the include files.  The copy/pasted the include files from rtc's __init__.c:
```
#include "py/obj.h"
#include "py/runtime.h"
```
instead of the include files used in the doc.

I then modified the atmel-samd makefile to include mymodule.c as described in the doc.

Now...on to making the firmware.uf2 file...  
To make the uf2, the make command takes in the name of the board.  I found names that can be used at circuitpython/circuitpython/ports/atmel-samd/boards:
```
arduino_zero
circuitplayground_express
circuitplayground_express_crickit
feather_m0_adalogger
feather_m0_basic
feather_m0_express
feather_m0_express_crickit
feather_m0_rfm69
feather_m0_rfm9x
feather_m0_supersized
feather_m4_express
gemma_m0
itsybitsy_m0_express
itsybitsy_m4_express
metro_m0_express
metro_m4_express
pirkey_m0
trinket_m0
trinket_m0_haxpress
ugame10
```
## Test 1A: No Functions
YIPPEE! The first test that does not include any functions worked!
## Test 1B: With Function
Note: From what I can tell, modifying ```qstrdefsport.h``` is no longer needed.  I ignored this step...and...
```
>>> import mymodule
>>> dir(mymodule)
['__name__', 'hello']
>>> mymodule.hello()
Hello world!
```
YIPPEE!!!!!


What I will try is to extend [the rtc module that is in the circuitpython build](https://github.com/adafruit/circuitpython/tree/master/shared-bindings/rtc).