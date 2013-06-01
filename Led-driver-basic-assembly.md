![PoE LED driver schematics with low-pass filter highlighted](poe-buck-power-led-driver-annotated.png)

The circuit can be broken into the following networks, each of which can be one track of a breadboard:

* Positive supply input
  * PoE supply: +
  * R2: pin 1
  * Q1: Source

* Switch element gate
  * R2: pin 2
  * R1: pin 1
  * Q1: gate

* Helper FET drain
  * R1: pin 2
  * Q2: drain

* PWM input
  * PWM: wire from MCU digital out pin D3, D4 or D5
  * Q2: Gate

* Supply input negative ** this needs to be broken into two **
  * PoE: -
  * Q2: source
  * D2: anode
  * C1: -
  * Rshunt: pin 2
  * C2: pin 2

* Switch FET drain
  * Q1: drain
  * D2: cathode
  * L1: pin 1

* Buck output positive
  * L1: pin 2
  * C1: +
  * D1: anode **LED**

* Current shunt measurement point
  * D1: cathode
  * R3: pin 1
  * Rshunt: pin 1

* ADC connection point
  * R3: pin 2
  * C2: pin 1

This is not really helpful, but mainly illustrates that a circuit network can be described textually and fed into analysing programs. No, not helpful at all. Will have to provide a pretty picture.