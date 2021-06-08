# Introduction

This wiki is intended to introduce the concepts related to hardware-software codesign using the DE0-Nano-SoC development Kit and to show a simple methodology to follow in order to implement a basic system that unifies hardware and software. Although these concepts may be useful for design in different platforms, special focus is given in hardware found on this board.


![Codesign Flow](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Codesign_Flow.png)

## Steps to integrate hardware module into software
1. Create IP component. (tcl file and source v file)
2. Connect new IP component to hardware modules and modify source v file.
3. Run tcl scripts and synthetize files.
4. Write userspace and kernelspace apps.
5. Run tests.

![Codesign Steps](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/HardwareSoftwareProcess.png)IMPORTANT DIAGRAM

***

# Main Sections

## [1. Key Concepts](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-1.-Key-Concepts)

This section focuses on the most relevant topics to understand for the codesign process to take place. Although other topics may be necessary, the topics in this section are not so commonly treated, for that reason a short, basic explanation and links to full detailed explanation are given in each of them.

## [2. Installation](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-2.-Installation)

To work with the DE0 Nano SoC appropiately some software is required and the environment needs to be appropiately set, this section aims to explain this important software, where to find the installers and how to install it.

## [3. Methodology](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(EN)-3.-Methodology)

This section was divided into 3 main phases, configuration, hardware implementation (only the required for software) and software implementation.

## [FAQ](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/FAQ)

The Frequently Asked Question section considers many of the questions that may arise while working in the codesign process for the DE0 Nano SoC.