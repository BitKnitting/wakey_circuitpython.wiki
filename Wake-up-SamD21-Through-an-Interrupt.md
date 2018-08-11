# Goal
Press a button to wake up the SamD21 from standby mode.  We’ll use the SamD21 XPlained Pro.  

By completing this exploration, we gain more context and insight into:  
* How Atmel Start is used to jump start programming an Atmel Chip - like the SamD21 - in C.  
* Atmel’s recommended steps to wake up a SamD21 from standby mode through an interrupt.
## Get Going with Atmel Start
[Atmel Start ](http://start.atmel.com/) is a Web User Interface that lets us point-n-click together a C project + files to compile/link into a .elf file (e.g.: Makefile for the gcc toolchain).  The C project inserts the [ASF4 APIs](http://ww1.microchip.com/downloads/en/DeviceDoc/50002633A.pdf).  From Atmel: _”…the Atmel Software Framework, provides a rich set of proven drivers and code modules developed by experts to reduce customer design-time. It simplifies the usage of microcontrollers by providing an abstraction to the hardware through drivers and high-value middlewares. ASF is a free and open-source code library designed to be used for evaluation, prototyping, design, and production phases. The ASF4 driver architecture is built of three layers; HAL (Hardware Abstraction Layer), HPL (Hardware Proxy Layer), and HRI (Hardware Register Interface)._ 
### Get Initial Code
I thought it easiest to record a video of how I got to our starting code.  [![AtmelStart wakey](https://i.ytimg.com/vi/s5FYCrAZQ1c/hqdefault.jpg?sqp=-oaymwEZCPYBEIoBSFXyq4qpAwsIARUAAIhCGAFwAQ==&rs=AOn4CLDiQotLEpvtnfH3Xd5fv4boCNXc5Q)](https://youtu.be/s5FYCrAZQ1c "Atmel Start - wakey project")
Getting a project up and running with Atmel Start was a big _“OH…*THAT’S* How it’s done!”_
## Compiling and Linking
I wanted to use the gcc toolchain. I downloaded the project with a makefile.  Getting the Makefile to build the .elf was a bit of a challenge.  I wrote a python script - [mm.py](https://github.com/BitKnitting/wakey_circuitpython/blob/master/deep_dive_samd21/Python_scripts/mm):
* Took off the .py extension (i.e.: script starts with #!).
* Copied to /usr/local/bin (i.e.: in PATH).
* Copied over a [.gdbinit](https://github.com/BitKnitting/wakey_circuitpython/blob/master/deep_dive_samd21/Python_scripts/.gdbinit) file that helps with gdb debugging.
I then run it within the gcc folder where the .elf file is built.  I think (OK, I hope) what is going on is self-explanatory.