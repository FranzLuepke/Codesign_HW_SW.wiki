Is the system of memory allocation used to run applications.

# Understanding user space


# Memory mapping

## HPS header file

### Creating hps_0.h

`~/intelFPGA/19.1/embedded/embedded_command_shell.sh`

* Add _sopc_builder_ binary files to the _PATH_

`export PATH=$PATH:~/intelFPGA_lite/19.1/quartus/sopc_builder/bin`

* Go to the user space folder

`cd <path-to-codesign-project>/Codesign_HW_SW/software/userspace`

* Run the _sopc-create-header-files_ command with the following arguments

`sopc-create-header-files ../../Quartus_Files/soc_system.sopcinfo --single hps_0.h --module hps_0`

## User space app creation

To make a user space application that interacts with an IP component the following code sections must be taken into consideration:

* Including important Libraries

`#include <stdio.h>`

`#include <fcntl.h>`

`#include <stdlib.h>`

`#include <unistd.h>`

`#include <error.h>`

`#include <stdint.h>`

`#include <sys/mman.h>`

### Lighweight bridge memory base address and span

`#define HPS_TO_FPGA_LW_BASE 0xFF200000`

`#define HPS_TO_FPGA_LW_SPAN 0x0020000`

### Use the `open` command from _fcntl.h_ header file


`devmem_fd = open("/dev/mem", O_RDWR | O_SYNC);`

### 

`lw_bridge_map = (uint32_t*)mmap(NULL, HPS_TO_FPGA_LW_SPAN, PROT_READ|PROT_WRITE, MAP_SHARED, devmem_fd, HPS_TO_FPGA_LW_BASE);`