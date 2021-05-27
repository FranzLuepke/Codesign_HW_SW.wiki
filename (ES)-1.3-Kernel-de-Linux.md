The Linux kernel is a free and open-source, monolithic, modular, multitasking and Unix-like operating system kernel.

***

# Root File System (rootfs)



# Kernel space and User space
A module runs in the kernel space and applications run in the user space.

## Kernel space

### Kernel modules

* Go to your module's folder in root:
cd /root/<your-module-path>

* Insert your module:
`insmod <module>.ko`

* Check if your module was inserted:
`lsmod`

* Write (in this example a 0) to your running module:
`echo -n -e '\x0' > /dev/<dev-module-name>`

* Check your modules printk log:
`tail -30 /var/log/kern.log`

# Additional links
### General
* [Compiling Linux Kernel and Root Filesystem](https://rocketboards.org/foswiki/Documentation/A10GSRDV1501CompilingLinuxKernel)
* [Explaining kernel space with a real world example](http://www.diva-portal.org/smash/get/diva2:546725/FULLTEXT01.pdf)
### Linux Kernel
[Is Linux an Operating System or a Kernel?](https://www.fosslinux.com/42926/is-linux-an-operating-system-or-a-kernel.htm)
### Root File System (rootfs)
* [Chapter 3. The Root Filesystem](https://refspecs.linuxfoundation.org/FHS_3.0/fhs/ch03.html#purpose2)
* [3.2. The root filesystem](https://tldp.org/LDP/sag/html/root-fs.html)


