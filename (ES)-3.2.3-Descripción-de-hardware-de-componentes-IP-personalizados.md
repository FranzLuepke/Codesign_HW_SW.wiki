Managing the custom IP Component functionality is done by describing it using a hardware description language (HDL) such as Verilog, VHDL oy SystemVerilog.

```verilog
```

```verilog
// avalon_module.v
`timescale 1 ps / 1 ps
module avalon_module
(
	input			avs_s0_address,		// avs_s0.address
	input			avs_s0_read,		// .read
	output signed	[31:0]	avs_s0_readdata,	// .readdata
	input			avs_s0_write,		// .write
	input signed	[31:0]	avs_s0_writedata,	// .writedata
	output			avs_s0_waitrequest,	// .waitrequest
	input			clock_clk,		// clock.clk
	input			reset_reset,		// reset.reset
	input		[31:0]	conduit			// conduit.new_signal
);
	// ASSIGNS
	assign			avs_s0_readdata	= 32'd0;
	assign			waitrequest	= (waitFlag && avs_s0_read);
endmodule
```


Regresar a [3.2 Configuración de hardware y sintetización](https://github.com/FranzLuepke/Codesign_HW_SW/wiki/(ES)-3.2-Configuración-de-hardware-y-sintetización)
