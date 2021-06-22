# Hardware Synthesis


# Generating SRAM Object File (.sof)

1. Open Quartus Prime Lite

2. Go to _File_ > _Open Project_.

### In the _Open Project_ window.
3. Go to the your Quartus project path


4. Select the .qpf project file.


5. Press _Open_ button.


6. Go to _Processing_ > _Start Compilation_ to synthetize the FPGA hardware.


7. Wait till the synthetization ends (This process may take several minutes).


8. Check that the SOF file was created.


***

# Generation of raw binary file (.rbf)

1. Open Quartus Prime Lite


2. Open the project. (The .sof file must be generated, if not, follow the steps in the previous section "Generating SRAM Object File (.sof)").


3. Go to _File_ > _Convert Programming Files..._.


4. A new emergent window named _Convert Programming File_ is opened.


### In the _Convert Programming File_ window
5. Select _Raw Binary File (.rbf)_ in _Programming file type:_ from the _Output programming file_ section.


6. Select _Passive Parallel x16_ in _Mode:_.


7. Choose a name for the file in _File name:_ (soc_system.rbf is recommended).


8. Select _SOF Data_ item from the files list in the _Input files to convert_ section.


9. Then press the _Add File..._ button.

### In the _Select Input File_ window
10. Choose the SOF file that was created in the synthetization.


11. Press _Open_ button.


### In the _Convert Programming File_ window
12. Press the _Generate_ button in the _Convert Programming File_ window.


13. Press the _Close_ button to end.


***

# Relevant Links
* [Compiling Hardware Design](https://rocketboards.org/foswiki/Documentation/GSRDCompileHardwareDesign)