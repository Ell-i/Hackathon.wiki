###Brief description of IDE:

Arduino IDE (integrated development environment) is a programming environment which is used to communicate with the Arduino based hardware and run sample programs on it. It consists of a text editor for writing code, a message area, a text console, a toolbar with buttons for most common functions and a series of menus. 

###How to - Downloading IDE and compiling it from source (Linux, MAC OS, Windows)
a) Linux/MAC OS:

Using a terminal, make a folder in your home directory and then change to that directory

```
mkdir Ell-i/
cd Ell-i/
```

Clone the Arduino git repository in the newly created folder
```
git clone git://github.com/Ell-i/Arduino.git
```

```
cd Arduino
cd build
ant run
```

Now you can see the Arduino IDE if everything goes well.


### Description of IDE menus
There is a nice tutorial on [Arduino webpage](http://arduino.cc/en/Guide/Environment).

###Connecting the ELL-i board to the host and running a simple blink program to test it.

Prerequisites:
1) ant, gcc, git