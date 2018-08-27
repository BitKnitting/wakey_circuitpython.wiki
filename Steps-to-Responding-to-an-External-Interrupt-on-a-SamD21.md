* Attach a [GCLK](http://microchipdeveloper.com/32arm:samd21-gclk-overview)  to the EIC peripheral.  
  
```
_gclk_enable_channel(EIC_GCLK_ID, CONF_GCLK_EIC_SRC);
```
TBD: Pick a lower power GCLK.  
  
*   Set up the GPIO pin (in this example we use PA19 which is tied to the EXT_INT3 channel).  

```
	// Set pin direction to input
	gpio_set_pin_direction(PA19, GPIO_DIRECTION_IN);

	gpio_set_pin_pull_mode(PA19,
	                       // <y> Pull configuration
	                       // <id> pad_pull_config
	                       // <GPIO_PULL_OFF"> Off
	                       // <GPIO_PULL_UP"> Pull-up
	                       // <GPIO_PULL_DOWN"> Pull-down
	                       GPIO_PULL_DOWN);

	gpio_set_pin_function(PA19, PINMUX_PA19A_EIC_EXTINT3);
```
Note: The code created through Atmel Start put the pull mode to OFF.  We change this to DOWN. This way, the voltage isn’t fluxuating between HIGH and LOW.  If it did, our interrupt would be triggered when we didn’t want it to be.    
* Configure the EIC peripheral to respond when a voltage change is applied to the pin (PA19 in this example).      
  * 	Start by turning off the EIC peripheral if it is currently running.    
```   
   hri_eic_wait_for_sync(EIC);
	// If the EIC module is running...
	if (hri_eic_get_CTRL_reg(EIC, EIC_CTRL_ENABLE)) {
		// Turn it off.
		hri_eic_write_CTRL_reg(EIC, 0);
		hri_eic_wait_for_sync(EIC);
	}
	//Reset the EIC module by setting the Software Reset bit
	hri_eic_write_CTRL_reg(EIC, EIC_CTRL_SWRST);
	hri_eic_wait_for_sync(EIC);    
```	

* Configure what voltage change we want to trigger the interrupt.  (e.g.: PA19).  We decide to  trigger the interrupt when the voltage rises from LOW to HIGH.  
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/Rising.png" alt="text" width=400></p> 