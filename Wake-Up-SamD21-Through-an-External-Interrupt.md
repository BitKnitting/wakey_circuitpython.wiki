So far we have:
* [Created a project with Atmel Start](https://github.com/BitKnitting/wakey_circuitpython/wiki/Getting-to-Binary:-Atmel-Start-Itsy-Bitsy-M0-Express)
* [Loaded the project (and some additional goodies like EmbSysRegView)](https://github.com/BitKnitting/wakey_circuitpython/wiki/Using-Eclipse-to-Debug) into Eclipse.
# The Goal
We'll add code to main.c that puts the SamD21 in standby mode.  To wake up the SamD21, a HIGH level is applied to one of the GPIO pins.
# The Code