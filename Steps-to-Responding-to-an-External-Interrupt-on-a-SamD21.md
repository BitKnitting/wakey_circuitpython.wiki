In these steps, I use a mixture of ASF 4 APIs and CMSIS APIs.  Whatever was easiest/made the most sense.  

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

* Configure what voltage change we want to the interrupt to be triggered.  (e.g.: PA19).  We decide to  trigger the interrupt when the voltage rises from LOW to HIGH.  
<p align="center"><img src="https://github.com/BitKnitting/wakey_circuitpython/blob/master/images/Rising.png" alt="text" width=400></p>     
    
```
	/*
	 * Set the interrupt to trigger when the the voltage rises from LOW to HIGH.
	 */
	uint8_t config_index = PIN_PA19A_EIC_EXTINT_NUM / 8;
	uint8_t position = (PIN_PA19A_EIC_EXTINT_NUM % 8) * 4;
        // First clear the CONFIG register (in this case CONFIG0).
	EIC->CONFIG[config_index].reg &=~ (EIC_CONFIG_SENSE0_Msk << position);
        // Then set to rising.
	EIC->CONFIG[config_index].reg |= EIC_CONFIG_SENSE0_RISE_Val << position;
```	
* Set up the Interrupt to be triggered from ```standby mode```.  
```
        /* Configure the EIC so that the SamD21 will wake up from standby
         * when the external interrupt assigned to PA19 is triggered.
         */
	uint32_t extint_mask = 1 << PIN_PA19A_EIC_EXTINT_NUM;
	EIC->WAKEUP.reg |= extint_mask;  
```
Note: the external interrupt channel for PA19 is 3.

* Enable the Interrupt.
```
EIC->INTENSET |= extint_mask;
```  
* Turn the EIC peripheral back on.  
```
hri_eic_set_CTRL_ENABLE_bit(EIC);
```
  
* Config the NVIC to let traffic from the EIC peripheral through to the CPU.  
```
	/* Let the NVIC know the EIC will be communicating with it
	 */
	NVIC_DisableIRQ(EIC_IRQn);
	NVIC_ClearPendingIRQ(EIC_IRQn);
	NVIC_EnableIRQ(EIC_IRQn);
```
* Set up the callback to be called by the CPU when the interrupt is triggered.  
When our code is told that a rising voltage was applied to our pin (e.g.: PA19), the CPU goes to the EIC Interrupt handler.  The samd21g18a.h file points out the name of this function is ```void EIC_Handler(void)```.  
The Atmel Start code for this that is automatically generated is a lot of goop.  To simplify, we go to the ```EIC_Handler()``` function in ```hpl_eic.c``` and simplify...
* Clear the interrupt flag
The SamD21 datasheet notes (21.6.6) _The interrupt request remains active until the interrupt flag is cleared._ Clear the interrupt flag in the interrupt flag status register.  
```
EIC->INTFLAG &= ~(1 << extint_mask);  
```
Also, clear the pending interrupt.  
```
// Tell NVIC to let traffic from the EIC module through.
	NVIC_DisableIRQ(EIC_IRQn);
	NVIC_ClearPendingIRQ(EIC_IRQn);
	NVIC_EnableIRQ(EIC_IRQn);
```  
Note: Clearing the pending interrupt wasn't done in the Atmel Start example.  It is probably not needed.  I did this based on the contents of an [external interrupt training video](https://youtu.be/uKwD3JuRWeA?t=711)

