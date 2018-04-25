Veracyon uses a custom bootloader to manage its boot process. This bootloader is called _CoreLoader_. This document will outline the general structure of _CoreLoader_ and what each stage is intended to do.

***
## Overview
_CoreLoader_ is still very much dependant on older BIOS technology. This is not an ideal situation, and will hopefully be rectified in the future, with a UEFI variant of _CoreLoader_ being developed.

At it's core, _CoreLoader_ performs a number of tasks:

- Initialises the RS232 ports so that debugging logs may be sent out to an external monitor
- Reads the `BOOT.CLI` configuration file from the root directory of the boot disk
- Set the video mode
- Switch to protected mode
- Install basic interrupt handlers
- Setup a paging environment
- Load the kernel from disk
- Parse the kernel ELF structure
- Call the kernel and pass a boot configuration

To achieve this there are a number of drivers and aspects of functionality that need to be included, such as:

- Basic device drivers (in protected mode/reading only)
- Basic file system drivers (in both protected mode and real mode/reading only)
- Basic screen driver (in protected mode)

As _CoreLoader_ progresses through booting the early system, it uses 3 distinct stages, which are:

1. Stage 1 - The Boot Sector [16 bit]
2. Stage 1.5 - Real Mode [16 bit]
3. Stage 2 - Protected Mode [32 bit]

## The Boot Sector
The boot sector is the first physical and logical sector on the volume (disk or partition). It is loaded by the BIOS during the system "POST" at `0000:7c00` or `07c0:0000`, and then called by the BIOS. 

The boot sector has just 512 bytes to play with and due to this constraint the boot sector is given just one job within _CoreLoader_, to load the **Stage 1.5** and **Stage 2** into memory and then call **Stage 1.5**.

Information should be encoded into the bootsector describing the physical medium from which _CoreLoader_ is being executed from, that it can then use to identify the where the remainder of _CoreLoader_ is located.

The boot sector is expected/required to load the remainder of _CoreLoader_ at `0000:8000`, and then perform a far jump to that address.

The boot sector is specific to the file system it is located in.

## Stage 1.5: Real Mode
**Stage 1.5** is responsible for getting the environment for _CoreLoader_ up and running. It is expected to getting debugging facilities in place (RS232 configured), locating and loading the `BOOT.CLI` file from the boot disk in order to begin constructing the Boot Configuration structure, identifying the memory map for the system (using the 0xE820 function in interrupt 0x13), switching to the appropriate/desired video mode and enabling 32-bit protected mode on the system.

When the system is ready to execute 32-bit code, **Stage 1.5** should perform a far jump to the appropriate code segment and that start of **Stage 2**.

Stage 1.5 _should_ be file system and medium agnostic and able to cope with all supported file systems and mediums.
 
## Stage 2: Protected Mode
This is the final stage in _CoreLoader_ and the most complex part of the early boot process. **Stage 2** is expected to bring everything it will need, as it will no longer have access to Real Mode interrupts. It will need to supply disk drivers (Floppy Disk, Hard Disk, etc), file system drivers, manage hardware interrupts, etc.

Additionally **Stage 2** will be expected to establish a basic paging environment, pre-  allocating any space required for the kernel, for the lower 1MiB (_CoreLoader_ and BIOS) and for the VESA Linear Frame Buffer (if required). Both the Kernel and VESA Linear Framebuffer are relocatable, and could potentially be in any location.

#### Kernel Relocation
The Kernel will be expected to be an ELF binary. Each `TEXT` segment of the ELF includes offset and size information. _CoreLoader_ is expected to respect these locations.

For instance, _vkernel_ is configured to be placed at `0xC0000000` (3.0GiB). All of its internal addresses are based on this base address. This means that _CoreLoader_ must get paging enabled so that it can provide the required address range to _vkernel_ on systems with less than 3.0GiB of memory.

#### VESA Linear Frame Buffer
The VESA Linear Frame Buffer (LFB) can be located anywhere in the physical address space. This location must be identified by **Stage 1.5**. When paging is enabled, the LFB should be identity mapped so that both _CoreLoader_ and _vkernel_ can write to the buffer.

#### Lower 1MiB
The entire lower 1MiB should be identity mapped before enabling paging.