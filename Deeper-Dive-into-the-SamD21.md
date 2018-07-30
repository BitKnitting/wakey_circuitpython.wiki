I don't have a background in Embedded Systems.  After (what I consider to be) much mashing of teeth, I ended up getting an [ATSAMD21-XPRO](https://www.digikey.com/product-detail/en/microchip-technology/ATSAMD21-XPRO/ATSAMD21-XPRO-ND/4842693).  I wanted to use an Itsy Bitsy to build and create simple apps (sung to the tune of hello.c).  However, I kept tripping over incorrect Makefile settings, loading the .elf only to immediately go into sigtraps...  My goal was:
* learn more about the mcu used by the itsy bitsy
* stick with Atom for the editor.  I was finding Eclipse to be "all absorbing..." Atom was well...fun.  

... I decided it is easier to stabilize on the learning platform Atmel provides.  This way I could use the nifty "starter" projects on Atmel Start.  Below are the steps I took to debug a simple app.  

I assume you have stuff like the gcc cross-compiler toolchain installed....
# Getting to Blinky
## Install OpenOCD
__We will be using OpenOCD to debug.__ As [All About Circuits noted](https://www.allaboutcircuits.com/technical-articles/getting-started-with-openocd-using-ft2232h-adapter-for-swd-debugging/): _Open On-Chip Debugger (OpenOCD) is a free, open-source project that aims to provide debugging, in-system programming, and boundary scan using a debug adapter. The adapter is a hardware module that provides the right signals for the target to understand._


![openOCD block diagram](https://www.allaboutcircuits.com/uploads/articles/OpenOCD_Diag.png)

We’ll not only need the binaries, but also config files.  .cfg files tell openocd we’re planning to do all this fun on the Xplained Pro SamD21 (or other board…if that’s your fancy).   From [ONBOARDING WITH THE SAMR21 MCU ON OSX & UBUNTU](https://tessel.io/blog/100084265042/onboarding-with-the-samr21-mcu-on-osx-ubuntu):  
```
brew install openocd --HEAD
```  
at the Bash command line.
## Get the Config File Ready
Once we plug in the board, we’ll be running openocd starting with the [atmel_samd21_xplained_pro.cfg(https://github.com/arduino/OpenOCD/blob/master/tcl/board/atmel_samd21_xplained_pro.cfg).    

```
#
# Atmel SAMD21 Xplained Pro evaluation kit.
#

source [find interface/cmsis-dap.cfg]

# chip name
set CHIPNAME at91samd21j18

source [find target/at91samdXX.cfg]
```
### Config file location
I created a folder on my mac where i’ll try debugging some projects,e.g.:  
```
<nested path goo>/Learning_Stuff/embedded_systems/Xplained_first_look
```
I placed atmel_samd21_xplained_pro.cfg in this folder
## Check if opencd can Talk to Board
Ooh - does it work? does it work?    

```
$ openocd -f atmel_samd21_xplained_pro.cfg
Open On-Chip Debugger 0.10.0+dev-00488-g4896c83c (2018-07-28-06:01)
Licensed under GNU GPL v2
For bug reports, read
	http://openocd.org/doc/doxygen/bugs.html
Info : auto-selecting first available session transport "swd". To override use 'transport select <transport>'.
none separate
adapter speed: 400 kHz
cortex_m reset_config sysresetreq
Info : Listening on port 6666 for tcl connections
Info : Listening on port 4444 for telnet connections
Info : CMSIS-DAP: SWD  Supported
Info : CMSIS-DAP: FW Version = 01.1A.00FB
Info : CMSIS-DAP: Serial# = ATML2130021800029804
Info : CMSIS-DAP: Interface Initialised (SWD)
Info : SWCLK/TCK = 1 SWDIO/TMS = 1 TDI = 1 TDO = 1 nTRST = 0 nRESET = 1
Info : CMSIS-DAP: Interface ready
Info : clock speed 400 kHz
Info : SWD DPIDR 0x0bc11477
Info : at91saml21j18.cpu: hardware has 4 breakpoints, 2 watchpoints
Info : Listening on port 3333 for gdb connections
```
How about that…a YIPPEE!!!! MOMENT…You have those moments too - the ones where stuff you are doing seems to well…_seems_ to work… :-)
# Get a C Source Project
We’ll grab our first project from [the Atmel START page](http://start.atmel.com/).  
* Create New Project  
* Choose SAM D21 Xplained Pro  
* Create New Project  
* Export Project  
* Choose Makefile (standalone)  
* (optionally) change the name of the project (e.g.: I used AtomStart  
* change AtomStart.atzip to AtomStart.zip (and we ask ourselves - why is the “default” file extension .atzip?)    
* Unzip within our project folder we started for the OpenOCD atmel config file.  e.g.:    
  
```
<nested path goo>/Learning_Stuff/embedded_systems/Xplained_first_look/AtomStart
```
# Modify the Makefile
## Correct Paths
Ugh.. I'm just learning the make.  Very powerful.  But it will take time to be fluent!  The challenge was the auto generated makefile that Atmel puts into the gcc folder doesn't work without tweaks.  I ended up running from the gcc folder and made the following changes:
* Where the vpath statements are, I added:  
  
```
vpath % ../
vpath %.o ../
```  
* Modified:   
  
```
 %.o: %.c
	@echo Building file: $<
	@echo ARM/GNU C Compiler
	$(QUOTE)arm-none-eabi-gcc$(QUOTE) -x c -mthumb -DDEBUG -Os -ffunction-sections -mlong-calls -g3 -Wall -c -std=gnu99 \
-D__SAMD21J18A__ -mcpu=cortex-m0plus  \
-I"../" -I"../config" -I"../examples" -I"../hal/include" -I"../hal/utils/include" -I"../hpl/core" -I"../hpl/dmac" -I"../hpl/gclk" -I"../hpl/pm" -I"../hpl/port" -I"../hpl/sysctrl" -I"../hpl/systick" -I"../hri" -I"../" -I"../CMSIS/Include" -I"../samd21a/include"  \
-MD -MP -MF "$(@:%.o=%.d)" -MT"$(@:%.o=%.d)" -MT"$(@:%.o=%.o)"  -o "$@" "$<"
	@echo Finished building: $< 
```  
to:   
  
```
%.o: %.c
	@echo Building file: $<
	@echo ARM/GNU C Compiler
	$(QUOTE)arm-none-eabi-gcc$(QUOTE) -x c -mthumb -DDEBUG -Os -ffunction-sections -mlong-calls -g3 -Wall -c -std=gnu99 \
-D__SAMD21J18A__ -mcpu=cortex-m0plus  \
-I"../" -I"../config" -I"../examples" -I"../hal/include" -I"../hal/utils/include" -I"../hpl/core" -I"../hpl/dmac" -I"../hpl/gclk" -I"../hpl/pm" -I"../hpl/port" -I"../hpl/sysctrl" -I"../hpl/systick" -I"../hri" -I"../" -I"../CMSIS/Include" -I"../samd21a/include"  \
-MD -MP -MF "../$(@:%.o=%.d)" -MT"../$(@:%.o=%.d)" -MT"../$(@:%.o=%.o)"  -o "../$@" "$<"
	@echo Finished building: $<
```
ie.: note the -MD -MP line - changes to the file path -> added ../ in 3 places.
* Modified each string in OBJS_ARGS to start with ../ ... I couldn't figure a more elegant way given resolution:  
  
```
$(QUOTE)arm-none-eabi-gcc$(QUOTE) -o $(OUTPUT_FILE_NAME).elf $(OBJS_AS_ARGS) -Wl,--start-group -lm -Wl,--end-group -mthumb \
-Wl,-Map="$(OUTPUT_FILE_NAME).map" --specs=nano.specs -Wl,--gc-sections -mcpu=cortex-m0plus \
```
Takes in the list of strings (OBJS_AS_ARGS)...I didn't see a way to prepend ../ to each entry in the list of strings.  Oh well. 
* Optimize for debuggng
We’ll change -g3 to -ggdb  (NOTE:  I found [a redhat page](https://access.redhat.com/documentation/en-US/Red_Hat_Enterprise_Linux/4/html/Using_the_GNU_Compiler_Collection/debugging-options.html) that describes the -ggdb option).
# Give Debugging the Extra Oomph
I wasn’t able to put breakpoints within the code unless the source included GCC #pragma statements.  i.e.:   
  
```
#include <atmel_start.h>
#pragma GCC push_options
#pragma GCC optimize ("O0")
int main(void)
{
	/* Initializes MCU, drivers and middleware */
	atmel_start_init();

	/* Replace with your application code */
	while (1) {
	}
}
#pragma GCC pop_options
```
Notice how the code is surrounded by GCC pragma statements.  

	
	  

# Start Debugging
## Making it Easier with .gbinit
I made a simple .gbinit file and put it in the folder where the .elf file is located:  
  
 ```
target extended-remote:3333
mon reset
load
```
* ```target extended-remote:3333``` - connect the GDB client with the OpenOCD GDB Server.
* ```mon reset``` - resets GDB client’s mode…by default this is run.
*  ```load``` -  transfer .elf (the binary) onto the XPlained Pro board.
  
We’ll need two terminal windows.  One for the GDB Server and one for the client.  
## First Terminal Window
For the server, open a terminal window at the folder where the projects are located.  In my case I created the folder ```Xplained_first_look```.  This is where our config file is located.  Start up the GDB server:  
  
```
 $openocd -f atmel_samd21_xplained_pro.cfg
 ```
 ## Second Terminal Window
 The second terminal window is where we’ll run the debug client.  I go into the project’s gcc folder since this is where the .elf file is located, e.g.: Xplained_first_look/AtomStart/gcc  
 
 ```
 $ arm-none-eabi-gdb AtmelStart.elf
 ```
Assuming .gdbinit can be found, we are now connected to the OpenOCD GDB Server on the Xplained Pro and ready to set breakpoints.  Let the fun begin? continue?
   



