This document is meant to help relative newcomers to get started with the *internals* of the [ELL-i](http://www.ell-i.org) [[Ellduino development environment]].  The expectation level is that you have successfully used the [[Ellduino extension]] to the [Arduino IDE](http://arduino.cc/en/main/software) and flashed one or more sketches to the [[Ellduino development board]].  As a next step, you want to get an understanding of what is under the hood, how the [Wiring](http://wiring.org.co) API provided by the [[Ellduino extension]] has been implemented.

## Background documents

For the basic level understanding, you have to understand how the STM32F051 micro controller works.  For that, you need the following documents:

* [PM0215 STM32F0xxx Cortex-M0 Programming manual](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/programming_manual/DM00051352.pdf)
* [RM0091 STM32F05xxx/06xxx advanced ARM-based 32-bit MCUs Reference manual](http://www.st.com/web/en/resource/technical/document/reference_manual/DM00031936.pdf)

## Source code

The runtime source code is located at the (``hardware/ell-i/stm32``)[https://github.com/Ell-i/Arduino/tree/ell-i/hardware/ell-i/stm32] in the [[Ellduino extension]] [github repository](https://github.com/Ell-i/Arduino).  Currently the runtime supports both the [[Ellduino development board]] and the ST [STM32F0discovery](http://www.st.com/web/catalog/tools/FM116/SC959/SS1532/PF253215) board, the latter with an Ell-duino like pin order.

The source code has been organised in three different directories, similar to the original Arduino source code.  This is maybe silly, and should be reorganised, but we'll see.

* ``cores/arduino`` -- the Arduino compatible Wiring API
* ``system/libstm32``-- runtime library for all stm32 based boards
* ``variants/ellduino_stm32f051`` -- Ellduino specific files 

The last one should be split into two, one supporting the Ellduino board and the other the STM32F0discovery board.

## Boot sequence

* ``variants/ellduino_stm32f051/startup_stm32f0xx.s`` ResetHandler
* ``system/libstm32/source/system_stm32f0xx.c`` SystemInit
* ``__libc_init_array`` in the GCC-provided runtime 
* ``cores/arduino/main.cpp`` main

