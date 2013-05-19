The Ell-i [runtime](http://en.wikipedia.org/wiki/Run-time_system) has a design that differs somewhat from the typical [Wiring][Wiring] or [Arduino](http://en.wikipedia.org/wiki/Arduino) runtimes.  The main differences stem from the observation that most micro controller applications consist of three clearly different parts: _initialisation_, _main loop_, and _interrupt handlers_.  Indeed, the distinction between initialisation and the main loop is reflected in the Wiring/Arduino [``setup()``](http://wiring.org.co/reference/setup_.html) vs. [``loop()``](http://wiring.org.co/reference/loop_.html) structure.  However, in [Wiring](http://wiring.org.co/reference/) the interrupts are not that distinctive; they are handled as [callback functions][callback function].

[Wiring]: http://en.wikipedia.org/wiki/Wiring_(development_platform) 'Wiring platform'
[callback function]: (http://en.wikipedia.org/wiki/Callback_(computer_programming)) 'callback function'

## Initialisation

Apparently in a large majority of micro controller runtime systems the system initialisation phase is handled through plain program code, i.e., using regular program code that sequentially accesses the peripheral registers.  Thinking more closely, it becomes clear that the goal of any such code is to bring the peripherals from the boot state into an initialised state.  The initialised state then reflects the intended use of the MCU; it _wires_ down the flexible peripherals into specific functions they are used for that particular purpose.  In Wiring/Arduino, this is usually done in ``setup()``.  

Considering internals the existing Arduino-like runtime environments, it looks like that at least the [default Arduino runtime](https://github.com/arduino/Arduino), [Wiring](https://github.com/WiringProject/Wiring/) and [libmaple](https://github.com/leaflabs/libmaple) all initialise the underlying hardware more-or-less on-demand.  That is, the hardware peripherals are not necessarily initialised at all, but if and when they get first used (either in ``setup()`` or even in ``loop()``), they are conditionally initialised if they have not been initialised before.  In a way, this practice runs on the face of the design philosophy principle: instead of initialising the MCU just once, the peripheral functions may get changed at any point of time.  While this leads to a great deal of flexibility, the resulting code is both somewhat bulky and unnecessarily slow.  Especially the later may become a problem in applications where the MCU is stretched to the limits of its performance potential.

### Static initialisation

The Ell-i runtime aims to a fully static approach to initialisation.  The basic idea of this is to represent the desired final peripheral register _contents_ as *data*, not _changes_ to the contents as *program* code, as is usually done.  This approach draws inspiration from the approach Nikander et al used in their [work](www.rinta-aho.com/papers/NetFPGA2010-Cmb-nikander.pdf) on building routers on the Stanford [NetFPGA](http://netfpga.org).

For the Ellduino board, the default Arduino-compatible initialisation is defined in the [``stm32f051_init.c``](https://github.com/Ell-i/Arduino/blob/ell-i/hardware/arduino/sam/variants/ellduino_stm32f051/stm32f051_init.c) source file.  There, using the macros defined in [``init.h``](https://github.com/Ell-i/Arduino/blob/ell-i/hardware/arduino/sam/system/libstm32f/include/init.h), the contents of the most STM32F051 peripheral registers are defined as relatively compact data structures.  (There is still room for optimisation in how these data structures are represented and packed.)  The actual initialisation code is very simple, in its simplest form as follows:
```
static inline void
  Config_Static16(void *device, const device_register_init_static_16bit_t *values, const int count) {
    for (const device_register_init_static_16bit_t *p = values; p < values + count; p++) {
      *((uint32_t *)(((char *)device) + p->offset)) = p->value;
    }
  }
```
That is, the code simply iterates over a table that contains <offset, value> pairs, and assigns the values to the peripheral registers denoted by the offset.  Note that in the case several peripherals are initialised in an identical way, the same tables may be used repeatedly.  When ARM thumb code is used, as is in Cortex-M0, the resulting code is some 30-40% more compact typical imperative code.

Looking at the situation slightly more abstractly, the current use of macros may be seen as a starting point for a [domain specific language](http://en.wikipedia.org/wiki/Domain-specific_language).  Indeed, one future option is to replace the ``setup()`` function with a more declarative way of describing the desired initialised hardware state.

## Interrupt handlers

*Work in progress.*  Similar to Arduino, different from Wiring?
* Define entry points, use weak linking
* What to do with the Wiring APIs?

## Runtime hardware access



## Constant propagation