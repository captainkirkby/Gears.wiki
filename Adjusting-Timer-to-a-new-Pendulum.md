The microcontroller needs to have enough time and memory to capture an entire swing AND transmit it over USB.  So for pendulums of varying periods and swing angles, the software must be adjusted to ensure that even on the slowest swing, the entire swing waveform is transmitted.  We have three things we can change to achieve this

 1. **Swing Buffer Size**.  Increasing this increases the time required to record since more ADC conversions must take place and increases the time to transmit since there are more bytes.  As of now this is set to 2600.  Adjust this by updating `packet.h line 9`, `logger.js line 50`, and `fit.py line 35`.  This cannot exceed the memory requirements of the ATMega644 though, so don't set it above 3872.  Additionally, it cannot take too long to transmit (and miss the next swing).

 2. **ADC Speed**. Increasing this increases the time required to record since each ADC conversion takes more time, but it doesn't change the transmit time.  As of now this is set to .0001664s per ADC Tick.  Adjust this by updating `FreeRunningADC.h line 89` which sets the ADC prescaler and `fit.py line 37`.  The relationship is Time `Per ADC Tick = prescaler * CLOCKS_PER_CONVERSION / F_CPU` where prescaler is user settable, `CLOCKS_PER_CONVERSION = 13`, and `F_CPU = 10MHz`.  The prescaler also needs to be set in `logger.js line 47`.

 3. Sort of **USB Baud Rate**.  This is already quite high, but if a little extra time is needed, we can speed up the USB transmission to shave off milliseconds.


**Note: Remember to reflash the microcontroller after you do this!!**