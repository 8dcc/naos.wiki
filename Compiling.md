# Compiling

#### Requisites
- i686-elf cross compiler from [here](https://github.com/fs-os/cross-compiler).
- [nasm](https://nasm.us) for compiling the assembly used in the project.
- The [limine](https://github.com/limine-bootloader/limine) dependencies,
  including [xorriso](https://www.gnu.org/software/xorriso) for creating the
  bootable image (Limine sources are already in the repo and only need to be
  compiled once).
- (Optional) [qemu](https://www.qemu.org) for testing the ISO on a VM.

#### Building
Once you have all the requisites, simply run:
```console
$ git clone https://github.com/fs-os/fs-os
$ cd fs-os
$ make
...
```

Which would be the same as the following.
```console
$ make limine   # Clone and build the bootloader inside ./limine/, you only need to do this once
...

$ make sysroot
...

$ make fs-os.iso
...
```

> **Note**
> Keep in mind that `fs-os.iso` requires the kernel binary, and the kernel
> binary requires the headers that the `sysroot` target copies, so make sure you
> don't build the iso without the sysroot ready. See [makefile structure](#makefile-structure).

Or for testing it directly with qemu:
```console
$ make qemu
...

$ make qemu-debug  # Compiles with debug information, etc.
...
```

# Makefile structure

This is the target dependency of the `qemu` target, the one of the bigger ones:
```bash
qemu                           # Run the generated iso with qemu
 |
all
 |
 |-- sysroot                   # Copy the sysroot files. Needed before building the iso
 |    |
 |    |-- SYSROOT_HEADERS      # Copy the needed headers (libk and kernel) to the sysroot
 |    |-- SYSROOT_KERNEL       # Copy the compiled kernel binary to the sysroot's boot dir
 |         |
 |        KERNEL_BIN           # Link all the asm, kernel and libk objects into the final binary
 |         |
 |         |-- cfg/linker.ld   # Make sure linker script is up-to-date
 |         |-- ASM_OBJS        # Compile each object from src/kernel/*.asm (using nasm)
 |         |-- KERNEL_OBJS     # Compile each object from src/kernel/*.c   (using our cross compiler)
 |         |-- LIBK_OBJS       # Compile each object from src/libk/*.c     (using our cross compiler)
 |         |-- APP_OBJS        # Compile each object from src/apps/*/*.c   (using our cross compiler)
 |
 |-- ISO                       # The fs-os.iso file, generated using xorriso
      |
      |-- KERNEL_BIN           # We already compiled it in the sysroot target
      |    |
      |   ...
      |
      |-- limine               # Build the limine bootloader from the "limine" folder. We only need to do this once.
```

The [`sysroot`](https://github.com/fs-os/fs-os/blob/e4885d10c993f2330ecde33cf1ac881254d9875e/Makefile#L56)
target is needed to build our own sysroot that contains our `include` files.
With this (and a compiler option), we can include a header from the sysroot in
our main project by using:
```c
#include <stdio.h>    /* It will include our own stdio from the sysroot */
```

Instead of:
```c
#include "../../libk/include/stdio.h"
```

The `*_OBJS` and `SYSROOT_*` targets are defined in the [`config.mk`](https://github.com/fs-os/fs-os/blob/e4885d10c993f2330ecde33cf1ac881254d9875e/config.mk#L17-L57)
file, and contain all the `*.o` files of each target (kernel sources, assembly
kernel sources, libk objects, etc.).

### Linker script

The once all the dependencies of `KERNEL_BIN` are satisfied, we [link the object files](https://github.com/fs-os/fs-os/blob/e4885d10c993f2330ecde33cf1ac881254d9875e/Makefile#L94-L95)
into `fs-os.bin` (in this case we use the same program for compiling C and for
linking). The compiler uses a linker script located in [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/main/cfg/linker.ld),
which is passed with the `-T` parameter to gcc.

This linker script [sets the current position](https://github.com/fs-os/fs-os/blob/e4885d10c993f2330ecde33cf1ac881254d9875e/cfg/linker.ld#L7-L9)
to 1 MiB so the kernel is loaded there initially, and for each section it
declares a [4KiB-aligned symbol](https://github.com/fs-os/fs-os/blob/e4885d10c993f2330ecde33cf1ac881254d9875e/cfg/linker.ld#L15-L16)
that marks the start and end of each section (Used for [paging](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#paging),
for example).

The section order is the following:
1. `.text` (First of all is the `.multiboot` section with the header for the 
   bootloader)
2. `.rodata` (All `.rodata.*`)
3. `.data`
4. `.bss`

The linked binary layout can be checked using the following commands:
```bash
readelf -l --wide fs-os.bin          # Layout of the elf file
nm fs-os.bin | grep "search term"    # Search the address of a symbol or section
```
