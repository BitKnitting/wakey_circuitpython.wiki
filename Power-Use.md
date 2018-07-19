Arduino program I ran is here....

* itsy bitsy m0 plugged into Mac's USB.  Dotstar fades in and out of green.
```
Voltage: 4.81V | Current: ~12.20 - ~12.90 mA | Power: 0.06 W
```
* in standby mode.  
```
Voltage: 5.02V | Current: ~1.70 - ~2.90 mA | Power: 0.01 W
```
* In standby mode, ```new_status_color(BLACK);```  
```
Voltage: 5.02V | Current: 1.70 mA | Power: 0.01 W
```
* same as above.  Dotstar turned off.
```
import board
import adafruit_dotstar
dot = adafruit_dotstar.DotStar(board.APA102_SCK, board.APA102_MOSI, 1, brightness=0.5)
dot[0]=0,0,0

Voltage: 4.83V | Current: 12.90 mA | Power: 0.06 W
```
Note: Expected less current when Dotstar turned off?  I think this has to do with turning on the Dotstar? Then I tried what Scott suggested: 
```
import supervisor
supervisor.set_rgb_status_brightness(0)
```
No change.  So not turning off power to LEDs.
* Using the c module I wrote:
```
import mymodule
mymodule.deep_sleep()

Voltage: 4.90V | Current: 8.00 mA | Power: 0.04 W
```


