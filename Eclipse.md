
* [Tutorial: Create a Blinky ARM test project](https://gnu-mcu-eclipse.github.io/tutorials/blinky-arm/)
  * Downloaded [GNU MCU Eclipse ARM Embedded GCC v7.3.1-1.1](https://github.com/gnu-mcu-eclipse/arm-none-eabi-gcc/releases).  Did [manual install](https://gnu-mcu-eclipse.github.io/toolchain/arm/install/)
  * Installed 
  * Had GDB, JLINK stuff.  So only installed [GNU MCU Eclipse plug-in](https://gnu-mcu-eclipse.github.io/plugins/install/). The version I installed: ``` chmod -R -w "${HOME}"/opt/gnu-mcu-eclipse/arm-none-eabi-gcc/7.3.1-1.1-20180724-0637```
  * [install CMSIS goo](https://gnu-mcu-eclipse.github.io/plugins/packs-manager/)

itsy bitsy m0 express has a samd21, 48MHz clock, 256KB Flash, 32KB Ram

GCC ARM is located in /usr/local/gcc-arm-none-eabi-4_9-2015q1  .  For now since it seems to work, I'm not going to update.