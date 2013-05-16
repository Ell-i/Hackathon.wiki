Basic concepts of the simplest switch mode power supply - buck converter

# Components and layout

A buck converter consists of three components: a switching element, a diode and an inductor. The switching element is usually a FET type transistor but it may be any device that allows external binary control of current flow. The diode is normally a Schottky type diode but most normal current-carrying type diodes will do. The inductor most usually is a coil wound over a ferrite core, but may well be air-cored or so short as to consist of just a loop of wire.

![Buck converter concept illustrated](conceptual-buck-converter-simple.png)

# How a buck converter works

The switch is rapidly switched on and off in a controlled manner. When conducting, the current through the inductor rises and when switched off the current falls. The inductor basically resists change of current, so current will not immediately rush in at the on-switching moment and respectively some current will continue to flow after off-switching moment.

# Controlling the switching element

The switching element is controlled by a single PWM signal. Normally frequenty of the control signal is stable and the duty cycle is varied. This is the type of control used in the tutorial session as the Ellduino microcontroller has register controlled PWM modulator.

Actually getting the control signal to switch the switching element on and off may pose a problem. The switching element may be at a high voltage potential compared to the controller. The switching element may need tens of volts to switch on or off. If the switching element is a P-type FET and voltage differences are small, using a small N-type FET may just be the ticket.

![Conceptual buck converter with N-fet driver](conceptual-buck-converter-with-n-fet-driver.png)

Using Power over Ethernet the input voltage may be as high as 50 Volts. This requires a slight modification, the driving N-type FET now drives a resistor divider that protects the actual switching P-type FET from too high potential difference between the Gate and Source.

![Conceptual buck converter with a resistor divider and N-fet driver](conceptual-buck-converter-with-a-resistor-divider-and-n-fet.png)

# Controlling ripple and EMC

Any switch mode power supply will have ripple in its output. Some loads do not care about it while some do. A LED will happily live with high ripple, but the cable from the buck to the LED may act as an a transmitter antenna radiating electromagnetic noise. As a standard practice, a parallel capacitor is added. 

![Conceptual buck converter final illustration](conceptual-buck-converter-final.png)

Usually the biggest harmful electromagnetic noise transmission happens at buck input. This is compensated with a parallel capacitor as well. For even less noise, a series inductor might be considered.

# Component selection

The good people at several component manufacturers produce excellent learning material published on the web. In this tutorial, we are basing on a [Microchip](http://www.microchip.com) originated document: [Buck Converter Design Example Web seminar](http://simonthenerd.com/files/smps/SMPSBuckDesign_031809.pdf). These concept documents, the product data sheets and application notes are generally of very excellent quality and provide good learning platform for all skill levels.


# Preselected components

We have selected following components for this tutorial:

The actual buck components
* IRF9610 P channel power MOSFET
* XXXXXX  Schottky diode
* 330uH   Inductor

The driving circuit components
* BS107   N channel small signal mosfet
* 1kohm   Resistor
* 2kohm   Resistor

Noise suppression
* 4,7uF   Capacitor