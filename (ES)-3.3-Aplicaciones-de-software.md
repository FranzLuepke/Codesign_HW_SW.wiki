Software applications to read from and write to the custom IP components.

# [3.3.1 Aplicaciones de espacio de usuario (User space)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.3.1-Aplicaciones-de.espacio-de-usuario-(User-space))

Using `/dev/mem`.

***

# [3.3.2 Aplicaciones de espacio de usuario (Kernel space)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.3.2-Aplicaciones-de-espacio-de-usuario-(Kernel-space))

To be able to communicate with the IP components created in Platform Designer from the software is necessary to know how to "speak" with them in an appropiate way, there is where drivers come to scene, the software pieces are the ones responsible for making the translations between software and hardware, for that reason these need special attention in the design process.

Using `/dev/custom_component`.