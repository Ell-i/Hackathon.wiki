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

In Wiring, one central idea is to insulate the programmer from the register-level hardware access with suitable abstractions.  Traditionally, in Arduino, Wiring and libmaple this is mainly accomplished with typical C functions or C++ methods.  The generated machine code is relatively inefficient: each function call moves the arguments to the parameter registers in the MCU core, the call itself pushes the PC to the stack, the function itself first executes its preamble, then typically converts the parameter values into ones that are directly suitable for the peripheral registers, and modifies the peripheral registers accordingly.  However, in the typical case where the function or method arguments are mainly constant values, it would be possible to compute how the peripheral registers need to be modified at compile time, thereby generating much faster and usually also more compact code.

In the Ell-i runtime, the goal is to make such optimisations possible.  For that, most of the Wiring API functions are defined as inline functions in header files instead of being defined in separate source files.  When (some of) the parameters are constant, this allows the compiler first to generate a [partially applied](http://en.wikipedia.org/wiki/Partial_application) function, then inline the function, and to use [constant folding](http://en.wikipedia.org/wiki/Constant_folding) to optimise the code.  As a result, often the generated code is *both* faster *and* smaller than what would have been with a function call.  In some cases the code size may grow a little bit, but the execution time usually drops by a roughly factor of two.

With objects and methods, such as [``Serial``](http://wiring.org.co/reference/Serial.html) and [``Serial.begin(...)``](http://wiring.org.co/reference/Serial_begin_.html), the situation becomes slightly more complex.  The ``Serial`` object itself is a statically created object, which in C++11 may be created and initialised at compile time.  (With earlier C++ versions only PODs may be initialised at compile time.)  Furthermore, if the object itself contains ``const`` pointers to the actual registers, with sufficiently aggressive constant propagation, the compiler may be able to optimise away the whole object and directly assemble code that writes to the right hardware register.  

### A ``Serial.begin(9600)`` constant propagation example

Let us consider the example of aggressively optimising the following initialisation statement:
```
  Serial.begin(9600);
```
(Note that since this is an initialisation statement, our long term goal is to replace it with a declarative approach, using the above mentioned domain specific initialisation language.  However, before we get there, it is very instructive to consider how this statement may be optimised using the standard compiler optimisations.)

To begin with, let's consider the following, partial ``Serial`` class and object definitions:
```
class SerialClass {
private:
  volatile uint32_t *const BRR;  // Baud rate register address
public:
  constexpr SerialClass(uint32_t *brr, ...) : BRR(brr), ... {}
  void begin(int bauds) const;
}

const SerialClass Serial(&USART1->BRR, ...);
```

Declaring the constructor as ``constexpr`` allows the compiler to evaluate the constructor fully during compile time, and to assemble both the memory layout and the initial instance variable values for the object.  Furthermore, as the ``BRR`` is defined as a constant pointer (to a volatile value), the compiler knows that its value cannot change during the program execution, and therefore it may optimise any use of the pointer into a direct access to the pointer memory location.

Let's now consider the following simplified definition of the ``begin(...)`` method and a call to it:

```
inline SerialClass::begin(int bauds) {
   ...
   *BRR = SystemCoreClock / bauds;
}
...
setup() {
   Serial.begin(9600);
}
```

Now, as the compiler knows that ``Serial.BRR`` is constant pointer and as the method may be inlined, the compiler may generate a direct assignment.  As a consequence, the compiler is able to generate the following highly optimised code:
```
	.bss
	.set	.LANCHOR0,. + 0
SystemCoreClock:
	.space	4                               // 

.L2:                                         
	.word	.LANCHOR0                      // Constant pointing to LANCHOR0
	.word	19158648                       // 0x12345678

_Z5setupv:
	push	{r3, lr}
	ldr	r3, .L2                        // Load L2 address
	mov	r1, #150                       // 9600 / 6 = 150
	ldr	r0, [r3]                       // SystemCoreClock
	lsl	r1, r1, #6                     // 150 * 6 = 9600
	bl	__aeabi_uidiv                  // Compute SystemCoreClock / 9600
	ldr	r3, .L2+4                      // Load address 0x12345678
	str	r0, [r3]                       // Store computed value
	pop	{r3, pc}

```
This may be compared to the corresponding unoptimised piece of code:
```
	.bss
	.align	2
	.set	.LANCHOR0,. + 0                 // Create an anchor symbol
        ....
SystemCoreClock:  
	.space	4                               // Reserve 4 zero (BSS) bytes for SystemCoreClock
Serial:
	.space	4                               // Reserve 4 zero (BSS) bytes for the Serial object


.L5:
	.word	.LANCHOR0                       // Constant pointing to .LANCHOR0 anchor symbol

_Z5setupv:
	push	{r3, lr}
	ldr	r0, .L5                          // Address of the label L5
	mov	r1, #150                         // 9600 / 6 = 150
	add	r0, r0, #4                       // Get the address of Serial
	lsl	r1, r1, #6                       // 150 * 6 = 9600
	bl	_ZN17UnoptimisedSerial5beginEi
	pop	{r3, pc}

.L2:
	.word	.LANCHOR0                       // Another constant pointing to .LANCHOR0

_ZN17UnoptimisedSerial5beginEi:
	ldr	r3, .L2                         // Load .L2 address
	push	{r4, lr}
	ldr	r4, [r0]                        // Load address Serial->BSS
	ldr	r0, [r3]                        // Load SystemCoreClock
	bl	__aeabi_uidiv                   // Compute SystemCoreClock / 9600
	str	r0, [r4]                        // Store at *(Serial->BSS)
	pop	{r4, pc}
```
In this example, the optimised ``setup()`` function is 9 instructions long, while the unoptimised one is 7 instructions long.  However, the unoptimised one calls another function, ``UnoptimisedSerial.begin()`` which  is another 7 instructions long.  Additionally, the unoptimised one has a static constructor (not shown) which is another 4 instructions long, an entry in the start time constructor table (another 4 bytes), and an instance of the Serial object (4 bytes).  Hence, if there is only one call to ``begin()``, the optimised version not only executes much faster but also about 20 bytes of flash and 4 bytes of RAM.  Even if begin() were called three times, the optimised code would still consume (slightly) less memory.

Overall, in a typical case inlining, partially applied functions and aggressive constant propagation generates much more efficient code, and as can be seen from the example, often also smaller code.
