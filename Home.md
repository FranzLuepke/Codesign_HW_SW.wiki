Welcome to the Codesign_HW_SW wiki!

# Wiki Pages

* [Home](https://github.com/FranzLuepke/Codesign_HW_SW/wiki)
* [Installation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Installation)
* [Key Concepts](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Key-Concepts)
  * [Boot Stages](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Boot-Stages)
  * [DE0 Nano SoC](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/DE0-Nano-SoC)
  * [Platform Designer (formerly Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Platform-Designer-(formerly-Qsys))
  * [Standard Interfaces](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Standard-Interfaces)
  * [Device Tree](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Device-Tree)
  * [Linux Kernel](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Linux-Kernel)
* [Methodology](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Methodology)
  * [Ambient Configuration](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Ambient-Configuration)
  * [IP components creation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/IP-components-creation)
  * [Software Applications](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Software-Applications)
    * [User space application](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/User-space-application)
    * [Kernel space application](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Kernel-space-application)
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