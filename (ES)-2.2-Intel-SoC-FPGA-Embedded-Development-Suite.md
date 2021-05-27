
# Files to download

1. Go to [Intel SoC FPGA Embedded Development Suite](https://fpgasoftware.intel.com/soceds/19.1/?edition=standard&platform=linux)
2. Choose "Standard" in "Select edition".
3. Choose "19.1" in "Select release".
4. Choose your operating system (in this case "Linux") in "Operating System".
5. Download "Intel SoC FPGA Embedded Development Suite Standard Edition" (2.4 GB).

# Installation

In the Linux terminal:

1. Locate the _SoCEDSProSetup-19.1.0.240-linux.run_ file downloaded in the previous section.
```bash
cd  <your-SoC-EDS-Setup-download-path>
```
2. Use `chmod` command to make _SoCEDSProSetup-19.1.0.240-linux.run_ file executable with the argument `+x`.
```bash
chmod +x SoCEDSProSetup-19.1.0.240-linux.run
```

3. Run the _SoCEDSProSetup-19.1.0.240-linux.run_ with the following command.
```bash
./SoCEDSProSetup-19.1.0.240-linux.run
```

In the "Installing Intel SoC FPGA Embedded Development Suite Standard Edition 19.1.0.670":

4. In the main **Setup** window that appears click "Next >".
> IMG

5. In the **License Agreement** window choose "I accept the agreement" and then click "Next >".
> IMG

6. In the **Installation Directory** window choose your installation path (custom installation folder is recommend) and then click "Next >".
> IMG

7. In the **Select Components** window choose "Intel SoC FPGA Embedded Development Suite Standard" and "Quartus Prime Programmer and Tools" and then click "Next >".
> IMG

8. In the **Ready to Install** window check the information is rigth and then click "Next >".
> IMG

9. Wait till the installation finishes.
> IMG

10. In the **Installation Complete** window you can decide to install "DS-5" by selecting "Launch DS-5 installation" and then click "Finish".
> IMG

# Relevant Links
* [Altera SoC Embedded Design Suite User Guide](https://www.intel.co.jp/content/dam/altera-www/global/ja_JP/pdfs/literature/ug/ug_soc_eds.pdf)
* [Intel SoC FPGA Embedded Development Suite (SoC EDS) User Guide](https://www.intel.com/content/www/us/en/programmable/documentation/lro1402536290550.html)