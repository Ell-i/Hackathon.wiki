The Ell-i [runtime](http://en.wikipedia.org/wiki/Run-time_system) has a design that differs somewhat from the typical [Wiring][Wiring] or [Arduino](http://en.wikipedia.org/wiki/Arduino) runtimes.  The main differences stem from the observation that most micro controller applications consist of three clearly different parts: _initialisation_, _main loop_, and _interrupt handlers_.  Indeed, the distinction between initialisation and the main loop is reflected in the Wiring/Arduino [``setup()``](http://wiring.org.co/reference/setup_.html) vs. [``loop()``](http://wiring.org.co/reference/loop_.html) structure.  However, in [Wiring](http://wiring.org.co/reference/) the interrupts are not that distinctive; they are handled as [callback functions][callback function].

[Wiring]: http://en.wikipedia.org/wiki/Wiring_(development_platform) 'Wiring platform'
[callback function]: (http://en.wikipedia.org/wiki/Callback_(computer_programming)) 'callback function'

## Initialisation

Apparently in a large majority of micro controller runtime systems the system initialisation phase is handled through plain program code, i.e., using regular program code that sequentially accesses the peripheral registers.  Thinking more closely, it becomes clear that the goal of any such code is to bring the peripherals from the boot state into an initialised state.  The initialised state then reflects the intended use of the MCU; it _wires_ down the flexible peripherals into specific functions they are used for that particular purpose.  In Wiring/Arduino, this is usually done in ``setup()``.  

Considering internals the existing Arduino-like runtime environments, it looks like that at least the [default Arduino runtime](https://github.com/arduino/Arduino), [Wiring](https://github.com/WiringProject/Wiring/) and [libmaple](https://github.com/leaflabs/libmaple) all initialise the underlying hardware more-or-less on-demand.  That is, the hardware peripherals are not necessarily initialised at all, but if and when they get first used (either in ``setup()`` or even in ``loop()``), they are conditionally initialised if they have not been initialised before.  In a way, this practice runs on the face of the design philosophy principle: instead of initialising the MCU just once, the peripheral functions may get changed at any point of time.  While this leads to a great deal of flexibility, the resulting code is both somewhat bulky and unnecessarily slow.  Especially the later may become a problem in applications where the MCU is stretched to the limits of its performance potential.

### Static initialisation

The Ell-i runtime aims to a fully static approach to initialisation.   



## Interrupt handlers

## Runtime hardware access

## Constant propagation