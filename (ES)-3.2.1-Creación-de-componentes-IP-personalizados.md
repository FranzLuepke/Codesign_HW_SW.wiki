Platform Designer viene con un catálogo IP catalog que es capaz de generar nuevos components por medio de una herramientas llamada _Component Editor_. Si no conoce el término de componente IP puede referirse a la sección 
[1.6 Componentes de  Propiedad Intelectual (IP en inglés)](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-1.6-Componentes-de-Propiedad-Intelectual-(IP-en-inglés)).

## How to add a new Verilog IP component

1. [Abrir Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus)

2. [Abrir proyecto de Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-2.1-Quartus-Prime-Lite-19.1.0#open-quartus-project)

3. Abrir Platform Designer desde _Tools_ > _Platform Designer_.

![03_Open_Platform_Designer](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/03_Open_Platform_Designer.png)

4. Cuando aparezca la ventana de archivos, escoger el archivo .qsys del proyecto.

![04_Open_qsys_file](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/04_Open_qsys_file.png)

5. En la pestaña de _IP Catalog_ hacer click en el botón _New..._.

![05_New_IP](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/05_New_IP.png)

6. En  la nueva ventana llenar los campos de _Name:_, _Display name:_ y cualquier otro campo que considere para su componente IP.

![Component Editor](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/06%20-%20Component%20Editor.png)

7. Haga click en _Finish..._ para guardar su diseño.

![New component](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/07%20-%20New%20component.png)

8. En la nueva ventana de _Save Changes_ haga click en _Yes, Save_. Un nuevo archivo tcl debió crearse en la carpeta del proyecto con el nombre que escogió.

![Save changes](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/08%20-%20Save%20changes.png)

9. Busque el nuevo component IP component en la sección librería del _IP Catalog_. Si llenó el campo de _Group_ su componente debe de estar dentro de un menú con ese nombre.



10. Escoja su componente y haga click en _Edit..._.

Para este paso hay varias formas de configurar su componente IP:
  * Creación manual de señales.
  * Usando una plantilla
  * Con un archivo existente the Verilog, VHDL o System Verilog.

En esta guía usaremos una plantilla por ser el método más rápido, fácil y que requiere menos experiencia.

<!--- # Manual Creation of signals
11. In the new opened window go to the _Signals & Interfaces_ tab.
> IMG
12. In the container below _Name_ click on <<add interface>> and select _Clock Input_.
> IMG
13. Name your clock interface as you desire (clock is a good choice).
> IMG
14. Then click on <<add signal>> below the _Clock Input_ interface.
> IMG
15. Name your clock signal as you desire (clk is a good choice).
> IMG
16. Now click on <<add interface>> and select _Reset Input_.
> IMG
17. Name your reset interface as you desire (reset is a good choice).
> IMG
18. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
17. Name your reset signal as you desire (reset is a good choice).
> IMG
18. Now click on <<add interface>> and select _Reset Input_.
> IMG
19. Name your reset interface as you desire (reset is a good choice).
> IMG
20. Then click on <<add signal>> below the _Reset Input_ interface.
> IMG
21. Name your reset signal as you desire (reset is a good choice).
> IMG
--->

# Usando una plantilla
11. Desde el menú de _Templates_ escoger _Add Typical AXI4 Slave_.

![Typical AXI4 Slave template](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2011%20-%20Typical%20AXI4%20Slave%20template.png)

12. Ir a la pestaña _Signals & Interfaces_.

![Signals and Interfaces](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2012%20-%20Signals%20and%20Interfaces.png)

13. Ver las interfaces creadas y agregar nuevas de ser necesario.

![Address size](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2013%20-%20Address%20size.png)

14. Puede crear una señal de _Conduit_ si necesita expoenr una entrada o salida a la FPGA.

![Conduit](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2014%20-%20Conduit.png)

15. Crear una nueva interfaz de tipo _Conduit_.

![New Conduit](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2015%20-%20New%20Conduit.png)

16. Cambiar el nombre de la nueva interfaz creada.

![Change conduit name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2016%20-%20Change%20conduit%20name.png)

17. Asociar una señal de reset a la interfaz.

![Conduit reset signal](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2017%20-%20Conduit%20reset%20signal.png)

18. Crear una nueva señal _Conduit_.

![Conduit new signal](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2018%20-%20Conduit%20new%20signal.png)

19. Cambiar el nombre de la nueva señal _Cnduit_ como desee.

![Change signal name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2019%20-%20Change%20signal%20name.png)

20. Cambiar el tamaño de la señal por el valor deseado.

![Signal width](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2020%20-%20Signal%20width.png)

21. Las señales deben de estar listas ahora (agregue otras de requerirlo).

![Signals ready](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2021%20-%20Signals%20ready.png)

22. Crear el archivo de sintetización file a partir de las señales e interfaces en la pestaña de _File_.

![Create synthesis file](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2022%20-%20Create%20synthesis%20file.png)

23. Una nueva ventana emergente aparece para crear la plantilla HDL.

![Create HDL](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2023%20-%20Create%20HDL.png)

24. Escoja la ubicación de destino.

![Change HDL path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2024%20-%20Change%20HDL%20path.png)

25. Puede abrir el archivo en el explorador de archivo para escoger la ubicación de destino.

![Open window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2025%20-%20Open%20window.png)

26. Guarde su archivo HDL.

![New path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2026%20-%20New%20path.png)

27. Termine el diseño del componente IP haciendo click en _Finish..._.

![Finish](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2027%20-%20Finish.png)

28. Guarde los cambios haciendo click en _Yes, Save_.

![Save changes](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2028%20-%20Save%20changes.png)

29. Una nueva ventana aparece mostrando el proceso de guardado.

![Saving](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2029%20-%20Saving.png)

30. Al regresar a la ventana principal de _Platform Designer_ haga click en _Add..._ de la pestaña _IP Catalog_.

![Add](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2030%20-%20Add.png)

31. Una nueva ventana para agregar el componente aparece (configure los parámetros si hay en el diseño IP).

![Add window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2031%20-%20Add%20window.png)

32. Un nuevo componente aparece desconectado en la pestaña de _System Contents_.

![New IP added](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2032%20-%20New%20IP%20added.png)

33. Haga las conexiones deseadas.

![Interconnect](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2033%20-%20Interconnect.png)

34. Exporte sus señales _Conduit_ haciendo doble click en la columna _Export_ de la fila _Conduit_.

![Exporting](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2034%20-%20Exporting.png)

35. El _Conduit_ queda exportado a la FPGA.

![Exported](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2035%20-%20Exported.png)


36. Si dos componentes comparten la misma dirección aparecerá un error. Sino, puede saltar el paso 39.

![Base memory error](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2036%20-%20Base%20memory%20error.png)

37. Asigne la nueva direeción manualmente, o automaticamente al ir a la opción _System_ > _Assign Base Addresses_.

![New base address](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2037%20-%20New%20base%20address.png)

38. Guarde el sistema.

![Save](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2038%20-%20Save.png)

39. Haga click en _Generate HDL..._.

![Generate HDL](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2039%20-%20Generate%20HDL.png)

40. Haga click en _Generate_ en la nueva ventana.

![Generation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2040%20-%20Generation.png)

41. Una barra de progreso con mensajes aparecerá durante la generación.

![Generating](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2041%20-%20Generating.png)

36. Cuando la generación termine un mensaje similar al siguiente aparecerá.

![Generation completed](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.1_Custom_IP/(Template)%2035%20-%20Generation%20completed.png)


<!---
# With a Verilog, VHDL or System Verilog existing file
This method requires you to have a Verilog, VHDL or System Verilog file that mets the IP component signals standard.
11. Go to the _Files_ tab.
> IMG
12. Choose the _Add File..._ button
> IMG
--->

***

# Links de importancia
* [Making Qsys Component](https://people.ece.cornell.edu/land/courses/ece5760/DE1_SOC/Making_Qsys_Components_15_0.pdf)

Retornar a [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)