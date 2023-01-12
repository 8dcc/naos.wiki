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
#### Multiboot header
The `src/kernel/boot.asm` file contains the [multiboot header](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/boot.asm#L28-L41)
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

With this flags we ask for memory map and graphics mode.

We place the values in the `.multiboot` section, which we place first on the final
kernel binary (See [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/cfg/linker.ld#L18))
for the bootloader. In this multiboot header we also have 5 empty double words for
different addresses, and 4 fields related to the graphics mode:
- Mode type: 0, Linear. 1 would mean EGA-standard text mode.
- Width: 0. We could specify a default width and height, but we want the default
  values (usually the max resolution the bootloader detects).
- Height: 0.
- Depth: 32. Bits per pixel.

#### Entry point
The entry point of the kernel is `_start`, and its defined in [`src/kernel/boot.asm`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/boot.asm#L67).
The layout of the final linked kernel binary (and the entry point) is specified in
the [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/cfg/linker.ld#L3-L4)
linker script. The first thing the kernel does is load the 16KiB stack we allocated
in that same file (In the `.bss` section) into `ESP`. Then, before calling
`kernel_main`, we call [`gdt_init`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L63-L64),
which loads the [Global Descriptor Table](https://wiki.osdev.org/GDT) we allocate on
that same file, using the `lgdt` assembly instruction.

#### GDT
The GDT contains information about memory segments. The GDT entry structure is a bit
complex, and you can find the exact layout for 32 bits [here](https://wiki.osdev.org/GDT#Segment_Descriptor).
The entry struct contains the segment's Base (Address in memory), its Limit (Size in
bytes - 1) and the following flags:
- The first 4 bits of first byte (first flag byte starting from the entry address,
  from the top) correspond to the **Present**, **Privilege** and **Type** flags.
    - The first **Present** byte is 1 if the segment is used.
    - The **Privilege** field is 2 bits (00) and represents the ring (in our case
      ring 0).
    - The last bit of this first half is the **Type bit**. Should be 1 if code or 0
      if data. In the first case code, in the second data.
- The last 4 bits of the byte, are the **Type flags**.
    - First bit is the **Code** flag, which indicates if there is code in that
      segment. In that case 1.
    - Next is the **Conforming** flag. It is 1 if we are able to execute this code
      from lower privilege segments. Because it's the highest privilege segment, we
      set it to 1.
    - Then is the **Readable** bit, which is 1 if we can read constants from that
      segment.
    - The last bit is the **Accessed** bit, which is managed by the CPU so we set it
      to 0.
- The first half of the second byte corresponds to **Other flags**.
    - The first bit corresponds to **Granularity**, which indicates if the limit is
      expressed in bytes or in 4k byte regions. In our case 1.
    - Next bit is the **32 bit** flag, which is 1 if we are 32 bits.
    - Last 2 bits are for 64 bits, so we set them to 0.

Note that the **type flags** change depending on our **type bit**. If if instead of
"Code", the segment is set to "Data", the flags would be **Direction** and
**Writable** instead of **Conforming** and **Readable**.

We will need to fill the GDT with different entries with that structure. The first
item of the GDT is the **Null Descriptor**. All the bytes are set to 0, but it
doesn't really matter as long as the **Present bit** is 0. Next is the [kernel code](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L13-L19)
descriptor and [kernel data](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L20-L26)
descriptor. We could add more descriptors (userspace, task state, etc.), but for now
we don't need them.

However, the `lgdt` instruction doesn't want the GDT address, but the address of a
[GDT descriptor](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L29-L31)
struct containing the GDT size minus 1 and the GDT address. To get the GDT size, we
put a label on top of the struct and another one at the bottom, and we calculate the
difference between the 2. We also need to [set the last bit](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L68-L72)
of the `cr0` register to 1, and do a [far jump](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/src/kernel/gdt.asm#L74-L76),
which is just a jump to another segment. We do this jump specifying the segment
(kernel code) and the offset, in this case the label bellow.
