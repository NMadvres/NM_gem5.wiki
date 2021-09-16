## build gem5 full-system

### Download and build gem5

```
sudo apt install build-essential git m4 scons zlib1g zlib1g-dev libprotobuf-dev protobuf-compiler libprotoc-dev libgoogle-perftools-dev python-dev python
```

### Clone The gem5  Code

```
git clone https://github.91chifun.workers.dev//https://github.com/gem5/gem5.git
```

### Build Gem5

```
cd gem5
scons build/X86/gem5.opt -j11
```

如下表示编译完成:

```c
scons: done building targets.
```

### Get disk image & kernel image

```c
wget http://www.m5sim.org/dist/current/x86/config-x86.tar.bz2
wget http://www.m5sim.org/dist/current/x86/x86-system.tar.bz2
```

### Unpack the tar package

```c
mkdir full_system
cd full_system
    tar -xvf x86-system.tar.bz2
```

### Start the full system

```c
cd gem5
./build/X86/gem5.opt ./configs/example/fs.py --disk-image=/home/jeff/workstation/gem5/full_system_image/disks/linux-x86.img --kernel=/home/jeff/workstation/gem5/full_system_imag
e/binaries/x86_64-vmlinux-2.6.22.9
```

> gem5/build/X86/gem5.opt gem5/configs/fs_config/run.py --disk-image=<path_to_disk_image> --kernel=<path_to_kernel>



结果如下：

```
build/X86/mem/mem_interface.cc:791: warn: DRAM device capacity (8192 Mbytes) does not match the address range assigned (512 Mbytes)
build/X86/sim/kernel_workload.cc:46: info: kernel located at: /home/jeff/workstation/gem5/full_system_image/binaries/x86_64-vmlinux-2.6.22.9
      0: system.pc.south_bridge.cmos.rtc: Real-time clock set to Sun Jan  1 00:00:00 2012
system.pc.com_1.device: Listening for connections on port 3456
0: system.remote_gdb: listening for remote gdb on port 7000
```

### Test

```
telnet localhost 3456
Linux version 2.6.22.9 (blackga@nacho) (gcc version 4.1.2 (Gentoo 4.1.2)) #2 Mon Oct 8 13:13:00 PDT 2007
Command line: earlyprintk=ttyS0 console=ttyS0 lpj=7999923 root=/dev/hda1
BIOS-provided physical RAM map:
 BIOS-e820: 0000000000000000 - 000000000009fc00 (usable)
 BIOS-e820: 000000000009fc00 - 0000000000100000 (reserved)
 BIOS-e820: 0000000000100000 - 0000000020000000 (usable)
 BIOS-e820: 0000000020000000 - 00000000c0000000 (reserved)
 BIOS-e820: 00000000ffff0000 - 0000000100000000 (reserved)
end_pfn_map = 1048576
kernel direct mapping tables up to 100000000 @ 8000-d000
DMI 2.5 present.
ACPI: RSDP 000F01B0, 0024 (r2   gem5)
ACPI: XSDT 000F03A8, 002C (r1   gem5                 0             0)
ACPI: APIC 000F02D2, 00D6 (r4   madt                 0             0)
Zone PFN ranges:
  DMA             0 ->     4096
  DMA32        4096 ->  1048576
  Normal    1048576 ->  1048576
early_node_map[2] active PFN ranges
    0:        0 ->      159
    
    .....
    
NET: Registered protocol family 1
NET: Registered protocol family 10
IPv6 over IPv4 tunneling driver
NET: Registered protocol family 17
EXT2-fs warning: mounting unchecked fs, running e2fsck is recommended
VFS: Mounted root (ext2 filesystem).
Freeing unused kernel memory: 232k freed
INIT: version 2.86 booting
mounting filesystems...
loading script...
Script from M5 readfile is empty, starting bash shell...
...

ls
bin   dev  home  lib32  lost+found  opt   root  sys  usr
boot  etc  lib   lib64  mnt         proc  sbin  tmp  var
```

### TODO

1. How to create a disk image and move your files in it
2. Build the kernel image







