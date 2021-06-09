[Table of contents](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-Table-of-contents)
# Introduction

This wiki is intended to introduce the concepts related to hardware-software codesign using the DE0-Nano-SoC development Kit and to show a simple methodology to follow in order to implement a basic system that unifies hardware and software. Although these concepts may be useful for design in different platforms, special focus is given in hardware found on this board.

# Hardware Software Codesign

This guide is based on the necessary steps to connect hardware moduels design in an FPGA to the user space through 2 approximations, one is from user space through the memory device and the other is from kernel space. The main focus of this guide is shown in the next image.

![Hardware_software_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Hardware_software_block_diagram.png)

## User space app

Por medio del uso de mmap es posible escribir a distintas partes de la memoria para conectarse al hardware a través de memoria virtual.

![User_space_app_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/User_space_app_block_diagram.png)

## Kernel space app

Por medio de la implementación de drivers es posible escribir a distintas a componentes IP en la FPGA e interactuar de manera directa con el hardware.

![Kernel_space_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Kernel_space_block_diagram.png)


# Work flow

La metodología de codiseño se basa en los siguiente pasos a seguir para logar conectar el módulo de hardware hasta el usuario.

![Codesign Flow](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Codesign_flow.png)

1. Create IP component. (tcl file and source v file)
2. Connect new IP component to hardware modules and modify source v file.
3. Run tcl scripts and synthetize files.
4. Write userspace and kernelspace apps.
5. Run tests.

***

# Main Sections

## [1. Key Concepts](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-1.-Key-Concepts)

This section focuses on the most relevant topics to understand for the codesign process to take place for the particular case of the DE0 Nano SoC Development Board. Although other topics may be necessary, the topics in this section are not so commonly treated, for that reason a short, basic explanation and links to full detailed explanation are given in each of them.

## [2. Installation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.-Installation)

To work with the DE0 Nano SoC appropiately some software is required and the environment needs to be appropiately set, this section aims to explain this important software, where to find the installers and how to install it.

## [3. Methodology](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.-Methodology)

This section was divided into 3 main phases, configuration, hardware implementation (only the required for software) and software implementation.

## [FAQ](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/FAQ)

The Frequently Asked Question section considers many of the questions that may arise while working in the codesign process for the DE0 Nano SoC.