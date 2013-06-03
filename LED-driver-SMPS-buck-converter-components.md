In the example LED driver, the following components are used:

* Power P-FET [IRF9610 Hexfet](http://www.vishay.com/docs/91080/91080.pdf), [TO-220 package](http://en.wikipedia.org/wiki/TO-220), [Conrad 162539](http://www.conrad.com/ce/en/product/162539/)
* Small N-FET [ONS BS 107](http://www.onsemi.com/pub_link/Collateral/BS107-D.PDF), [TO92 package](http://en.wikipedia.org/wiki/TO-92), [Conrad 150929](http://www.conrad.com/ce/en/product/150929/)
   * [Pinout](http://www.dz863.com/pinout-816986663-BS107/)
* Coil Bourns [RLB0914-331KL](http://www.bourns.com/pdfs/rlb.pdf), 330uH 0.6A, [Conrad 447213](http://www.conrad.com/ce/en/product/447213/)
* Vishay [MBR1100](http://www.vishay.com/docs/93438/vsmbr1100.pdf) Schottky diode [DO-204 package](http://en.wikipedia.org/wiki/DO-204), [Conrad 163680](http://www.conrad.com/ce/en/product/163680)
* Vishay [2222 136 69479](http://www.vishay.com/docs/28321/136rvi.pdf) Radial low ESR EL cap. 47uF 100V [Conrad 446206](http://www.conrad.com/ce/en/product/446206)
* 1k and 2k resistors
* 0.1 Ohm or 1.0 Ohm resistor for current measurement
* 100 kOhm resistor and 100 pF capacitor for the low-pass filter

IMPORTANT!  Note that you also need to pull down the Q2 gate if you are not actively driving it!

![Preliminary PoE LED driver schematics](poe-buck-power-led-driver.png)

Figure 1.  Preliminary schematics for a Power-over-Ethernet LED driver
