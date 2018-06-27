I want to add C functions as a Python module. I am using an Itsy Bitsy m0 Express.
The makefile is located in [ports/atmel-samd](https://github.com/adafruit/circuitpython/tree/master/ports/atmel-samd).
# Test 1
For this test, I want to follow the steps to add a module that is outlined in [the Micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html).  What I will try is to extend [the rtc module that is in the circuitpython build](https://github.com/adafruit/circuitpython/tree/master/shared-bindings/rtc).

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
