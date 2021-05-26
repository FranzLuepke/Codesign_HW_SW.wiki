The **DE0-Nano-SoC Development Kit** is a powerful, versatile and small board, created by Altera (later bought by Intel) which comes with the neccessary devices and peripherals for most common applications. As it name states, this board uses Altera System-on-Chip (SoC) FPGA allowing for high re-configurability, high performance and low power system. To know more about the **DE0-Nano-SoC Development Kit** you can read the [DE0-Nano-SoC User Manual](https://www.terasic.com.tw/attachment/archive/941/DE0-Nano-SoC_User_manual.pdf). It is important to read this manual if you are not familiar with the board. Several things would not be explained in this manual, as it requires to much text that is already correctly written by its manufacturer. Explanations about this board in this guide are just to give a very general idea of its capabilities.

The DE0-Nano-SoC board is based on the Cyclone V core fabric, which is a low-power consumption, low-cost, high-speed and high-bandwidth IC device integrating a powerful FPGA device and an embedded Dual-Core Cortex-A9 ARM Hard Processor System (HPS) enabling its use in different kinds of projects. These two are internally connected using a high-bandwidth interconnect backbone. For more information on this device, Intel has a very extense and precise [Cyclone V Device Handbook](https://www.intel.co.jp/content/dam/altera-www/global/ja_JP/pdfs/literature/hb/cyclone-v/cyclone5_handbook.pdf), which covers all the essential things of this core.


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