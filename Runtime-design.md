The Ell-i [runtime](http://en.wikipedia.org/wiki/Run-time_system) has a design that differs somewhat from the typical [Wiring](http://en.wikipedia.org/wiki/Wiring_(development_platform)) or [Arduino](http://en.wikipedia.org/wiki/Arduino) runtimes.  The main differences stem from the observation that most micro controller applications consist of three clearly different parts: _initialisation_, _main loop_, and _interrupt handlers_.  Indeed, the distinction between initialisation and the main loop is reflected in the Wiring/Arduino [``setup()``](http://wiring.org.co/reference/setup_.html) vs. [``loop()``](http://wiring.org.co/reference/loop_.html) structure.  However, in [Wiring](http://wiring.org.co/reference/) the interrupts are not that distinctive; they are handled as [callback functions](http://en.wikipedia.org/wiki/Callback_(computer_programming)).

## Static initialisation

## Interrupt handlers

## Runtime hardware access

## Constant propagation