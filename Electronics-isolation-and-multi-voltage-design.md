# Multi-voltage domains

Many electronic design blocks have vastly different power and voltage needs. Combining these blocks together in a system creates a need for systematical protection between blocks.


![Illustration of a single-sided multivoltage system](single-sided-multivoltage-illustration.png)

Voltage potentials may be single- or double-sided. Single-sided multivoltage systems are most common nowadays. Many audio systems use double-sided multivoltage systems.

![Illustration of a double-sided multivoltage system](double-sided-multivoltage-illustration.png)

# Level translation

Usually total galvanic isolation is not necessary so the system may share a single common reference potential. For most designs this is called ground potential. Most commonly the control circuit will be using 3.3V or 5V logic level voltage and the controlled circuits use a higher voltage, such as roughly 48V as in Power over Ethernet.

For systems sharing a common potential, communicating signals between voltage domains is usually a simple level translation. Shifting level from a higher potential to lower is easily done with a [resistor divider](http://en.wikipedia.org/wiki/Voltage_divider#Resistive_divider)

![Illustration of a common ground level down shift](common-ground-level-shift-down-illustration.png)

Translating from a lower to a higher potential is most easily done with a FET and a pull up resistor. You may take note that this is very similar to driving a load using a low side switch.

![Illustration of a common ground level up shift](common-ground-level-shift-up-illustration.png)

# Isolation

Modules operating on different voltage levels need good protection from each other while allowing for control messages to pass the protection. This protection is accomplished with galvanically isolating the subcircuits and using some of the following methods of communication.

# Optical isolation

Signals with continous DC component are usually isolated with optoisolators. These devices have a LED and a optodetector optically connected in a single package. The output signal is linearly related to the input signal. Driving and receiving the signal requires a tailored but simple circuit. Signal level on both sides is small. Performance and linearity are good while components are cheap.

![Isolation - optoisolator](isolation-optoisolator.png)

# Inductive isolation

Transformers isolate and scale the signal level and are usually simple to interface to. On the downside, transformers are not able to pass a continous DC signal and are quite expensive, especially if a common standard model is not suitable. Linearity may be an issue and bandwidth is limited.

![Isolation - transformer](isolation-inductive.png)

# Capacitive isolation

Capacitors are used in many high frequency isolation needs as they are very cheap and their performance is easily predictable. They do not pass a continous DC signal.

![Isolation - capacitive](isolation-capacitive.png)

# Special driver integrated solutions

All these and some more exotic methods of passing signals through isolation are also available as ready-made integrated circuits. Some are tailored to a specific task, such as driving a high side FETs of a H bridge. If such a ready solution exists, it is usually worth digging into.

Illustrated here is a H bridge driver for a loudspeaker. The problem with driving such a bridge is that the gate drive signal is referenced to the source terminal. For the lower side FETs this is no problem, but the high side FETs source terminals are floating and may easily be tens of volts above ground potential.

![Special driver example H bridge](special-driver-need-h-bridge.png)