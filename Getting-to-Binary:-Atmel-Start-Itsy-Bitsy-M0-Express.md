# Goal
Build and debug a C source project for the Itsy Bitsy M0 Express based on an Atmel Start project.  
  
On a Mac.
## Why
I am using a Itsy Bitsy M0 Express as an MCU learning platform.  I prefer Circuit Python over Arduino. 
 Circuit Python was missing modules I wanted to use.  An example is waking up from standby mode when an External Interrupt is triggered.  I thought (given my total lack of knowledge...) ... HOW HARD CAN IT BE?  If you are reading this, I hope the answer to this question MUCH LESS HARDER THANKS TO THIS PROJECT.  Also, learning stuff like this is like a vacation for the brain.  One where we see interesting stuff...like...oh...the MCU's registers...It is times like this where we ask ourselves REALLY?  LIKE VIEWING THE ITALIAN ALPS?  YOU SURE?  But I diverge.
# Why Start with Atmel Start
Atmel Start + the SamD21 datasheet are the best two tools to explore implementations of C Source for things like Waking up from standby mode when an External Interrupt is triggered.  The datasheet has all you need to know.  Unfortunately, what you need to know is littered in different sections.  The Atmel Start project gives us the steps we need to take to implement stuff like waking up from standby.
# What is Atmel Start
[Atmel Start ](http://start.atmel.com/) is a Web User Interface that lets us point-n-click together a C project + files to compile/link into a .elf file (e.g.: Makefile for the gcc toolchain).  The C project inserts the [ASF4 APIs](http://ww1.microchip.com/downloads/en/DeviceDoc/50002633A.pdf).  From Atmel: _”…the Atmel Software Framework, provides a rich set of proven drivers and code modules developed by experts to reduce customer design-time. It simplifies the usage of microcontrollers by providing an abstraction to the hardware through drivers and high-value middlewares. ASF is a free and open-source code library designed to be used for evaluation, prototyping, design, and production phases. The ASF4 driver architecture is built of three layers; HAL (Hardware Abstraction Layer), HPL (Hardware Proxy Layer), and HRI (Hardware Register Interface)._ 

# Create and Download
The steps are visual so I created a Youtube video that walks through what I did to create an Atmel Start project that will be the base for the C source to wake up on interrupt.  
[![AtmelStart wakey](https://i.ytimg.com/vi/s5FYCrAZQ1c/hqdefault.jpg?sqp=-oaymwEZCPYBEIoBSFXyq4qpAwsIARUAAIhCGAFwAQ==&rs=AOn4CLDiQotLEpvtnfH3Xd5fv4boCNXc5Q)](https://youtu.be/_6bRhZFfRKMKM "Atmel Start - wakey project")   
# Modify main.c
We need to add our callback.
```
static void cb_eic_extint3(void) {
}

int main(void) {
.....
   // Register EIC callback for EXTINT[3]
   ext_irq_register(PIN_PA19,cb_eic_extint3);
```
# IMPORTANT: Modify the .ld File
The ItsyBitsy_Atmel_Start/start_wakey/samd21a/gcc/gcc/samd21g18a_flash.ld must be modified to start code above the bootloader.  Change  ``` .text :``` to ```.text 0x2000:```
# Build The Binary
## Modifying the Makefile
### Run mm
Before we can build, we will modify the Makefile.  I wrote [mm.py](https://github.com/BitKnitting/wakey_circuitpython/blob/master/ItsyBitsy_Atmel_Start/Python_scripts/mm) to do this.  The first line:  
```
#!/anaconda3/bin/python  
```
gives the directive to interpret the rest through Python.  I place this file in ```/usr/local/bin```.  This makes mm available from any folder.  Keeping in mind I am new to the nuances of Make, the script shows what I needed to change to build correctly from the gcc folder with debugging options turned on.  

### Run make
The result will be something like:  
```
MacBook-Pro-3:gcc margaret$ ls
AtmelStart.bin	AtmelStart.elf	AtmelStart.lss	Makefile
AtmelStart.eep	AtmelStart.hex	AtmelStart.map	Makefile_old
```
YIPPEE!!!  ...On To Debugging...

