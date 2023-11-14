The goal of this documentation is to enable smooth transition when using this DDR3 memory controller IP and will not elaborate on every details of the verilog design files, thus this will be as short as reasonably as possible.

# Specifications and Brief Description



# Getting Started
The recommended way to instantiate this IP is to use the top module `rtl/ddr3_top.v`, a template for instantiation is also included in that file. The first thing to edit are the parameters:

| Parameter | Function |
| :---:        |     :---:       | 
| CONTROLLER_CLK_PERIOD   | clock period of the controller interface in picoseconds     | 
| DDR3_CLK_PERIOD     | clock period of the DDR3 RAM device in picoseconds which must be 1/4 of the CONTROLLER_CLK_PERIOD      |
| ROW_BITS     | width of DDR3 row address (use _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as guide)     |
| COL_BITS     | width of DDR3 column address (use _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as guide)     |
| BA_BITS     | width of DDR3 bank address (use _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as guide)     |
| DQ_BITS     | device width (use _2.11 DDR3 SDRAM Addressing_ from [JEDEC DDR3 doc](https://www.jedec.org/sites/default/files/docs/JESD79-3F.pdf) as guide)     |
| LANES     | number of DDR3 device to be controlled   |
| WB2_ADDR_BITS | width of 2nd wishbone address bus (only relevant if SECOND_WISHBONE = 1)   |
| WB2_DATA_BITS  | width of 2nd wishbone data bus (only relevant if SECOND_WISHBONE = 1)  |
| OPT_LOWPOWER  | _has no effect yet_ |
| OPT_BUS_ABORT  | _has no effect yet_ |








