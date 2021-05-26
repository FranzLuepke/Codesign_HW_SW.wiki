Welcome to the Codesign_HW_SW wiki!

# Wiki Pages

* [Home](https://github.com/FranzLuepke/Codesign_HW_SW/wiki)
* [1. Key Concepts](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.-Key-Concepts)
  * [1.1 Boot Stages](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.1-Boot-Stages)
  * [1.2 DE0 Nano SoC](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.2-DE0-Nano-SoC)
  * [1.3 Platform Designer (formerly Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.3-Platform-Designer-(formerly-Qsys))
  * [1.4 Standard Interfaces](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.4-Standard-Interfaces)
  * [1.5 Device Tree](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.5-Device-Tree)
  * [1.6 Linux Kernel](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.6-Linux-Kernel)
  * [1.7 Intellectual Property (IP) components](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/1.7-Intellectual-Property-(IP)-components)
* [2. Installation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/2.-Installation)
* [3. Methodology](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.-Methodology)
  * [3.1 Ambient Configuration](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.1-Ambient-Configuration)
  * [3.2 Hardware Configuration and Synthetization](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2-Hardware-Configuration-and-Synthetization)
    * [3.2.1 Custom IP Component Creation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2.1-Custom-IP-Component-Creation)
    * [3.2.2 Platform Designer System Configuration](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2.2-Platform-Designer-System-Configuration)
    * [3.2.3 Hardware Description of Custom IP Components](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.2.3-Hardware-Description-of-Custom-IP-Components)
  * [3.3 Software Applications](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.3-Software-Applications)
    * [3.3.1 User space application](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.3.1-User-space-application)
    * [3.3.2 Kernel space application](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/3.3.2-Kernel-space-application)
* [FAQ](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/FAQ)

---

# Introduction

This wiki is intended to introduce the concepts related to hardware-software codesign using the DE0-Nano-SoC development Kit and to show a simple methodology to follow in order to implement a basic system that unifies hardware and software. Altough these concepts may be useful for design in different platforms, special focus is given in hardware found on this board.


IMPORTANT DIAGRAM

## Steps to integrate hardware module into software
1. Create IP component. (tcl file and source v file)
2. Connect new IP component to hardware modules and modify source v file.
3. Run tcl scripts and synthetize files.
4. Write userspace and kernelspace apps.
5. Run tests.

---

# Relevant links
## ARM DS
* [Linux Application Debugging Using DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/linux-application-debugging-using-ds-5)
* [SoCEDS and ARM Development Studio](https://rocketboards.org/foswiki/Documentation/SoCEDS)
* [Intel® SoC FPGA Embedded Development Suite (SoC EDS) User Guide](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_soc_eds.pdf)
* [Intel FPGA Software Installation and Licensing](https://www.intel.com/content/www/us/en/programmable/documentation/esc1425946071433.html#mwh1410890915788)
* [Adding New Compiler Toolchains to DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/adding-new-compiler-toolchains-to-ds-5)
* [Using an RSE connection to work with an ARM Linux target](https://developer.arm.com/documentation/dui0478/k/arm-ds-5-tutorials/using-an-rse-connection-to-work-with-an-arm-linux-target)
* [DS-5 Debugger menu and toolbar icons](https://developer.arm.com/documentation/dui0446/z/ds-5-debug-perspectives-and-views/ds-5-debugger-menu-and-toolbar-icons)
## Quartus
* [Using USB Blaster / USB Blaster II under Linux](https://rocketboards.org/foswiki/Documentation/UsingUSBBlasterUnderLinux)
## Verilog
* [Verilog assing statement](https://www.chipverify.com/verilog/verilog-assign-statement)
## Embedded Linux
* [Building embedded Linux for the Terasic DE10-Nano (and other Cyclone V SoC FPGAs)](https://bitlog.it/20170820_building_embedded_linux_for_the_terasic_de10-nano.html)