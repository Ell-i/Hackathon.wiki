Tentative schedule for a one day Arduino / Ell-i tutorial:

9:00am  Introduction to the Arduino environment and the Atmel 8-bit AVR MCUs [MR]

9:30am  Using the Controller Chip [MR]
       - UART Communication, Sending and Receiving Serial Data
       - I2C and SPI
       - Analog and Digital Input
       - Using Time and Creating Delays
       - Storing Data in Permanent EEPROM

10:30am Hands on session I:  getting Input from Sensors [MR]
       - Setting up the Arduino IDE (Ell-i version)
       - Setting up the board
       - Hands-on work with set of Sensors

11:45am Break, with coffee and beverages

12:00pm The Ell-i prototype development platform [PN]
       - Introduction
       - Power delivery and custom DC/DC converters
       - Ethernet and AJAX
       - Cloud services (planned)

12:30am Electronics I: Isolation and multi-voltage design [TH]
       - Basics of electrical isolation
       - Identifying voltage domains
       - Designing level translation and isolation

13:00pm Lunch

14:00am Hands on session II: Prototyping with Ell-i board and a breadboard [TH]
       - Basics of using a breadboard and components
       - Connecting the Ell-i prototype board and a breadboard
       - Converting schematics into a breadboard design
       - Basic measurements using a multimeter

14:30pm Electronics II: Designing a simple SMPS buck converter [PN]
       - Storing energy in a coil
       - Buck converter topology
       - Calculating buck converter components
       - Controlling a buck converter with a MCU

15:15pm Components of the system we build [TH]
       - What is provided by the Ell-i prototype board
       - Using Ell-i PWM and ADC
       - Using Ell-i built-in Web server
       - Designing a LED driving SMPS buck converter
       - Designing control: forward, feedback

15:45pm Hands on session III: Assembling a basic LED driver system [TH]
       - Wiring plan
       - Assembling the PSU on the breadboard
       - Connecting the Ell-i board and the breadboard

16:45pm Break with snacks

17:00pm Hands on session IV: Writing software for forward PWM control [PN]
       - PWM initialisation
       - Controlling PWM through a Web interface

17:20pm Hands on session V: First testing with an oscilloscope [TH&PN]
       - Inspecting the PWM signal alone
       - Connecting the PWM to the PSU with an artificial load
       - Measuring the PSU voltage and current

17:50pm Adding a simple feedback loop (optional) [PN]
       - Connecting the ADC to a shunt resistor
       - Writing the ADC reading code
       - Writing safety code based on the ADC reading

18:10pm Second testing with an oscilloscope (optional) [TH&PN]
       - Inspecting the operational amplifier functioning
       - Testing with overdriving the PSU

18:30pm Final testing with a real RGB LED projector [PN&TH]

19:00pm End of the tutorial