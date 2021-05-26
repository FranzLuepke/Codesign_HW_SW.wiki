Bienvenido a la wiki Codesign_HW_SW!

# Introducción

Este wiki introduce los conceptos relacionados al codiseño hardware-software usando el kit de desarrollo DE0-Nano-SoC y mostrar una metodología sencilla para seguir para implementar el sistema básico que unifica el hardware y el software. Aunque estos conceptos pueden ser de utilidad para el diseño en otras plataformas, el foco principal es el hardware encontrado en esta tarjeta.

DIAGRAMA

## Pasos para integrar el módulo de hardware module al software
1. Crear componente IP (Archivo tcl y archivo fuente v).
2. Conectar nuevo componente IP a los módulos de hardware y modificar el archivo princial v.
3. Correr los scripts tcl y los archivos de síntesis.
4. Escribir las aplicaciónes de espacio de usuario y kernel.
5. Correr pruebas.

---

# Link importantes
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