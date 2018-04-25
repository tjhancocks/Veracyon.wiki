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

## The Boot Sector
