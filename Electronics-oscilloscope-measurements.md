This Wiki page explains inspecting voltage, current, and PWM signals with an oscilloscope.

# What is an oscilloscope?

An oscilloscope is a device plotting a measured voltage (vertical axis) against time (horizontal axis). The axis scales and zero levels are adjustable. Most oscilloscopes have several input channels. All channels are plotted individually.

A channel in an oscilloscope measures the probe terminal voltage against the probe ground, which is connected to the oscilloscope ground. This means it is of great importance to pay attention to probe grounds and connect them to the same potential.

For this reason, most of the measurements are going to be voltage referenced to supply ground.

Horizontal axis scale is common to all channels and is set in time units per a grid square (division). After a while of trying around, you will start to guesstimate the correct range for your signals.

Vertical axis scale is set individually per channel and is set in voltage units per a grid square (division). The zero point is adjustable per channel so you can easily set up your channels for each measurement. Pressing the GND button for a channel will show zero level for that channel. On most normal scopes this will not affect the measured circuit at all.

Triggering can either happen freerunning (no trigger) or when a signal on a selected channel passes a set level. This can sometimes be useful when inspecting repetitive analog signals.

Here is a neat Wikipedia illustration of a basic oscilloscope.
![An illustration of an oscilloscope](http://upload.wikimedia.org/wikipedia/en/f/f2/WTPC_Oscilloscope-1.jpg)

Normal oscilloscope probes are 10x attenuating. They might have a non-attentuated setting at much reduced performance. Use the 10x attentuated setting and scale all readings 10x in your mind. [A somewhat technical article explaining the most common probe types.](http://www.radio-electronics.com/info/t_and_m/oscilloscope/oscilloscope_probes.php)

# Measuring voltage

Measuring voltage is the base mode of a normal oscilloscope. Usually it is a good idea to quicly check the voltage with a multimeter and if it fits the oscilloscope input range then applying the probe. As mentioned earlier, all channels share a common terminal so all the probe grounds should be connected to the same potential. Likewise, one probe ground is usually enough and the rest can be detached if probes allow. This will harm the sensitivity a bit but is a lot neater around a crowded breadboard.

![An oscilloscope probe measurement on a breadboard](http://upload.wikimedia.org/wikipedia/commons/thumb/6/67/ScopeProbe.JPG/220px-ScopeProbe.JPG)

# Measuring current

As we do not have special current-measuring probes, we need to somehow transform current to voltage. The easiest way is measuring the voltage appearing over a known resistor along the current path. For our needs the buck converter already has a suitable resistor for the ADC feedback loop, which is also a voltage measurement device.

# Measuring PWM

A PWM signal from a microcontroller pin can be easily measured as we are interested in its voltage against supply ground.