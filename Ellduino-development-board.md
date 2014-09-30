Ell-i development board hardware is designed to be compatible with [Arduino Due](http://arduino.cc/en/Main/ArduinoBoardDue).  The micro controller has a similar ARM Cortex M series core. The biggest difference is that the Ell-i development board is connected and powered by Ethernet, using [Power-over-Ethernet](http://en.wikipedia.org/wiki/Power_over_Ethernet) instead of USB or an optional separate power supply.  Our aim has been to make the shield expansion interface is as compatible with the [Arduino Due](http://arduino.cc/en/Main/ArduinoBoardDue) as easily feasible.

The Ell-i Ellduino development board has the following main components:
* [STM32F051](Components-STM32F051) ARM Cortex-M0 micro controller.
* [ENC28J60](Components-ENC28J60) 10BaseT Ethernet chip.
* [Power-over-Ethernet](http://en.wikipedia.org/wiki/Power_over_Ethernet) interface with a connector to interfacing directly with it.
* Serial [programming interface](Ellduino-serial-programming-interface), directly usable with an FTDI 3.3V serial cable and [stm32flash](Software-stm32flash).
* [Arduino Due](http://arduino.cc/en/Main/ArduinoBoardDue) shield-compatible [Expansion headers](Ellduino expansion headers).


[![](http://i.imgur.com/uC0b6pXl.jpg)](http://i.imgur.com/uC0b6pX.jpg)