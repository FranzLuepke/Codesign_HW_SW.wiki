[Tabla de contenidos](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-Tabla-de-contenidos)
# Introducción

Este wiki introduce los conceptos relacionados al codiseño hardware-software usando el kit de desarrollo DE0-Nano-SoC y mostrar una metodología sencilla para seguir para implementar el sistema básico que unifica el hardware y el software. Aunque estos conceptos pueden ser de utilidad para el diseño en otras plataformas, el foco principal es el hardware encontrado en esta tarjeta.

# Codiseño Hardware Software

Esta guía se basa en la implementación necesaria para conectar módulos de hardware diseñados en una FPGA al espacio de usuario de Linux por 2 aproximaciones, una a través de la memoria y otra a través de módulos de kernel. Como se muestra en el siguiente diagrama.

![Hardware_software_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Hardware_software_block_diagram.png)

## Aplicación de espacio de usuario

Por medio del uso de mmap es posible escribir a distintas partes de la memoria para conectarse al hardware a través de memoria virtual.

![User_space_app_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/User_space_app_block_diagram.png)

## Aplicación de espacio de kernel

Por medio de la implementación de drivers es posible escribir a distintas a componentes IP en la FPGA e interactuar de manera directa con el hardware.

![Kernel_space_block_diagram](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Kernel_space_block_diagram.png)


# Flujo de trabajo

La metodología de codiseño se basa en los siguiente pasos a seguir para logar conectar el módulo de hardware hasta el usuario.

![Codesign Flow](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/0_Home/Codesign_flow.png)

Los siguientes son los pasos para integrar el módulo de hardware module al software:
1. Crear componente IP (Archivo tcl y archivo fuente v).
2. Conectar nuevo componente IP a los módulos de hardware y modificar el archivo princial v.
3. Correr los scripts tcl y los archivos de síntesis.
4. Escribir las aplicaciónes de espacio de usuario y kernel.
5. Correr pruebas.

# Secciones principales de la guía

## [1. Conceptos Previos](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.-Conceptos-Previos)

This section focuses on the most relevant topics to understand for the codesign process to take place. Although other topics may be necessary, the topics in this section are not so commonly treated, for that reason a short, basic explanation and links to full detailed explanation are given in each of them.

## [2. Herramientas de software](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.-Herramientas-de-software)

To work with the DE0 Nano SoC appropiately some software is required and the environment needs to be appropiately set, this section aims to explain this important software, where to find the installers and how to install it.

## [3. Metodología](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.-Metodología)

This section was divided into 3 main phases, configuration, hardware implementation (only the required for software) and software implementation.

## [Preguntas más frecuentes](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/Preguntas-más-frecuentes)

The Frequently Asked Question section considers many of the questions that may arise while working in the codesign process for the DE0 Nano SoC.

# Most Relevant Links
* [Building embedded Linux for the Terasic DE10-Nano (and other Cyclone V SoC FPGAs)](https://bitlog.it/20170820_building_embedded_linux_for_the_terasic_de10-nano.html)
* [Embedded Linux Beginners Guide](https://rocketboards.org/foswiki/Documentation/EmbeddedLinuxBeginnerSGuide)
* [Linux Device Drivers](https://bootlin.com/doc/books/ldd3.pdf)