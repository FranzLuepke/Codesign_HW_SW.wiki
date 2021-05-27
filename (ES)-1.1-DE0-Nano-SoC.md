The DE0-Nano-SoC board is based on the Cyclone V, which are low-power consumption, low-cost, high-speed and high-bandwidth IC devices integrating an FPGA device with an embedded HPS ARM processor enabling its use in different kinds of projects.

![De0-Nano-SoC](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/DE0_Nano_SoC_Front.png)

## DE0-Nano-SoC Block Diagram

![Block Diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/Diagrama%20de%20bloques%20-%20DE0%20Nano%20SoC%20.png)

---

# Field Programmable Gate Array (FPGA)

## Hardware
* Altera Cyclone V SE 5CSEMA4U23C6N device
* Serial configuration device EPCS128
* USB Blaster II onboard for programming; JTAG Mode
* 2 push buttons
* 4 slide switches
* 8 green user LEDs
* Three 50MHz clock sources from the clock generator
* Two 40 pin expansion header
* One Arduino Uno R3 expansion header
* One 10 pin Analog input expansion header
* A/D converter, 4 wire SPI interface with FPGA

---

# Hard Processor System (HPS)

The HPS has an ARM Cortex A9 dual-core processor, featuring two 32-bit CPUs and I/O peripherals accessible from the processor as memory mapped devices.

## Hardware
* 925 MHz Dual core ARM Cortex A9 processor
* 1GB DDR3 SDRAM (32-bit data bus)
* 1 Gigabit Ethernet PHY with RJ45 connector
* USB OTG port, USB Micro-AB connector
* Micro SD card socket
* Accelerometer (I2C interface + interrupt)
* UART to USB, USB Mini-B connector
* Warm reset button and cold reset button
* One user button and one user LED
* LTC 2x7 expansion header

***

# Relevant Links
### FPGA
* [What is an FPGA? - Intel](https://www.intel.com/content/www/us/en/products/details/fpga/resources/overview.html)
* [FPGA vs. GPU for Deep Learning](https://www.intel.com/content/www/us/en/artificial-intelligence/programmable/fpga-gpu.html)
* [What Is an FPGA and Why Is It a Big Deal?](https://www.prowesscorp.com/what-is-fpga/)
* [Intel® FPGAs & SoC FPGAs](https://www.intel.la/content/www/xl/es/products/details/fpga.html)
* [Dispositivos FPGA Intel® y programables](https://www.intel.la/content/www/xl/es/products/programmable.html)
* [¿Qué es FPGA?](https://academy.bit2me.com/que-es-fpga/)
* [Qué es un FPGA: características y utilidad de este tipo de componente](https://hardzone.es/reportajes/que-es/fpga-caracteristicas-utilidad/)
### HPS
* 
### Cyclone V
* [Cyclone V Device Handbook: Volume 1: Device Interfaces and Integration](https://www.intel.com/content/www/us/en/programmable/documentation/sam1403481100977.html)