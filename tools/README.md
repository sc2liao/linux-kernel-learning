# tools/

Scripts written during topic 01 (not written yet):
- setup script: install build dependencies and QEMU in WSL2 Ubuntu
- kernel build script
- QEMU run script (kernel + initramfs, serial console, optional gdb)

Draft package list for Ubuntu (unverified, test in topic 01):
build-essential flex bison libssl-dev libelf-dev bc qemu-system-x86 busybox-static cpio gdb
