### MISC IMPORTANT
* A printed form for checking out Ell-duino boards -- Pekka
  * Firmware to read Ell-duino board serial number over serial line --Pekka
* Write up Thursday's open source world cafe results --Pekka

### Arduino IDE
* **ONGOING** Compile and test Linux and Windows version of [stm32flash](Software stm32flash)  -- Kamesh & Pekka
  * **DROPPED** Optionally compile and test Linux and Windows version of [[stlink]]
* **DONE** Cleanup of the hardware/arduino/sam folder -- Pekka
* Compile Mac OS X, Windows and Linux binaries of the Ell-i Arduino IDE  -- Pekka & Kamesh

### Sensor shields
* **DONE** Final design & soldering -- Eero & Teemu

### Sensor libraries
* **DONE** Verify that the existing sensor Arduino C++ sketches work on Arduino Uno -- Teemu
    * **DONE** Verify that the sketches [[compile on Arduino Due]] -- Teemu
* Tentative list of libraries:
    * Dallas DS18B22 temperature sensor: [1-wire library](https://github.com/ntruchsess/arduino-OneWire)
    * Humidity sensor: [Adafruit DHT library](https://github.com/adafruit/DHT-sensor-library)
    * Ultrasound: [NewPing](https://github.com/fmbfla/Arduino/tree/master/NewPing)
* **DROPPED** List a Arduino/Wiring APIs used -- Pekka

### Buck converter design
* **DONE** Schematics
* **DONE** Breadboard design
* **ONGOING** Build and test one unit -- Pekka

### **MOSTLY DONE** Packaging etc, missing things:
* **DONE** 48V PSU (at Leppävaara)
* Pliers, fuses, extra resistors, proto shields

### Wiki
* [[Arduino Development environment]] -- Kamesh
* **DONE** [[Arduino Atmel 8-bit AVR MCUs]] 
* **DONE** [[Arduino prototyping with a breadboard]] -- Teemu
* **DONE** [[Electronics isolation and multi-voltage design]] -- Teemu
* **DONE** [[Electronics oscilloscope measurements]] -- Teemu
* **DONE** [[LED driver SMPS buck converter components]] -- Pekka
* **DONE** [[LED driver basic assembly]] -- Teemu
* **DONE** [[LED driver forward control PWM]] (tested on STM32F0 discovery board)
* **DONE** [[LED driver feedback loop]] (tested on STM32F0 discovery board)
* **ONGOING** [[LED driver final testing]] -- Teemu & Pekka

### Slideware
* **ONGOING** Pekka's slides -- Pekka
* **ONGOING** Teemu's slides -- Teemu & Pekka
  [[Outline for Teemu]] -- Teemu
* Review of Matti's slides -- Pekka
* Review of everyone's slides -- Kamesh
