# Introducción
El proceso de arranque es la secuencia que sigue el sigue el sistema al ser encendido. Cada sistema tiene su propio proceso de arranque que depende del hardware, sistema operativo y la configuración requerida. Este proceso puede ser llevado a cabo desde muchos dispositivos llamados **dispositivos de arranque** (_boot devices_), como el disco duro, dispositivo USB, CD, o incluso desde una tarjeta SD.

![BootTimeStagesForLinux](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/BootTimeStagesForLinux.png)

---

# Flujo de arranque de Cyclone V
There are different boot stages depending on the board, but the general boot stages are similar between boards. In this section we will analyze the Cyclone V boot flow. In this case, the _boot device_ is an SD card that can be inserted in the development board SD card slot. All these stages occur whenever the system is power up and lead to the FPGA configuration and HPS system startup. 

![BootFlow](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/BootFlow.png)

## Reset
It begins when the reset state is released (for example at power up) and starts reading the reset exception address where the Boot ROM normally is.

## ROM de arranque
It starts with the reset vector address in the Boot ROM address space. It can't be modified as it a read only memory that is configured by the fabricant.

It is responsible for:
* Detecting the boot source.
* Initialize minimal HPS functions.
* Loading the preloader stage from Flash to OCRAM.

## Preloader
The preloader is the first user defined boot stage. This stage may load the boot loader (which will load the OS) or a Bare Metal Application.

It is responsible for:
* Making additional HPS initialization.
* Start the SDRAM.
* Loading the boot loader stage.

## Boot loader
The boot loader is in charge of loading the operating system and passing the software control to it. The boot loader runs in SDRAM, so is not limited by OCRAM size. It has typical responsibilities that are similar to the Preloader, except it does not need to bring up SDRAM. The Cyclone V uses U-Boot as the boot loader. The sources of the boot loader may be the same flash device that contains the preloader, a different flash device, or a communication interface.

### U-Boot
The U-Boot (Universal Boot Loader) is an open-source, primary boot loader used in embedded devices to package the instructions to boot the device's operating system kernel. It is available for a number of computer architectures, including 68k, ARM, Blackfin, MicroBlaze, MIPS, Nios, SuperH, PPC, RISC-V and x86.

## Operating System (OS)
The boot loader loads the OS stage which could be a Bare-Metal Application, RTOS or a kernel OS, as Linux.

### Linux
Linux is an operating system used in many computing devices such as personal computers, servers, smartphones, embedded systems and others. Many reasons are found for using Linux, but from them one of the most important in this guide is Linux’s built-in drivers that support plenty of devices, as the USB and ethernet ports of the development board and allow us to skip writing drivers for these. The developer can use these drivers for the devices and their high-level abstraction layers provided to use the devices.

## Aplicación

### Ubuntu

---

# Fuentes de arranque

## SD/MMC

## QSPI

## NAND

## FPGA

For additional information about boot options for the Cyclone V refer to the following links:
* [Booting and Configuration Introduction](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5400a.pdf)
* [AN 709: HPS SoC Boot Guide - Cyclone V SoC Development Kit](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an709.pdf)
* [Booting Your Computer](https://openbookproject.net/courses/intro2ict/hardware/booting.html)