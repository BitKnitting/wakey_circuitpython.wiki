I wrote the LowPower module for CircuitPython so that I can put the Itsy Bitsy m0 Express into standby mode and then wake up through an external interrupt.  My goal is to extend the battery life of a gardening device I am building.  
  
The LowPower module was coded as a way to learn how to write a CircuitPython module extension.  I ended up implementing a ```sleep()``` function instead of thinking through implementing a Python class or how sleeping and then waking up through an interrupt or an alarm should fit within CircuitPython's module/class structure.  
# Writing a Python Module in C
## Resources
* The [micropython documentation has an excellent section](http://micropython-dev-docs.readthedocs.io/en/latest/adding-module.html) on writing a module.
* The CircuitPython source.
