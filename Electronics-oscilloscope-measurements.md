This Wiki page explains inspecting voltage, current, and PWM signals with an oscilloscope.

## What is an oscilloscope?

An oscilloscope is a device plotting a measured voltage (vertical axis) against time (horizontal axis). The axis scales and zero levels are adjustable. Most oscilloscopes have several input channels. All channels are plotted individually.

A channel in an oscilloscope measures the probe terminal voltage against the probe ground, which is connected to the oscilloscope ground. This means it is of great importance to pay attention to probe grounds and connect them to the same potential.  For this reason, most of the measurements are going to be voltage referenced to supply ground.

The horizontal axis scale is common to all channels and is set in time units per a grid square (division). After a while of trying around, you will start to guesstimate the correct range for your signals.

Vertical axis scale is set individually per channel and is set in voltage units per a grid square (division). The zero point is adjustable per channel so you can easily set up your channels for each measurement. Pressing the GND button for a channel will show zero level for that channel. On most normal scopes this will not affect the measured circuit at all.

For a typical periodic or semi-periodic signal it is desirable to make the oscilloscope display to appear semi-stable.  This is achieved via triggering, which means that the oscilloscope will place a rising or falling signal edge on an input channel at the same horizontal location on the screen.  Triggering can either be free running (no trigger at all), or when a signal on a selected channel passes a set level.  This is often useful when inspecting repetitive analog signals.

![An illustration of an oscilloscope](http://upload.wikimedia.org/wikipedia/en/f/f2/WTPC_Oscilloscope-1.jpg)

Figure 1.  A neat Wikipedia illustration of a basic oscilloscope.

Typically, the oscilloscope probes are 10x attenuating. They may have a non-attentuated setting, but that works often at a much reduced performance. Using the 10x attenuated setting and scaling all readings 10x is important, keep it your mind.  Many oscilloscopes have settings to do the scaling more-or-less automatically.  Form more information, see [this somewhat technical article](http://www.radio-electronics.com/info/t_and_m/oscilloscope/oscilloscope_probes.php) explaining the most common probe types.

## Measuring voltage

Voltage measuring is the base mode of a typical oscilloscope.  Usually it is a good idea to quickly checking the voltage with a multimeter first, and if it fits the oscilloscope input range then applying the probe. As mentioned earlier, all channels share a common terminal so all the probe grounds should be connected to the same potential.  Likewise, one probe ground is usually enough and the rest can be detached if the probes allow that. This will harm the sensitivity somewhat but is a lot neater around a crowded breadboard.

Please note that there are also [isolated-input oscilloscopes](http://www.tek.com/document/fact-sheet/fundamentals-floating-measurements-and-isolated-input-oscilloscopes), where each ground is separate and isolated from each other.  However, such oscilloscopes are much more expensive and not very commonly found in basic electronics workshops.

![An oscilloscope probe measurement on a breadboard](http://upload.wikimedia.org/wikipedia/commons/thumb/6/67/ScopeProbe.JPG/220px-ScopeProbe.JPG)

Figure 2.  Measuring a voltage from a breadboard

## Measuring current

As we do not have special current-measuring probes, to measure a current we need to somehow transform the current into a voltage. The easiest way is measuring the voltage appearing over a known **resistor** along the current path.  For our needs, the buck converter already has a suitable resistor for the ADC feedback loop.  Please note that the ADC on the MCU is is also a voltage measuring device.

## Measuring PWM signals

A pulse width modulation [PWM](http://en.wikipedia.org/wiki/Pulse-width_modulation) signal from a micro controller pin can be easily measured as we are interested in its voltage against the supply ground.

The PWM signal coming out from an MCU pin is a digital signal, varying between the logic zero and one.  In the 3.3V logic we are using, these levels are roughly 0V and 3.3V.  The frequency tells the number of high-low or low-high cycles in a seconds.  The duty defines how large fraction of a single cycle is spent in the high (or, in negative logic, the low) state.

To measure a PWM signal, connect the oscilloscope probe ground to the MCU ground (or ground rail on the overall circuit) and the probe to the MCU output pin (or any other part of that wire *network* ).  Then adjust the oscilloscope time to match with the frequency and voltage with the voltage levels.  Finally, adjust the trigger so that you get a nice semi-stable picture on the screen.
