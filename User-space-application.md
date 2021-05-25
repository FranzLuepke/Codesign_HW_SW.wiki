Is the system of memory allocation used to run applications.

# Understanding user space


# Memory mapping

## HPS header file

### Creating hps_0.h

`~/intelFPGA/19.1/embedded/embedded_command_shell.sh`

`export PATH=$PATH:~/intelFPGA_lite/19.1/quartus/sopc_builder/bin`

`cd /home/franz/Codesign_HW_SW/software/userspace`

`sopc-create-header-files ../../Quartus_Files/soc_system.sopcinfo --single hps_0.h --module hps_0`


## Using mmap