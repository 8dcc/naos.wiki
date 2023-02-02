# Compiling

#### Requisites
- i686-elf cross compiler from [here](https://github.com/fs-os/cross-compiler).
- [nasm](https://nasm.us) for compiling the assembly used in the project.
- The [limine](https://github.com/limine-bootloader/limine) dependencies, including
  [xorriso](https://www.gnu.org/software/xorriso) for creating the bootable image.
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
> binary requires the headers and libs that `sysroot` copies, so make sure you don't
> build the iso without the sysroot ready. See [makefile structure](#makefile-structure).
```console
$ make fs-os.iso    # If you haven't built sysroot before, it will fail
Error.
```

Or for testing it directly with qemu:
```console
$ make qemu
...
```

# Makefile structure

For example, the target dependency of the `qemu` target would be:
```bash
qemu                           # Run the generated iso with qemu
 |
all
 |
 |-- sysroot                   # Copy the sysroot files. Needed before building the iso
 |    |
 |    |-- sysroot_headers      # Copy the kernel and libc headers to the sysroot
 |    |-- sysroot_lib          # Copy the libc static lib. Currently unused
 |    |    |
 |    |   LIBC                 # Archive the libc objects into a static lib
 |    |    |
 |    |   LIBC_OBJS            # Compile each object from src/libc/*.c
 |    |
 |    |-- sysroot_boot         # Copy the compiled kernel binary to the sysroot's boot dir
 |         |
 |        KERNEL_BIN           # Link all the asm, kernel and libk objects into the final binary
 |         |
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
      |-- limine               # Clone the limine bootloader and build it. We only need to do this once.
```

The [`sysroot`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/Makefile#L51)
target is needed to build our own sysroot that contains our `include` files and our
`lib` files. With this (and a compiler option), we can include a header from the
sysroot in our main project by using:
```c
#include <stdio.h>    /* It will include our own stdio from the sysroot */
```

The `*_OBJS` targets are defined in the [`config.mk`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/config.mk#L19-L31)
file, and contain all **the `*.o`** files of each target (kernel sources, assembly
kernel sources, libc and libk objects, ...).
