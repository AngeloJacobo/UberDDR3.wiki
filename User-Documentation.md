The goal of this documentation is to enable smooth transition when using this DDR3 memory controller IP and will not elaborate on every details of the verilog design files, thus this will be as short as reasonably as possible.

# Specifications and Brief Description



# Getting Started
The recommended way to instantiate this IP is to use the top module `rtl/ddr3_top.v`, a template for instantiation is also included in that file. The first thing to edit are the parameters:

| Parameter | Function |
| :---:        |     :---       | 
| CONTROLLER_CLK_PERIOD   | clock period of the controller interface in picoseconds. Tested values range from `12_000` ps (83.33 MHz) to `10_000` ps (100 MHz).     | 
| DDR3_CLK_PERIOD     | clock period of the DDR3 RAM device in picoseconds which must be 1/4 of the `CONTROLLER_CLK_PERIOD`. Tested values range from `3_000` ps (333.33 MHz) to `2_500` ps (400 MHz).     |
| ROW_BITS     | width of row address. Use chapter _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as a guide. Possible values range from `12` to `16`.     |
| COL_BITS     | width of column address. Use chapter _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as a guide. Possible values range from `10` to `12`.     |
| BA_BITS     | width of bank address. Use chapter _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as a guide. Usual value is `3`.      |
| DQ_BITS     | device width Use chapter _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as a guide. Usual value is `3`.     |
| LANES     | number of DDR3 device to be controlled   |
| WB2_ADDR_BITS | width of 2nd wishbone address bus (only relevant if SECOND_WISHBONE = 1)   |
| WB2_DATA_BITS  | width of 2nd wishbone data bus (only relevant if SECOND_WISHBONE = 1)  |
| OPT_LOWPOWER  | _has no effect yet_ |
| OPT_BUS_ABORT  | _has no effect yet_ |


* CONTROLLER_CLK_PERIOD = clock period of the controller interface in picoseconds. Tested values range from 12_000 ps (83.33 MHz) to 10_000 ps (100 MHz).
* DDR3_CLK_PERIOD = clock period of the controller interface in picoseconds and must be 4x of `CONTROLLER_CLK_PERIOD`. Tested values range from 3_000 ps (333.33 MHz) to 2_500 ps (400 MHz).






