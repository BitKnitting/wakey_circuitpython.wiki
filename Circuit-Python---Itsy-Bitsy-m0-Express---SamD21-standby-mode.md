# Glossary
* CP = Circuit Python
# Scenario
I am using Adafruit's ItsyBitsy m0 Express for my project.  It runs on a battery.  For the majority of the time, the CP code sits around. 
# Challenge
While it is sitting there, the code quickly gobbles up the battery's energy.  I have to recharge way too many times.
# Opportunity
Write a CP module extension in C that exposes a method that can put the Itsy Bitsy's SamD21G18A chip into standby (aka deep sleep) mode.  By doing so, the code gobbles up far less energy.  Far less energy consumption means I don't have to charge the battery as often.
# What to do
* Write the C code "goo" that maps CP method calls to C Functions.
* Write a C Function that initializes / configures the SamD21G18A to go into standby mode and wake up when an external interrupt occurs.  For example, a motion detector detects a motion and changes the voltage on one of the GPIO pins.
## C code "goo"