Para que el sistema funcione con la FPGA a través del HPS deben existir una gran cantidad de configuraciones. Afortunadamente, la mayoría de estas configuraciones ya están hechas en el proyecto de referencia **GHRD**, el cual provee de una conexión básica entre la FPGA y el HPS. Este sistema viene listo para que nuevos componentes IP puedan ser incluidos y creados. Se puede refiere a [1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés))
para mayor información. Si ya creó un componente IP personalizado (encontrado en [3.2.1 Creación de componentes IP personalizados](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2.1-Creación-de-componentes-IP-personalizados)) puede agregarlo y conectarlo al sistema. Esta sección explica como se hace este proceso.

## Conceptos clave usados en esta sección

* [2.1.1 Platform Designer (anteriormente Qsys)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1.1-Platform-Designer-(anteriormente-Qsys))

***

# Componentes básico de GHRD Platform Designer

* hps_0
* hps_only_master
* fpga_only_master
* sysid_qsys
* clk_0
* onchip_memory2_0
* intr_capturer_0
* jtag_uart

***

# Agregando nuevos componentes IP a Platform Designer

In Platform Designer main window:
1. In the IP Catalog tab search the desired IP Component and selected it.
2. Click in the "Add..." button.

A new emergent window appear with the **Block Diagram** and **Parameters**:
3. Choose the desired parameters (if the are parameters to be selected).
4. Click on "Finish".

***

# Connecting Platform Designer IP Component



Return to [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)