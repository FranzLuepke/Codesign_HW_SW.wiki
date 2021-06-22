# Hardware Synthesis

# Open Quartus Project

1. Open Quartus Prime Lite

![01_Open_Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/01_Open_Quartus.png)

2. Go to _File_ > _Open Project_.

![02_Open_Project](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/02_Open_Project.png)

### In the _Open Project_ window.
3. Go to the your Quartus project path

![03_Project_Path](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/03_Project_Path.png)

4. Select the .qpf project file.

![04_Select_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/04_Select_File.png)

5. Press _Open_ button.

![05_Open_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/05_Open_File.png)

# Generating SRAM Object File (.sof)

1. Open Quartus and Quartus Project

2. Go to _Processing_ > _Start Compilation_ to synthetize the FPGA hardware.

![06_Start_Compilation](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/SRAM_Object_File/06_Start_Compilation.png)

7. Wait till the synthetization ends (This process may take several minutes).


8. Check that the SOF file was created.


***

# Generation of raw binary file (.rbf)

1. Open Quartus Prime Lite

![01_Open_Quartus](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/01_Open_Quartus.png)

2. Open the project. (The .sof file must be generated, if not, follow the steps in the previous section "Generating SRAM Object File (.sof)").

![02_Open_Project](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/02_Open_Project.png)

3. Go to _File_ > _Convert Programming Files..._.

![03_Convert_Files](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/03_Convert_Files.png)

4. A new emergent window named _Convert Programming File_ is opened.

![04_Convert_Programming_File_window](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/04_Convert_Programming_File_window.png)

### In the _Convert Programming File_ window
5. Select _Raw Binary File (.rbf)_ in _Programming file type:_ from the _Output programming file_ section.

![05_Raw_Binary_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/05_Raw_Binary_File.png)

6. Select _Passive Parallel x16_ in _Mode:_.

![06_Mode](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/06_Mode.png)

7. Choose a name for the file in _File name:_ (soc_system.rbf is recommended).

![07_File_Name](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/07_File_Name.png)

8. Select _SOF Data_ item from the files list in the _Input files to convert_ section.

![08_SOF_Data](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/08_SOF_Data.png)

9. Then press the _Add File..._ button.

![09_Add_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/09_Add_File.png)

### In the _Select Input File_ window
10. Choose the SOF file that was created in the synthetization.

![10_SOF_File](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/10_SOF_File.png)

11. Press _Open_ button.

![11_SOF_File_Open](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/11_SOF_File_Open.png)

### In the _Convert Programming File_ window
12. Press the _Generate_ button in the _Convert Programming File_ window.

![12_Generate](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/12_Generate.png)

13. Press the _Close_ button to end.

![13_Close](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/3_Methodology/3.2.4_Binary_File/Raw_Binary_File/13_Close.png)

***

# Relevant Links
* [Compiling Hardware Design](https://rocketboards.org/foswiki/Documentation/GSRDCompileHardwareDesign)