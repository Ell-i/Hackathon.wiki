### Arduino IDE
* Compile and test Linux and Windows version of [stm32flash](Software stm32flash)  -- Kamesh & Pekka
  * Optionally compile and test Linux and Windows version of [[stlink]] -- Kamesh & Pekka
* **DONE** Cleanup of the hardware/arduino/sam folder -- Pekka
* Compile Mac OS X, Windows and Linux binaries of the Ell-i Arduino IDE  -- Pekka & Kamesh

### Sensor shields
* Final design & soldering -- Eero & Teemu

### Sensor libraries
* Verify that the existing sensor Arduino C++ sketches work on Arduino Uno -- Teemu
    * Verify that the sketches compile on Arduino Due -- Teemu
* Tentative list of libraries:
    * Dallas DS18B22 temperature sensor: [1-wire library](https://github.com/ntruchsess/arduino-OneWire)
    * Humidity sensor: [Adafruit DHT library](https://github.com/adafruit/DHT-sensor-library)
    * Ultrasound: [NewPing](https://github.com/fmbfla/Arduino/tree/master/NewPing)
* List a Arduino/Wiring APIs used -- Pekka
    * Check if the APIs are already supported on Ell-duino  -- Pekka

### Buck converter design
* Schematics (with Eagle / KiCAD) --Pekka & Teemu
* Breadboard design -- Teemu (&Pekka)
* Testing design -- Teemu & Pekka
* Build and test one unit -- Teemu (& Pekka)

### Packaging etc  -- Teemu & Pekka

### Wiki
* [[Arduino Development environment]] -- Kamesh
* [[Arduino Atmel 8-bit AVR MCUs]] -- Matti
* [[Arduino prototyping with a breadboard]] -- Teemu
* **DONE** [[Electronics isolation and multi-voltage design]] -- Teemu
* [[Electronics oscilloscope measurements]] -- Teemu
* **DONE** [[LED driver SMPS buck converter components]] -- Pekka
  * Still need schematics
* [[LED driver basic assembly]] -- Teemu
* **DONE** [[LED driver forward control PWM]] (tested on STM32F0 discovery board)
* **DONE** [[LED driver feedback loop]] (tested on STM32F0 discovery board)
  * Still need schematics
* [[LED driver final testing]] -- Teemu & Pekka

### Slideware
* Pekka's slides -- Pekka
* Teemu's slides -- Teemu & Pekka
* Review of Matti's slides -- Pekka
* Review of everyone's slides -- Kamesh