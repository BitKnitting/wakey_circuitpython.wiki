# Goal
Call the [zzz() function](https://github.com/BitKnitting/wakey_circuitpython/wiki/Wake-up-SamD21-Through-an-Interrupt#go-to-sleep) from Circuit Python.
# Stuff I'll need
* Circuit Python source code

# Circuit Python source code
I followed [Dan Halbert's "Build CircuitPython" tutorial](https://learn.adafruit.com/building-circuitpython/build-circuitpython).  I want to make changes so I forked the project from ```https://github.com/adafruit/circuitpython.git```.  I created a submodule of the forked CP code within my git project: ``` git submodule add https://github.com/BitKnitting/circuitpython.git```  
   
```
$ git status
On branch master
Your branch is up-to-date with 'origin/master'.

Changes to be committed:
  (use "git reset HEAD <file>..." to unstage)

	new file:   .gitmodules
	new file:   circuitpython

$ cat .gitmodules
[submodule "circuitpython"]
	path = circuitpython
	url = https://github.com/BitKnitting/circuitpython.git
```