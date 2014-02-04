The [[Ellduino development board]] has the STM32F051 micro controller as its main and only processing unit.  While we may change the choice for any later boards, we chose this MCU because it is relatively new, offers a good choice of peripherals, and has inexpensive packages if purchased in large numbers.  Hence, it has the *potential* of allowing us to create low-cost PoE devices.  (And, of course, [Pekka Nikander](http://www.pnr.iki.fi) happened to already know the chip quite well.)

## Hardware information

* STM [Product catalog page](http://www.st.com/web/catalog/mmc/FM141/SC1169/SS1574/LN7)
* [Data sheet](http://www.st.com/st-web-ui/static/active/en/resource/technical/document/datasheet/DM00039193.pdf) (DM00039193.pdf)
* [Programming manual (PM0215)](http://www.st.com/web/en/resource/technical/document/programming_manual/DM00051352.pdf) (DM00051352.pdf)
* [Reference manual (RM0091)](http://www.st.com/web/en/resource/technical/document/reference_manual/DM00031936.pdf) (DM00031936.pdf)
* [Cortex-M0 Technical Reference Manual](http://infocenter.arm.com/help/topic/com.arm.doc.ddi0432c/DDI0432C_cortex_m0_r0p0_trm.pdf) (DDI0432C_cortex_m0_r0p0_trm.pdf)
* [ARMv6-M Architecture Reference Manual](http://ecee.colorado.edu/ecen3000/labs/lab3/files/DDI0419C_arm_architecture_v6m_reference_manual.pdf) (DDI0419C_arm_architecture_v6m_reference_manual.pdf)

## Software information

* [Chibi/OS for STM32F051](https://github.com/beause/chibios/tree/master/demos/ARMCM0-STM32F051-DISCOVERY)