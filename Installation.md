# Installation Guide

[Download Center for FPGAs](https://www.intel.com/content/www/us/en/programmable/downloads/download-center.html)
> ## Tools
* Quartus Prime Lite 19.1.0
* Intel SoC FPGA Embedded Development Suite
* Arm* Development Studio for Intel® SoC FPGA

---

# Quartus Prime Lite 19.1.0
[Quartus Prime Lite Edition](https://fpgasoftware.intel.com/19.1/?edition=lite&platform=linux&product=modelsim_ae#tabs-2)
> ## Requirements
* Windows or Linux workstation
* Minimum disk space: At least 36 GB
* Recommended physical RAM (Cyclone V): 6-8 GB

> ## Files to download
1. Choose "Lite" in "Select edition".
2. Choose "19.1" in "Select release".
3. Choose "Linux" in "Operating System".
4. Go to "Individual Files" tab.
5. Download the following files:
> > * Quartus Prime (includes Nios II EDS) (1.8 GB)
> > * ModelSim-Intel FPGA Edition (includes Starter Edition) (998.7 MB)
> > * Cyclone V device support (1.3 GB)
> ## Installation
> > ### Prerrequisites
> > > `sudo apt install libc6:i386 libncurses5:i386 libxtst6:i386 libxft2:i386 libc6:i386 libncurses5:i386 libstdc++6:i386 libc6-dev-i386 libxft2 lib32ncurses5  libpng16-16 libqt5xml5 liblzma-dev`

> > > > Taken from [here](https://www.intel.com/content/altera-www/global/en_us/index/support/support-resources/knowledge-base/tools/2019/why-does-my-quartus-prime-18-1-fail-to-run-on-ubuntu-18-04-lts-.html).

> > > `sudo apt update`

> > ### Quartus install
> > > ./QuartusLiteSetup-19.1.0.670-linux.run

> > > IMGS

> ## Licensing
> > Open Quartus and then go to:
> > > Tools > Options > License Setup

> > Click the "Download License" button.

> > > IMG

> > Choose the "Connect to the Altera Self-Service Licensing Center" radio button and then "OK".

> > > IMG

> > Sign In

> ## Open Quartus with terminal
> > `~/intelFPGA_lite/19.1/quartus/bin`

> > `./quartus`

> ## USB Blaster/Blaster II
> [Using USB Blaster / USB Blaster II under Linux](https://rocketboards.org/foswiki/Documentation/UsingUSBBlasterUnderLinux)
> > ### USB Blaster II
> Create file `/etc/udev/rules.d/51-usbblaster.rules` and add the following lines:

> > > `# Intel FPGA Download Cable II`

> > > `SUBSYSTEMS=="usb", ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6010", MODE="0666"`

> > > `SUBSYSTEMS=="usb", ATTRS{idVendor}=="09fb", ATTRS{idProduct}=="6810", MODE="0666"`

> > Taken from: [Intel FPGA Download Cable II User Guide](https://www.intel.com/content/www/us/en/programmable/documentation/iga1446847781805.html#iga1447182620464)

---
# Intel SoC FPGA Embedded Development Suite

[Intel SoC FPGA Embedded Development Suite](https://fpgasoftware.intel.com/soceds/19.1/?edition=standard&platform=linux)

> Choose "Standard" in "Select edition".

> Choose "19.1" in "Select release".

> Choose "Linux" in "Operating System".

> 1. Download SoC EDS software.
> 2. Run the SoCEDSProSetup-19.1.0.240-linux.run file.

> When the files has been already downloaded, in the terminal go to the folder containing the file:

> > `chmod +x SoCEDSProSetup-19.1.0.240-linux.run`

> > `./SoCEDSProSetup-19.1.0.240-linux.run`

> > IMGS

---
# Arm* Development Studio for Intel® SoC FPGA


[Arm* Development Studio for Intel® SoC FPGA](https://fpgasoftware.intel.com/armds/2020.0/?platform=linux&download_manager=direct)

> Choose "2020.0" in "Select release"

> Choose "Linux" in "Operating System"

> Download "Arm* DS for Intel® SoC FPGA"


> ## Installation

> > IMGS

> ## Running
> 1. Start an Embedded Command Shell.
> > `~/intelFPGA/19.1/embedded/embedded_command_shell.sh`
> 2. Start an Arm DS Shell
> > `/opt/arm/developmentstudio-2020.1/bin/suite_exec -t "Arm Compiler 5" bash`
> 3. Run the command
> > `armds_ide`

> ## Licensing
> > [DS-5 Community Edition](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/editions/customized-editions/intel-soc-fpga/community-edition)


---
# GNU Debugger (remote server)

> "GDB is a source-level debugger, capable of breaking programs at any specific line, displaying variable values, and determining where errors occurred. Currently, gdb supports C, C++, D, Objective-C, Fortran, Java, OpenCL C, Pascal, assembly, Modula-2, Go, and Ada. A must-have for any serious programmer. . This package contains gdbserver. Install this to debug remotely from another system where GDB is installed."

> Taken from: [How to Install gdbserver in Ubuntu 18.04](https://www.howtoinstall.me/ubuntu/18-04/gdbserver/)


> ## Installation
> > `sudo apt update`

> > `sudo apt install gdbserver`

---
# Control version with git

> ## Installation
> > `sudo apt update`

> > `sudo apt install git`

> ### Check git version
> > `git --version`

---
# Troubleshooting

> ## Problems with HDL generation in Quartus 19.1
> > ### Can't locate Getopt/Long.pm
> > > #### Error
> > > > Can't locate Getopt/Long.pm in @INC (you may need to install the Getopt::Long module)
> > > #### Solution
> > > * Install the following library:
> > > > `sudo apt install libgetopt-simple-perl`
> > > * Go to perl/bin/ directory:
> > > > `cd <your-quartus-installation-path>/intelFPGA_lite/19.1/quartus/linux64/perl/bin/`
> > > * Make a copy of perl directory:
> > > > `mv perl perl_old`
> > > * Make a link to new install perl:
> > > > `ln -s /usr/bin/perl`
> > > * Relaunch Quartus.
> > > #### References
> > > > Solution taken from [here](http://www.armadeus.org/wiki/index.php?title=Quartus_installation_on_Linux#Perl_Getopt::Long). ("Version 19.1 prime lite" section)
---
# Links
> ## ARM DS
* [Linux Application Debugging Using DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/linux-application-debugging-using-ds-5)
* [SoCEDS and ARM Development Studio](https://rocketboards.org/foswiki/Documentation/SoCEDS)
* [Intel® SoC FPGA Embedded Development Suite (SoC EDS) User Guide](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/ug/ug_soc_eds.pdf)
* [Intel FPGA Software Installation and Licensing](https://www.intel.com/content/www/us/en/programmable/documentation/esc1425946071433.html#mwh1410890915788)
* [Adding New Compiler Toolchains to DS-5](https://developer.arm.com/tools-and-software/embedded/legacy-tools/ds-5-development-studio/resources/tutorials/adding-new-compiler-toolchains-to-ds-5)
* [Using an RSE connection to work with an ARM Linux target](https://developer.arm.com/documentation/dui0478/k/arm-ds-5-tutorials/using-an-rse-connection-to-work-with-an-arm-linux-target)
* [DS-5 Debugger menu and toolbar icons](https://developer.arm.com/documentation/dui0446/z/ds-5-debug-perspectives-and-views/ds-5-debugger-menu-and-toolbar-icons)
> ## Quartus
> * [Using USB Blaster / USB Blaster II under Linux](https://rocketboards.org/foswiki/Documentation/UsingUSBBlasterUnderLinux)
> ## Verilog
* [Verilog assing statement](https://www.chipverify.com/verilog/verilog-assign-statement)
> ## Embedded Linux
* [Building embedded Linux for the Terasic DE10-Nano (and other Cyclone V SoC FPGAs)](https://bitlog.it/20170820_building_embedded_linux_for_the_terasic_de10-nano.html)
> ## Troubleshooting
* [Can't locate Getopt/Long.pm when generating a Qsys Project](https://community.intel.com/t5/Intel-Quartus-Prime-Software/Can-t-locate-Getopt-Long-pm-when-generating-a-Qsys-Project/m-p/734471)
* [Does Platform Designer work on Ubuntu 18.04?](https://community.intel.com/t5/FPGA-SoC-And-CPLD-Boards-And/Does-Platform-Designer-work-on-Ubuntu-18-04/td-p/724025)
