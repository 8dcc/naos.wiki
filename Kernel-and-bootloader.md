## Bootloader
This project uses the [limine](https://github.com/limine-bootloader/limine)
bootloader and (for now) the [multiboot 1 protocol](https://www.gnu.org/software/grub/manual/multiboot/html_node/Specification.html#Specification).
The limine repo is cloned and built with the [`limine`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/Makefile#L75-L77)
make target, and we only need to do this once.

We need the limine bootloader binary for the final ISO. In the [`fs-os.iso`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/Makefile#L64-L73)
target we copy 2 files, `limine/limine.sys` and `limine/limine-cd.bin`. We also copy
the limine configuration from `cfg/limine.cfg`, which specifies the boot protocol we
are using and the path to the kernel binary inside the ISO.

## Kernel
#### Entry point
The entry point of the kernel is `_start`, and its defined in [`src/kernel/boot.asm`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/boot.asm#L67).
The layout of the final linked kernel binary (and the entry point) is specified in
the [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/cfg/linker.ld#L3-L4)
linker script.

This file also contains the [multiboot header](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/boot.asm#L28-L41)
(See [specification](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html#OS-image-format))
with the following [flags](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/boot.asm#L7-L12)
needed for the bootloader:

Flag name     | Expression                         | Final value    | Description
--------------|------------------------------------|----------------|--------------------------------------------
`MB_ALIGN`    | `1 << 0`                           | `0b00000001`   | Align loaded modules on page boundaries
`MB_MEMINFO`  | `1 << 1`                           | `0b00000010`   | Provide memory map
`MB_GFX`      | `1 << 2`                           | `0b00000100`   | Use GFX (For the framebuffer)
`MB_FLAGS`    | `MB_ALIGN \| MB_MEMINFO \| MB_GFX` | `0b00000111`   | Combination of the flags we want
`MB_MAGIC`    | `0x1BADB002`                       | `0x1BADB002`   | Magic number for the bootloader (multiboot1)
`MB_CHECKSUM` | `-(MB_MAGIC + MB_FLAGS)`           | `- 0x1BADB009` | Checksum of above to prove we are multiboot
