The Standard Interfaces are used in components to interface with Platform Designer interconnect. 

Platform Designer supports the following standard interfaces:
* Avalon Memory-Mapped (Avalon-MM)
* Avalon Streaming Interface (Avalon-ST)
* Arm Advanced Microcontroller Bus Architecture Advanced eXtensible Interface (Arm AMBA AXI)

# Required signals

## Clock
Is a single signal that is used to synchronize one or more interfaces in a component. It is one of the most important signal as every interface needs it. This signal can be an input, if it comes from a clock generator, or an ouput if the component generates a signal clock (for example a prescaler or a PLL).

## Reset
Is a single signal used to restart the component's function. It is also essential to have it in every component. This signal can be active low or active high, indicating that the reset works with a logical 0 or a logical one. It can be an input or an output, and it can also come with another single signal usually called _reset_req_, which is works like a pre reset indicator useful to protect against asynchronous inputs.


# Bus

# Bridge

## Advanced eXtensible Interface (AXI) Bridge

The DE0-Nano SoC HPS has the following bridges:

* HPS-FPGA Bridge.
* Lightweight HPS-FPGA Bridge.

![AXI_Bridge_Block](https://github.com/FranzLuepke/Codesign_HW_SW/blob/main/imgs/AXI_Bridge_Block.png)