Arduino program I ran is here....

* itsy bitsy m0 plugged into Mac's USB.  Dotstar fades in and out of green.
```
Voltage: 4.81V | Current: 12.20 mA | Power: 0.06 W
```
* same as above.  Dotstar turned off.
```
import adafruit_dotstar
dot = adafruit_dotstar.DotStar(board.APA102_SCK, board.APA102_MOSI, 1, brightness=0.5)

