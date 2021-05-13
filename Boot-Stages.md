# Introduction
The booting process is the sequence that is followed at a system startup when is turned on. Every system has its own boot flow depending on the hardware, operating system and required configuration. This process can be handle from many different devices called _boot devices_ as will be a hard disk drive, a USB, a CD, or even an SD card.

# Cyclone V Boot Flow
There are different boot stages depending on the board, but the general boot stages are similar between boards. In this section we will analyze the Cyclone V boot flow. In this case, the _boot device_ is an SD card that can be inserted in the development board SD card slot. All these stages occur whenever the system is power up and lead to the FPGA configuration and HPS system startup. 

## Reset
It begins when the 

## Boot ROM
It starts with the reset vector address in the Boot ROM address space.

It is responsible for:
* Detecting the boot source.
* Initialize the HPS.
* Loading the preloader stage from Flash to OCRAM.

## PreLoader

It is responsible for:
* Making additional HPS initialization.
* Start the SDRAM.
* Loading the next stage.

## U-Boot



## Linux



# Boot Sources

## SD/MMC

## QSPI

## NAND

## FPGA

For additional information about boot options for the Cyclone V refer to the following links:
* [Booting and Configuration Introduction](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/cyclone-v/cv_5400a.pdf)
* [AN 709: HPS SoC Boot Guide - Cyclone V SoC Development Kit](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/an/an709.pdf)