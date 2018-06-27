I want to add C functions as a Python module. I am using an Itsy Bitsy m0 Express.
The makefile is located in [ports/atmel-samd](https://github.com/adafruit/circuitpython/tree/master/ports/atmel-samd).
# Test 1
For this test, I want to follow the steps to add a module that is outlined in [the Micropython documentation](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html).  What I will try is to extend [the rtc module that is in the circuitpython build](https://github.com/adafruit/circuitpython/tree/master/ports/atmel-samd/common-hal/rtc).