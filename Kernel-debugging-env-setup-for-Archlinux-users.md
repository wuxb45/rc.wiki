A few scripts are appended at the end of this page for reference.
 
# Create a rootfs
* Create a disk image (qemu-img: arch.qcow2)
* (Optional, recommended) create a COW image (qemu-img: cow.qcow2 over arch.qcow2).
* Access the disk image as a partition (qemu-nbd: ?.qcow2 -> /dev/nbd0)
* Format filesystem (mkfs.xfs /dev/nbd0) Don't need a partition table.
* Mount the filesystem (mount /dev/nbd0 /mnt)
* Install Archlinux as usual, add all necessary packages.

We don't need a bootloader. A regular linux kernel package is recommended.
The rootfs can boot using the host linux kernel (/boot/vmlinuz-linux and initramfs-linux-fallback.img).

# Obtain a minimal config file

* Boot the VM, setup network so you can easily transfer files or install new packages.
The following steps should be done inside the VM.

* Download a recent linux package. git is too slow so a xz package at https://mirrors.edge.kernel.org/pub/linux/kernel/ is the most convenient.
This kernel version don't need be the one you're about to use/debug.
We only use it to generate a good config file with it.

* Unpack and enter the kernel code directory.
Now, download the Archlinux linux config from https://github.com/archlinux/svntogit-packages/tree/packages/linux/trunk,
save the config file as ".config".

* `make olddefconfig` This refreshes the config file and add missing entries if any.

* `make localyesconfig` This removes the currently unused modules to save time and space, and set to build all loaded modules into the kernel, so we won't need to load modules with the debugging kernel.

* Copy the .config file and transfer it to the host for future use. This config file should be good even if you change kernel versions in the future.

# Compile the Linux kernel for debugging

* On the host, copy the .config file to the kernel source code that you're going to build.

* `make olddefconfig` This can be omitted. But it's recommended to use it when you switch to different kernel versions.

* `make all` This will create vmlinux and bzImage. We will need both to boot the VM and do debugging.

* During the build process, you may find a few modules are still created (e.g., XEN). It's ok to ignore them. You can also clean them by manually disabling those modules with `make menuconfig`

We will use the bzImage to boot the VM, and use the vmlinux for debugging with GDB.
This kernel do not depend modules so we don't need a initrd.

# boot qemu and debug with GDB
Make a few changes to the qemu commands:
* -s -S for waiting GDB at localhost:1234
* -kernel PATH_TO_bzImage
* -append nokaslr (and other existing arguments)

Now, when the qemu starts, you can attach to it from another shell (better use a .gdbinit)
* gdb> target remote localhost:1234
* sym PATH_TO_vmlinux
* b function name
* c
