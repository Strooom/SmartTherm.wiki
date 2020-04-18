I decided to keep the LM324, so the Junkers wouldn't be able to see any difference.
![new schematics](https://github.com/Strooom/SmartTherm/blob/master/docs/Schematics.JPG)
We take the signal from a PWM digital I/O,
use some plain, old transistor to go from 3.3V to 24V,
then we use the LM324 to make a low-pass filter, which converts the PWM into a nice DC voltage.

Note : I used an extra BC546 transistor to ensure that when there is no drive present on the input, that the output is 0DC. This ensures that when our microcontroller is down for some reason, the heater is shut down as well instead of going to 100% power.

The PWM frequency on the ESP8266 is 1 kHz (standard). 
With a 1uF/390K RC circuit, this is filtered to a nice and stable DC voltage, with very small ripple.