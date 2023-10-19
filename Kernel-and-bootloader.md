# Bootloader
This project uses the [limine](https://github.com/limine-bootloader/limine)
bootloader and the [multiboot 1 protocol](https://www.gnu.org/software/grub/manual/multiboot/html_node/Specification.html#Specification).
The limine repo is cloned and built with the [`limine/limine-deploy`](https://github.com/fs-os/fs-os/blob/1e979c87ce184f08dc50d9a96d6d699b4c65c514/Makefile#L90)
make target. We only need to do this once.

We need the limine bootloader binary for the final ISO. In the [`fs-os.iso`](https://github.com/fs-os/fs-os/blob/06389047f56c5b94a909e7cf0519614ea59121b9/Makefile#L64-L73)
target, we copy 2 files, `limine/limine.sys` and `limine/limine-cd.bin`. We also
copy the limine configuration (replacing `(GITHASH)` with the current commit)
from `cfg/limine.cfg`, which specifies the boot protocol we are using and the
path to the kernel binary inside the ISO.

# Kernel
## Multiboot header

The `src/kernel/boot.asm` file contains the [multiboot header](https://github.com/fs-os/fs-os/blob/1e979c87ce184f08dc50d9a96d6d699b4c65c514/src/kernel/boot.asm#L34-L47)
(See [specification](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html#OS-image-format))
with the following [flags](https://github.com/fs-os/fs-os/blob/1e979c87ce184f08dc50d9a96d6d699b4c65c514/src/kernel/boot.asm#L6-L17)
needed by the bootloader:

Flag name     | Expression                         | Final value    | Description
--------------|------------------------------------|----------------|--------------------------------------------
`MB_ALIGN`    | `1 << 0`                           | `0b00000001`   | Align loaded modules on page boundaries
`MB_MEMINFO`  | `1 << 1`                           | `0b00000010`   | Provide memory map
`MB_GFX`      | `1 << 2`                           | `0b00000100`   | Use GFX (For the framebuffer)
`MB_FLAGS`    | `MB_ALIGN \| MB_MEMINFO \| MB_GFX` | `0b00000111`   | Combination of the flags we want
`MB_MAGIC`    | `0x1BADB002`                       | `0x1BADB002`   | Magic number for the bootloader (multiboot1)
`MB_CHECKSUM` | `-(MB_MAGIC + MB_FLAGS)`           | `- 0x1BADB009` | Checksum of above to prove we are multiboot

With this flags we ask for memory map and graphics mode.

We place the values in the `.multiboot` section, which we place first on the
final kernel binary (See [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/cfg/linker.ld#L17))
for the bootloader. In this multiboot header we also have 5 empty double words
for different addresses, and 4 fields related to the graphics mode:
- Mode type:
  - 0: Linear (selected)
  - 1: EGA-standard text mode.
- Width: We could specify a width and height to the bootloader, but we want the
  default values (usually the max resolution the bootloader detects).
- Height: Same as Width.
- Depth: Bits per pixel. We use 32.

## Entry point

The entry point of the kernel is `_start`, and its defined in [`src/kernel/boot.asm`](https://github.com/fs-os/fs-os/blob/8fc50f7bd9bfeb3ef36138924b4359d5b1aefd8c/src/kernel/boot.asm#L81).
The layout of the final linked kernel binary (and the entry point) is specified
in the [`cfg/linker.ld`](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/cfg/linker.ld#L2-L3)
linker script. The first thing the kernel does is load the 16KiB stack we
allocated in that same file (In the `.bss` section) into `ESP`.

Before jumping to `kernel_main`, the C entry point, we need to setup some stuff
from assembly. We call [`gdt_init`](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/src/kernel/gdt.asm#L124),
which loads the [Global Descriptor Table](https://wiki.osdev.org/GDT) (allocated
in that same file), using the `lgdt` assembly instruction. This is explained in
the [next section](#gdt).

We also initialize the Floating-Point Unit (FPU) inside `_start`. We do this by
using the `finit` assembly instruction. This instruction just sets the **FPU
Control Word** to `0x37F`, which masks floating point exceptions, sets rounding
to nearest and sets the x87 FPU precision to 64 bits (*Vol. 1, Figure 8-6*).
This `0x37F` is the same value that will be used later when creating a new task
context (See [multitasking](#multitasking)). For more information on the FPU,
see *Vol. 1, Chapter 8*.

After that, we [initialize SSE/SSE2](https://github.com/fs-os/fs-os/blob/8fc50f7bd9bfeb3ef36138924b4359d5b1aefd8c/src/kernel/boot.asm#L97-L114). 
First we check if it's supported by checking `CPUID.1:EDX.SSE[bit 25]` and
`CPUID.1:EDX.SSE2[bit 26]` (See *Vol. 1, Chapter 10.1* and *Vol. 1, Chapter
11.1*). The `is_sse_supported` function is defined in [`src/kernel/util.asm`](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/src/kernel/util.asm#L138-L167).
If it's supported, we enable it by:
1. Clear `CR0.EM[bit 2]`. See *Vol. 1, Chapter 12.8.3*.
2. Set `CR0.MP[bit 1]`. See *Vol. 3, Chapter 2.5*.
3. Set `CR0.NE[bit 5]`. See *Vol. 3, Chapter 2.5*.
4. Set `CR4.OSFXSR[bit 9]`. See *Vol. 3, Chapter 2.5* and *Vol. 1, Chapter
   10.5.1.2*.
5. Set `CR4.OSXMMEXCPT[bit 10]`. See *Vol. 3, Chapter 2.5* and *Vol. 1, Chapter
   14.10*.
   
> **Note**  
> You can skip this step by setting `SSE_SUPPORT=false` in [config.mk](https://github.com/fs-os/fs-os/blob/main/config.mk).
>
> This is experimental and only disables basic parts of the code/compilation
> method.

If the program is compiled with the `DEBUG` macro defined, it also checks if
the [**Model-Specific Register** (MSR) is supported](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/src/kernel/util.asm#L169-L191)
and if the [**Time-Stamp Counter** (TSC) is supported](https://github.com/fs-os/fs-os/blob/c0a501462b271bc6c6ee445e24823e75bc7099db/src/kernel/util.asm#L193-L215).
We would use the MSR for single-stepping on branches when debugging with the
Trap Flag (`EFLAGS.TF[bit 8]`) enabled. The TSC will be passed to `handle_debug`
by `exc_debug` when debugging. See [IDT](#IDT) bellow for more information. For
more information on the Trap Flag, see *Vol. 1, Chapter 3.4.3.3* and *Vol. 1,
Figure 3-8*. For more information on our use of MSR, see *Vol. 3, Chapter
17.4.1* and *Vol. 2, description of WRMSR instruction*. For more information
on the TSC, see *Vol. 3, Chapter 17.17*.

> **Note**  
> The EFLAGS.TF (Trap Flag) and the MSR.BTF (single-step on branches) flag are
> currently only used in [`asm_enable_debug`](https://github.com/fs-os/fs-os/blob/b547d9b2daf0a1f58f6ff973545ca383e38219ec/src/kernel/util.asm#L81-L111)
> and [`asm_disable_debug`](https://github.com/fs-os/fs-os/blob/b547d9b2daf0a1f58f6ff973545ca383e38219ec/src/kernel/util.asm#L113-L136).
> Currently (10/09/2023) this functions are not usable because the `exc_debug`
> ISR would debug itself when returning. See [IDT](#IDT) bellow for more info.

If the SSE checks or the debug checks fail, a `extern` boolean (declared in
[`src/kernel/kernel.c`](https://github.com/fs-os/fs-os/blob/b547d9b2daf0a1f58f6ff973545ca383e38219ec/src/kernel/kernel.c#L152-L165))
is set to false. Those variables will be checked inside `kernel_main`, and the
kernel will abort after showing an error message. See [Main function](#main-function)
bellow.

## GDT

As mentioned in [Entry point](#entry-point), one of the first things the kernel
does is setup the **General Descriptor Table** (GDT).

When operating in [protected mode](https://wiki.osdev.org/Protected_mode), all
memory access passes through the GDT or the **Local Descriptor Table** (LDT). We
will not be using this last table. See *Vol. 3, Chapter 2.1.1* and *Vol. 3,
Chapter 3.5.1*.

Each entry of the GDT contains information about a memory segment (base address,
access rights, type, usage, etc.). The GDT entry structure is a bit complex, and
you can find the exact layout for 32 bits [here](https://wiki.osdev.org/GDT#Segment_Descriptor).
See also *Vol. 3, Figure 3-8* (image bellow), and *AMD Manual, Figure 4-13*.

![Vol. 3, Figure 3-8](https://user-images.githubusercontent.com/29655971/267068639-7b1f1e31-6ef8-4cb0-8173-206e34b9cade.png)

The [**Segment Descriptor** struct](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/structs.asm#L56-L64)
contains the segment's *Limit* (Size in bytes minus 1) in bits `0..15`, the
segment's **Base** (Address in memory) in bits `16..39` (divided in a *word* and
a *byte*) and the following flags:
- The first 4 bits of the next byte (bits `15..12` in *Vol.3 Figure 3-8*)
  correspond to the **Present**, **Privilege** (Descriptor Privilege Level) and
  **Type** flags.
    - The first **Present** bit is 1 if the segment is used.
    - The **Privilege** field is 2 bits long and represents the ring (in our
      case ring 0).
    - The last bit of this first half is the **Type** bit. Should be 1 if this
      is a code segment or 0 if it's for data. In the first case code, in the
      second data.
- The last 4 bits of the byte (bits `11..8`) are the **Type** flags.
    - Bit 11 is the **Executable** flag. If set, it indicates if there is code
      in that segment. Will be 1 for the kernel code segment and 0 for the
      kernel data segments.
    - Bit 10 is the **Direction/Conforming** flag.
        - On code segments: If set, we are able to execute this code from lower
          privilege segments. Because our OS is ring 0 only (highest possible
          privilege) we set it to 1.
        - On data segments: If clear, the segments grows up (our case). If set,
          it grows down.
    - Bit 9 is the **Readable/Writable** flag.
        - On code segments: If set, read access is allowed. We set it.
        - On data segments: If set, write access is allowed. We set it.
    - Bit 8 is the **Accessed** flag. It indicates if the segment has been
      accessed. It is managed by the CPU so we set it to 0.

After those flags, bits `19..16` of the limit are placed in bits `19..16` of the
descriptor. Bits `20..23` contain the following flags:
- Bit 23 corresponds to the **Granularity** flag, which indicates if the limit
  is expressed in bytes or in 4k byte regions. We set it because we want to work
  with 4KiB blocks.
- Bit 22 corresponds to the **Default Operation Size** flag, which is 1 if we
  are 32 bits.
- Bit 21 corresponds to the **Long Mode** flag. We are in 32 bits so we set it
  to 0.
- Bit 20 is reserved.

At last, bits `31..24` of the base are placed in bits `31..24` of the
descriptor.

We will need to fill the GDT with different entries using that structure. The
first item of the GDT is the *Null Descriptor*. All the bytes are set to 0,
but it doesn't really matter as long as the *Present Bit* is 0.
Next is the [kernel code](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L68-L76)
descriptor, [kernel data](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L77-L85)
descriptor and [Task State Segment](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L86-L95)
(TSS) descriptor (Currently unused).

When we are done filling our GDT, we need to load it into the `GDTR` register
(See *Vol. 3, Chapter 2.4.1*). We can do this with the `lgdt` assembly
instruction. However, we can't simply pass the address of our GDT to the `lgdt`
instruction. We need to use a [**GDT descriptor**](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L98-L100)
struct containing the GDT size (minus 1) and the GDT address. See also *Vol. 2,
Operation of LGDT instruction* (image bellow) and *Vol. 3, Figure 2-6*.

![LGDT syntax](https://user-images.githubusercontent.com/29655971/267060354-07695608-99b0-4657-ac44-caf1e90cce66.png)

To get the GDT size, we put a label on top of the GDT struct and another one at
the bottom, and we calculate the difference between the 2. We [load the GDT](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L140-L141)
inside `gdt_init` function. Note that we don't pass the `gdt_descriptor` label,
but we are also **dereferencing** it.

We also need to [set the `CR0.PE` bit](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L142-L144)
to 1 to enable protected mode (although it should be already set to 1 by the
bootloader). See *Vol. 3, Chapter 2.5*. Then we do a [far jump](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L149-L152),
which is just a jump to another segment. We do this jump by specifying the 
[segment](https://github.com/fs-os/fs-os/blob/59d2f9884ed262289f5f8e0f34b789d239f846c4/src/kernel/gdt.asm#L102-L103)
(offset of the segment in the GDT), in this case kernel code. We just jump to
the [label bellow](https://github.com/fs-os/fs-os/blob/39f5a20f6ccb7eebd2c2787803c117d0b8bffbca/src/kernel/gdt.asm#L95-L96)
which just returns the `gdt_init` function to `_start`.

I found an interesting video explaining how GDTs work on YouTube: [Link](https://www.youtube.com/watch?v=Wh5nPn2U_1w)

<!-- TODO: tss -->

## Main function

After loading the [GDT](#gdt) and everything else mentioned in [entry
point](#entry-point), we can call our main C function from assembly:
`kernel_main`.

As you can see in [`src/kernel/kernel.c`](https://github.com/fs-os/fs-os/blob/11cf615aa4987f67085b5fb8f8d70a7efd2efa83/src/kernel/kernel.c#L167-L172),
the `kernel_main` function takes only one `Multiboot*` argument. This is a
pointer to the **Multiboot Information** structure, which is provided by the
bootloader (in our case, [limine](https://github.com/limine-bootloader/limine)).
This multiboot information is defined in [`src/kernel/include/kernel/multiboot.h`](https://github.com/fs-os/fs-os/blob/main/src/kernel/include/kernel/multiboot.h).
For now, we only care about the following elements:
```c++
uint32_t flags;      /* Flags indicating what information is available */

uint32_t mem_lower;  /* System memory starting from 0 MiB */
uint32_t mem_upper;  /* System memory starting from 1 MiB */

/* ... */

/* Framebuffer. Present if flags[bit 12] is present. */
uint64_t framebuffer_addr;   /* Address of the pixel framebuffer */
uint32_t framebuffer_pitch;  /* Bytes per row: (w * bpp / 8) */
uint32_t framebuffer_width;  /* Width of the framebuffer */
uint32_t framebuffer_height; /* Height of the framebuffer */
uint8_t framebuffer_bpp;     /* Bits per pixel of the framebuffer */
uint8_t framebuffer_type;    /* Final type of the framebuffer. Can be 0, 1 or 2. We want 1 (RGB) */
```

The `mem_*` fields are used to know how much memory the system has available.
The `framebuffer_*` fields are used to get the framebuffer information that will
be used for drawing directly on the screen (For example the [Framebuffer Console](#framebuffer-console),
images, etc.). See also [framebuffer](#framebuffer).

To get this `Multiboot*`, we can just [`push ebx`](https://github.com/fs-os/fs-os/blob/8fc50f7bd9bfeb3ef36138924b4359d5b1aefd8c/src/kernel/boot.asm#L139-L142)
to the stack before calling `kernel_main`. The multiboot standard specifies:
> `EBX` - Must contain the 32-bit physical address of the Multiboot information
> structure provided by the boot loader (see [Boot information format](https://www.gnu.org/software/grub/manual/multiboot/multiboot.html#Boot-information-format)).

And as you probably know, the [i386 System V ABI](https://www.sco.com/developers/devspecs/abi386-4.pdf)
specifies:
> **i386 System V ABI - Registers and the Stack Frame (Page 37)**  
> Argument words are pushed onto the stack in reverse order (that is, the
> rightmost argument in C call syntax has the highest address), preserving the
> stack's word alignment. All incoming arguments appear on the stack, residing in
> the stack frame of the caller.

Once we call `kernel_main` from [`src/kernel/boot.asm`](https://github.com/fs-os/fs-os/blob/8fc50f7bd9bfeb3ef36138924b4359d5b1aefd8c/src/kernel/boot.asm#L144-L145),
we will enter the [main kernel function](https://github.com/fs-os/fs-os/blob/8fc50f7bd9bfeb3ef36138924b4359d5b1aefd8c/src/kernel/kernel.c#L167-L172).

## IDT

The first thing we have to do from the `kernel_main` function is set up the
**Interrupt Descriptor Table** (IDT). The IDT is a table with a similar structure
as the [GDT](#gdt). The IDT, however, contains information about [**interrupts**](https://wiki.osdev.org/Interrupts)
and [**exceptions**](https://wiki.osdev.org/Exceptions) (Note that exceptions
are a type of interrupt in and of itself). See *Vol. 3, Chapter 6.10*, *Vol. 3,
Chapter 6.2* and [OSDev wiki page](https://wiki.osdev.org/IDT).

### What is an interrupt?

> **From Vol.3, Chapter 6.1**  
> Interrupts and exceptions are events that indicate that a condition exists
> somewhere in the system, the processor, or within the currently executing
> program or task that requires the attention of a processor. [...]
>
> **Interrupts** occur at random times during the execution of a program, in
> response to signals from **hardware**. [...] **Software** can also generate
> interrupts by executing the `INT n` instruction.
>
> **Exceptions** occur when the processor detects an error condition while
> executing an instruction, such as division by zero.

From that, we can gather the following types of interrupts:
- [**Exceptions**](https://wiki.osdev.org/Exceptions): Generated by the CPU to
  indicate an event that indicates attention. Usually errors like division by 0,
  page faults, etc.
- [**Interrupt Requests**](https://en.wikipedia.org/wiki/Interrupt_request_(PC_architecture))
  (IRQs): Also referred to as hardware interrupts. These are generated by a
  device to indicate that an event happened. For example a key press, mouse
  movement, etc.
- [**Software Interrupts**](https://en.wikipedia.org/wiki/Operating_system#Software_interrupt):
  These are generated by software and are normally used for *syscalls*. If you
  are familiar with assembly on linux, you probably have used `int 0x80` to do a
  syscall.

### Interrupt Service Routines (ISRs)

Each index in the IDT corresponds to the vector number of each exception or
interrupt (See *Vol. 3, Chapter 6.2* and *Vol. 3, Table 6-1*). Generally
speaking, the idea behind the IDT is to provide [procedures](https://stackoverflow.com/questions/721090/what-is-the-difference-between-a-function-and-a-procedure)
that will be used to handle each interrupt or exception of the IDT. These
procedures are called [**Interrupt Service Routines**](https://wiki.osdev.org/Interrupt_Service_Routines)
(ISRs) or just Interrupt Handlers (See *Vol.3, Chapter 6.12*). The IDT has 256
entries, but we don't need to fill all of them.

The entries of the IDT are called **IDT Descriptors** or **Gate Descriptors**,
and they use the [`idt_entry`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/include/kernel/idt.h#L74-L100)
struct from the code. Depending on the type of interrupt from the list above,
there are usually 3 kinds of IDT Descriptors we can use:
- **Task-gate descriptor**: Used for multitasking with the **Task-State
  Segment** (TSS). Unused.
- **Interrupt-gate descriptor**: Normally used for **Software Interrupts** and
  **Hardware Interrupts**. When they return from the ISR, they jump to the
  *next* instruction after the one that generated the interrupt (i.e. the
  instruction that generated the interrupt is *not* retried).
- **Trap-gate descriptor**: Normally used for **Exceptions**. When they return
  from the ISR, they *retry* the instruction that *generated* the exception.
  
See *Vol. 3, Chapter 6.11* and *Vol. 3, Figure 6-2* (image bellow).

![Vol.3 Figure 6-2. IDT Gate Descriptors](https://user-images.githubusercontent.com/29655971/267732383-baf45fc5-1ae6-485f-9ba3-f2b9b3ac35b7.png)

The structure of a IDT descriptor is the following:
- Bits `0..15` correspond to bits `0..15` of the ISR offset inside the specified
  GDT segment.
- Bits `16..31` correspond to the **Segment Selector** of the [GDT](#gdt).
- Bits `32..36` are reserved. In the struct is just stored as a `zero` byte.
- Bits `37..39` are zeros.
- Bits `40..43` correspond to the **Gate Type**. If we look at the IDT descriptor
  type list above, we can see that we will only use 32 bit interrupt gates and
  32 bit trap gates. Full type list (See also [`idt_gate_types`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/include/kernel/idt.h#L24-L40)
  enum):
    - `0101`: Task Gate.
    - `0110`: 16-bit Interrupt Gate.
    - `0111`: 16-bit Trap Gate.
    - `1110`: 32-bit Interrupt Gate.
    - `1111`: 32-bit Trap Gate.
- Bit `44` is zero.
- Bits `45..46` correspond to the **Descriptor Privilege Level**. Ignored by
  hardware interrupts.
- Bit `47` is the **Present Bit**. Must be 1.
- Bits `48..63` correspond to bits `16..31` of the ISR offset.

### Filling the IDT

We declare the actual IDT in [`src/kernel/idt.c`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L15-L18),
and each entry is created from the [`register_isr`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L37-L45)
static function. This function takes the vector number of the interrupt (`idx`
in the IDT), a pointer to the procedure that will be used as ISR, and a
`trap_gate` boolean used to determine the **Gate Type**.

> **Note**  
> The order of the struct members when creating an `idt_entry` inside
> `register_isr()` is arbitrary. The correct order is defined in the IDT header.

We fill the IDT by calling this `register_isr` function from [`idt_init`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L77).
The first thing this `idt_init` function does, is fill the **IDT Descriptor**
that we will use later when loading the IDT. This step is the same as the one in
[GDT](#gdt).

After that, it calls the [`pic_remap`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L48-L54)
static function. PIC stands for [**Programmable Interrupt Controller**](https://wiki.osdev.org/PIC),
and we need to use it to remap hardware interrupts. By default, the vector
numbers for hardware interrupts overlap with CPU exceptions (hardware interrupts
start at interrupt `0x08`, which is the ["double fault"](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/exceptions.c#L17)
CPU exception). We will remap the first 8 hardware interrupts from `0x08..0x0F`
to `0x20..0x28`, and the other 8 (from the 2nd PIC) from `0x70..0x77` to
`0x40..0x47`. We do this by writing to specific [IO ports](https://wiki.osdev.org/Port_IO)
using the [`io_outb`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/io.asm#L40-L57)
assembly functions.

Once the hardware interrupts are remapped, we can register the ISRs. We will
[manually map the CPU exceptions](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L86-L108),
then [manually map the hardware interrupts](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L110-L112),
and finally [map the remaining interrupts](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L114-L119)
to a generic ISR that will ignore the exceptions. Note that we change the last
argument to `register_isr` depending on the **Gate Type** (We pass `true` for
CPU exceptions, `false` otherwise).

### Exception handlers

All those [`exc_*`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L70-L123)
and [`irq_*`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L125-L164)
procedures are defined in [`src/kernel/idt.asm`](https://github.com/fs-os/fs-os/blob/main/src/kernel/idt.asm). We use
[two NASM macros](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L2-L39)
to declare all the assembly procedures used for handling CPU exceptions. We need
2 because some of the CPU exceptions push an **Error Code** onto the stack
before calling the ISR (See *Vol. 3, Table 6-1*). This is important because
these `exc_*` wrappers will pass the exception number and the address of the
instruction that caused the exception to the [`handle_exception`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/exceptions.c#L8-L34)
C function.

When an instruction generates a CPU exception, the CPU pushes some values onto
the stack before calling the ISR associated to the vector number of the
exception. We want to pass the `EIP` value to `handle_exception`, because it
indicates the address of the instruction that caused the exception. If the
exception has an error code, it is pushed **after** the `EIP` value, so we need
to `pop` it from the stack to get the value we are looking for (i.e. add 4 to
`ESP`).

> **Note**  
> In the future, this error code value might be passed to `handle_exception` as well.

For example, if an instruction generates a "Page Fault" exception:
1. Invalid instruction is executed, CPU generates an exception with code 14.
2. The CPU pushes the following values onto the stack:
```
+--------+
| EIP    | < ESP
+--------+
| CS     |
+--------+
| EFLAGS |
+--------+
| ...    |
+--------+
```
3. If the exception has an error code, it also pushes it to the stack:
```
+--------+
| ERR_NO | < ESP
+--------+
| EIP    |
+--------+
| CS     |
+--------+
| EFLAGS |
+--------+
| ...    |
+--------+
```
4. The CPU jumps to the ISR stored at `IDT[14]`. In our case, `exc_14`.
5. Because the `exc_14` wrapper has been declared using the [`EXC_WRAPPER_ERR`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L22-L39)
   assembly macro, the error code is [removed](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L27-L29)
   from the stack.
```
+--------+
| ERR_NO |
+--------+
| EIP    | < ESP
+--------+
| CS     |
+--------+
| EFLAGS |
+--------+
| ...    |
+--------+
```
6. The exception number is pushed onto the stack as first argument for `handle_exception`:
```
+--------+
| 14     | < ESP, First argument of handle_exception
+--------+
| EIP    | < Second argument of handle_exception
+--------+
| CS     |
+--------+
| EFLAGS |
+--------+
| ...    |
+--------+
```

There is one case where we manually declare a wrapper, though. The exception
corresponding to vector number 1 is the **Debug Exception**. This can be
triggered manually (by using `int 0x1`), or, for example, in each instruction by
setting the **Trap Flag** inside the `EFLAGS`. If both the **Trap Flag** (TF)
and the **Step on Branch Change** (BTF) bit of the Model-Specific Register (MSR)
is set, the CPU generates a debug exception on branch change instead of in every
instruction (branch change meaning: `call`, `jmp`, `ret`, `iret`, etc.). For
more information on the **Trap Flag**, see *Vol.  1, Chapter 3.4.3.3* and *Vol.
1, Figure 3-8*. For more information on the **Step on branch change** feature,
see *Vol. 3, Chapter 17.4.1* and *Vol. 3, Chapter 17.4.3*. For more information
on the TSC, see *Vol.  3, Chapter 17.17*.

In the case of the **Debug Exception**, we don't just use the `EXC_WRAPPER` or
`EXC_WRAPPER_ERR` assembly macros. We manually declare a [`exc_debug`](https://github.com/fs-os/fs-os/blob/56d411787009baf9b9ef52e83b6b1f22ecf8afbc/src/kernel/idt.asm#L95-L123)
assembly wrapper for the [`handle_debug`](https://github.com/fs-os/fs-os/blob/56d411787009baf9b9ef52e83b6b1f22ecf8afbc/src/kernel/exceptions.c#L36)
C function. This function takes 2 arguments: A pointer to a 64 bit number, and
the value of the `EIP` register when the exception was triggered (i.e. the
address of the instruction that caused the exception). This 64 bit number is the
**Time-Stamp Counter** (TSC), and it is useful to measure the performance of
certain regions of the code. We can simply use the `rdtsc` assembly instruction
to read the TSC value into `EDX:EAX`. We can then move the `lo` and `hi` parts
of the number to [2 reserved `dwords`](https://github.com/fs-os/fs-os/blob/56d411787009baf9b9ef52e83b6b1f22ecf8afbc/src/kernel/idt.asm#L45-L49),
and pass the address of the first one to `handle_debug`. This TSC step is
skipped if the OS was not compiled with `DEBUG` defined.

> **Note**  
> GCC in 32 bit systems stores `uint64_t` values in a `lo:hi` structure. When
> working with pointers as arguments, the address of the `lo` dword is pushed to
> the stack. For more information, you can see an example in my [8dcc/c-stuff](https://github.com/8dcc/c-stuff/blob/main/Misc/64bit-vars-in-32bit-pc.c)
> repo.

Now that we have mapped the CPU exceptions, we can add some ISRs for things like
the [Programmable Interval Timer](#pit) (PIT), or the [keyboard](#keyboard). To
do this, we register the [`irq_pit`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L125-L133)
and [`irq_kb`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L135-L147)
procedures as ISRs of [interrupts 32 and 33](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L110-L112).

> **Note**  
> Keep in mind that those have been remapped in the `pic_remap()` function.

### Loading the IDT

Once we have the IDT filled, we can load the **IDT Descriptor** we filled at the
beginning of the function using the `lidt` assembly instruction. The IDT is
loaded using the [`idt_load`](https://github.com/fs-os/fs-os/blob/0a5dea354e271b298a02f798de2d6d56a7a3fe68/src/kernel/idt.asm#L58-L68)
assembly wrapper.

After loading the IDT, we also use the [`sti`](https://github.com/fs-os/fs-os/blob/18f946cb5cf8109ffd0f65ab2a8ba75c032704e2/src/kernel/idt.c#L124-L125)
assembly instruction to enable the interrupts.

## Paging

Once we are able to handle exceptions and interrupts, the next thing
`kernel_main` does is enable [paging](https://wiki.osdev.org/Paging).

First of all, what is paging? According to *Vol. 3, Chapter 4*:

> Paging is the process of translating linear addresses so that they can be used
> to access memory or I/O devices. Paging **translates each linear address to a
> physical address**. [...]

It is a system that allows us to use **logical addresses** (also called linear
or virtual) by using the [**Memory Management Unit**](https://wiki.osdev.org/Memory_Management_Unit) (MMU) to translate them
into **physical addresses**.  For more information on the MMU, see [wikipedia](https://en.wikipedia.org/wiki/Memory_management_unit).

<!-- TODO: Intel manual references for MMU and TLB (bellow) -->

#### Logical and physical memory

When using paging, we talk about 2 types of memory:
- [**Physical memory**](https://wiki.osdev.org/Memory_Management#Physical_Address_Space):
  Uses the real addresses of each element in RAM. If we didn't enable paging, we
  would use physical addresses directly.
- [**Logical memory**](https://en.wikipedia.org/wiki/Logical_address): Address
  space at which an item appears to reside from the perspective of a process.
  Sometimes called virtual memory (although (*afaik*) that term technically
  refers to pages that are swapped to disk).
  <!-- AFAIK, make an issue if this is incorrect -->

When using paging, we can map regions of memory (called **Pages**) to physical
addresses, using a **Page Directory**. Those physical addresses need to be
aligned, and are called **Page Frames**. Once we enable paging, the MMU is
responsible for reading those tables and translating the virtual memory
addresses to the corresponding physical address.

Bellow, we will explain how these page tables and directories are loaded. We
will actually load them to the **Translation Lookaside Buffer** (TLB). This is
the buffer that the MMU will use when calculating the physical address of each
requested logical address.

![Schematic of the operation of an MMU, uploaded to wikipedia by Andrew S. Tanenbaum](https://user-images.githubusercontent.com/29655971/268516893-a3e7afe0-4cb5-4ea7-a23c-65273aec8b65.png)

For example, if we mapped the logical 4KiB page at `0x2000` to the physical address `0xCFF000`:

```c
/* Create the table, and load it into the TLB */
map_block(0x2000, 0xCFF000);

/* Tell the MMU to use the mapped addresses */
enable_paging();
```

> **Note**  
> Both logical and physical addresses need to be page-aligned. In this case to
> 4KiB (4096).

When using the following addresses, the MMU will translate them to the mapped physical memory.

```c
/* Writing to logical memory 0x2000, MMU translates to physical 0xCFF000 */
int* ptr = (int*)0x2000;
*ptr = 1337;

/* Writing to logical memory 0x2008, MMU translates to physical 0xCFF008 */
ptr += 2;
*ptr = 1234;
```

#### Mapping pages

Okay, so how do we map the logical addresses to physical ones? As we said
earlier, we are not mapping addresses specifically, we are mapping logical
**Pages** to physical **Page Frames** (See **Vol. 3, Chapter 4.2**):
- **Pages** are just blocks of logical memory. The size can be either 4KiB or
  4MiB. This can be changed by setting a specific bit in the page directory
  entry, and in our case we will use 4KiB pages.
- We can divide the physical memory in **Page Frames**. They are usually the
  same size as logical pages, and we will use them for mapping the pages.

Basically, what we want to do is map a **logical 4KiB page** to a **physical
4KiB-aligned page frame**.

We map them using **Page Tables** and a **Page Directory**. The page directory
is an array of 1024 entries. Each entry is 32 bits in size, and it contains the
**address of a page table** plus some flags. The page table is another array of
1024 entries. In the page table, the entries contain the **address of a physical
page frame** plus some other flags. This is the rough structure:

```texinfo
 (Page directory, each entry is 32 bits)
+-----------+-----------+-----------+-----
| 0xCCDD000 | 0xCCDD004 | 0xCCDD008 | ...
+-----------+-----------+-----------+-----
      |
      |       (PD entry structure)
      |      +---------------------------------------+----------------------+
      |------| Bits 12..31 of the page table address | Bits 11..0 are flags |
      |      +---------------------------------------+----------------------+
      |
      v (Page table, one per PD entry)
+-----------+-----------+-----------+-----
| 0xDDFF000 | 0xDDFF004 | 0xDDFF008 | ...
+-----------+-----------+-----------+-----
      |
      |       (PT entry structure)
      |      +----------------------------------------+----------------------+
      |------| Bits 12..31 of the physical page frame | Bits 11..0 are flags |
      |      +----------------------------------------+----------------------+
      |
      v (Page frame - Physical 4KiB-aligned location)
----+-----------+-----
... | 0xC000000 | ...
----+-----------+-----
```

Visual C example (not 100% accurate, missing the flags):

```c++
#define PD_SIZE 1024
#define PT_SIZE 1024

uint32_t page_dir[PD_SIZE] = {
    &page_table_0[0],
    &page_table_1[0],
    /* ... */
};

uint32_t page_table_0[PT_SIZE] = {
    phys_addr_0,
    phys_addr_1,
    /* ... */
};

/* ... */
```

And a diagram from **Vol. 3, Figure 4-13**:

![Vol. 3, Figure 4-13](https://user-images.githubusercontent.com/29655971/269042139-23f5116b-0568-4d92-85a3-5cd4860fffb4.png)

As I said earlier, we will be using **identity paging**, or `1:1` mapping. This
means that we will map each logical address to the same physical address.

#### Mapping from the code

Now that we know how paging works, let's have a look at the kernel. First,
`kernel_main` calls [`paging_init`](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L68).
The first thing this function does is [initialize the empty page directory](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L69-L72).
The page directory and page tables are [defined](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L63-L66)
in that same file. The `page_tables` array is two-dimensional because we need a
page table for each entry in the page directory (1024 entries * 4096 bytes per
page = 4MiB mapped per page table). Keep in mind that this 2d array **won't** be
the final page directory, since it contains the **address** of the page tables.

We initialize the empty page directory as zeros, but the important part is
clearing the **Present Bit**. By clearing all of them, and then setting them on
the used pages, we ensure that the CPU will throw a page-fault exception if we
try to access an un-mapped logical address. See *Vol. 3, Chapter 4.7*, *Vol. 3,
Figure 4-12*.

The layout and flags of the Page Directory Entry and Page Table Entry is
detailed in *Vol.  3, Figure 4-4* and *Vol. 3, Table 4-4*:

![Vol. 3, Figure 4-4](https://user-images.githubusercontent.com/29655971/271066176-0901c6ba-3352-4456-bdb7-b4a978044408.png)
![Vol. 3, Table 4-4](https://user-images.githubusercontent.com/29655971/271067917-571dd284-2f20-4936-b0a2-221b9de7e852.png)

We now do a [1:1 mapping](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L74-L87)
of the whole 4GiB memory, iterating [each page table](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L75)
and [each table entry](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L76).
For each entry of the current page table, we map the same physical page frame
as the logical address. To [get the physical address](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L79),
corresponding to the entry we are mapping, we convert the two-dimensional index
(`[i][j]`) to a one-dimensional index (`[i * w + j]`) and we multiply this 1d
index by the page size: `(cur_table * TABLE_ENTRIES + cur_entry) * PAGE_SIZE`.
After that, we set the flags we want for the entries. In our case **Present**
and **Read/Write**. We will be mapping 4 MiB of memory per page table. 

> **Note**  
> Because the TLB only cares about 4KiB page frame addresses, it doesn't care
> about bits `0..11` for getting the physical addresses, so they are used for
> flags.

After that, we [write the address](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L83-L86)
of the page table to the current page directory entry, with the **Present** and
**Read/Write** flags. Note that the bit numbers for these flags are not the same
ones as the bits used in the page table entries. See the [enums](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L18-L51)
for more information.

#### Removing write permissions from read-only sections

Before loading the page directory and enabling paging, we need to remove the write
permission for the read-only pages. For example, the `.rodata` section contains
all the string literals, and should be read-only. 

To get the page numbers that the `.rodata` section is using, we need the
addresses of the start and end addresses of the section. For that, we have put
some symbols in our [linker script](https://github.com/fs-os/fs-os/wiki/Compiling#linker-script),
which we [declared as `extern`](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L53-L61)
in this same source file. These symbols **will not** contain the address of the
sections, but will instead "**be placed**" at those locations. We can get their
address by simply doing `&symbol`. Once we get the address, we [shift it 12 bits](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L89-L90),
which is the same as dividing by 4096 (the page size), to get the page number of
the start and end of the section.

Note that we will subtract one from the end index, because it actually points to
the **start of the next section**:

```texinfo
             |--- a_end
             |--- b_start (same location as a_end)
             |
             v
-------------+-------------         -------------+-------------
   Section A | Section B      ...      Section B | Section C
-------------+-------------         -------------+-------------

             |                                   |
             +-----------------------------------+
             (pages used by Section B)

```

> **Note**  
> We want to remove write permissions to the last page of Section A, not the
> first page of Section B.

Note that these two indexes are the **raw one-dimensional indexes** of our
two-dimensional page table array. Before clearing the writable flags of the
pages we want, we [create a local pointer](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L96-L97)
with the 1d address of the page tables array. Then, we can [iterate](https://github.com/fs-os/fs-os/blob/8af0e8b0e99fd5809394ca1505a967ad5972c209/src/kernel/paging.c#L99-L102)
from start to end while clearing all the `PAGETAB_READWRITE` bits from those
entries.

#### Loading the page directory and enabling paging

Now that our Page Directory and Page Tables are ready, we can load it and enable
paging. To do this, we use the [`paging_load`](https://github.com/fs-os/fs-os/blob/effe67a2b4e854f59f82fc307d065ed8d63fa1d7/src/kernel/paging.asm#L4-L15)
and [`paging_enable`](https://github.com/fs-os/fs-os/blob/effe67a2b4e854f59f82fc307d065ed8d63fa1d7/src/kernel/paging.asm#L17-L32)
assembly functions, defined in [`src/kernel/paging.asm`](https://github.com/fs-os/fs-os/blob/main/src/kernel/paging.asm).

The `paging_load` function simply moves the first argument (address of the page
directory) to the `CR3` register. See *Vol. 3, Chapter 4.1*.

The `paging_enable` function sets the following bits in the `CR0` register (See *Vol. 3, Chapter 2.5*):
- `CR0.PG`: Bit 31. Enable paging.
- `CR0.WP`: Bit 16. Write protect. When set, the CPU can't write to read-only
  pages when privilege level is 0.
- `CR0.PE`: Bit 0. Enable protection. We are already in protected mode, but we
  still set it just to note that it is necessary for paging.

With the Page Directory loaded and paging enabled, we can now use logical memory
just like we would do normally, and the MMU will translate it.

## Heap

The heap (See [link](https://en.wikipedia.org/wiki/Heap_memory), [link](https://en.wikipedia.org/wiki/C_dynamic_memory_allocation#Heap-based)
and [link](https://en.wikipedia.org/wiki/Sbrk)) is simply a block of unused
memory reserved for runtime allocations. When a program needs some arbitrary
amount of memory at runtime, it asks for it and the kernel will return it from
this memory pool. In our case, we have a fixed-size memory area of [50MiB](https://github.com/fs-os/fs-os/blob/7096c3a8ad04f438713bcea9cc797744003077fd/src/kernel/include/kernel/heap.h#L10).

In our case, this memory area will be divided into **blocks** of memory
depending on what each task requests. To separate these blocks, we will use the
[`Block`](https://github.com/fs-os/fs-os/blob/7096c3a8ad04f438713bcea9cc797744003077fd/src/kernel/include/kernel/heap.h#L21-L26)
struct. It will act as a **header**, and it will store some information about
his corresponding memory block.

The structure of the header is the following:
- `Block.next`: Pointer to the next header in the linked list. NULL means that
  this is the last header.
- `Block.prev`: Pointer to the previous header in the linked list. NULL means
  that this is the first header.
- `Block.sz`: Size of the memory block in bytes. The size of the header is not
  included in this size.
- `Block.free`: Boolean indicating if the current block is being used or not.

#### Initializing the heap

We call [`heap_init`](https://github.com/fs-os/fs-os/blob/7096c3a8ad04f438713bcea9cc797744003077fd/src/kernel/heap.c#L15),
from `kernel_main`. First, it [initializes the heap](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L16)
to zeros. Then it [creates the initial Block header](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L18-L23)
at the start of our heap ([10MiB mark](https://github.com/fs-os/fs-os/blob/7096c3a8ad04f438713bcea9cc797744003077fd/src/kernel/include/kernel/heap.h#L9))
with NULL as `.next` and `.prev` members because it's the first and last block,
with the full heap size minus the size of the current block as `.sz` member, and
marked as free.

#### Allocating memory

Once we want to allocate memory at runtime, we can simply call [`heap_alloc`](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L24)
(libk's [`malloc`](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/libk/stdlib.c#L125-L128)
is just a wrapper for `heap_alloc`). Keep in mind that, unlike `malloc`, this
function takes an extra `align` parameter for specifying the alignment of the
returned address. Let's go over this function step by step:

1. This function iterates the block header linked list starting from the start
   ([`first_block`](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L13))
   to the end ([`.next` is NULL](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L32-L33)).
2. It checks if it's a [valid block](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L29)
   for allocating. That is, a free block with enough size for a new Block header
   and the requested block itself.
3. Once it has found a valid block, it checks if we need to add a [padding](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L38-L40)
   to the previous block for aligning the current one to the requested value
   (`align` parameter).
4. If [we are not aligned](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L41-L69),
   we will:
    - Calculate the [missing padding](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L42-L43)
      we need.
    - Check if our block will have [enough size](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L45-L48)
      after moving the header.
    - [Shift the current block header](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L50-L54)
      to add the padding.
    - Update the [size of the current block](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L56-L57)
      because we moved the header (that's why we checked earlier).
    - Add the padding to the size of the previous block and [update the previous block header](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L59-L64)
      since we moved the header.
    - Update the [next block header](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L66-L68)
      to reflect the same change.
5. We calculate the [new block header](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L71-L74)
   after the size we are allocating.
6. We initialize it by [adding it to the linked list](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L76-L82)
   as a free block with the remaining size.
7. We [update the values of the current block](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L84-L87)
   used for allocation, and we set it as non-free.
8. Finally, we [return a pointer](https://github.com/fs-os/fs-os/blob/08cb8b3e912a01d9a2055f25f9c296897fb23676/src/kernel/heap.c#L89-L91)
   to the memory block (not the block header).

If it reaches the end of the linked list (`.next` is NULL) and there has been no
valid block, it dumps the block list and panics.

#### Freeing memory

Once the program is done using the memory block it just allocated, it needs to
**free** that block by calling the [`heap_free`](https://github.com/fs-os/fs-os/blob/d3aa9ac165e964b9d33a21a65182d8586a79c2d8/src/kernel/heap.c#L71-L72)
function (libk's [`free`](https://github.com/fs-os/fs-os/blob/d3aa9ac165e964b9d33a21a65182d8586a79c2d8/src/libk/stdlib.c#L142-L143)
is just a wrapper for `heap_free`). All this function does is:

1. [Get the header pointer](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L107)
   by subtracting the size of the Block header struct from the address of the
   block we want to free.
2. If the next block is free, [merge it with the next one](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L109-L128).
   We do this to avoid fragmentation (ending up with 2 small free blocks instead
   of 1 big one). The merge process is the following:
    - [Add the size](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L112)
      of the next block plus the size of a Block header to the current header's
      size.
    - If the [next block has another one next](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L124)
      to it, [change that header's `.prev`](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L125)
      to the current header.
    - [Replace the current `.next`](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L127)
      pointer with the `.next` pointer of the next header.
3. Repeat the previous step with [`.prev` instead](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L130-L156).
   Keep in mind that we need to [update the current pointer](https://github.com/fs-os/fs-os/blob/8033957bcd9cddb86844b5c2de97c946fb6e028a/src/kernel/heap.c#L150-L151)
   variable (`blk`) since the header will be the previous one.
4. Mark the current block as free.

Inside `src/kernel/heap.c`, you can also find some functions to print all the
header information in case something unexpected happens and we need to debug.

## VGA

> **Note:**  
> The VGA console is currently only used to print an error if the
> [framebuffer](#framebuffer) mode is incorrect.
>
> We use our own [framebuffer console](#framebuffer-console) instead.

The [VGA text buffer](https://en.wikipedia.org/wiki/VGA_text_mode) is an array
of 80x25 VGA entries located at [`0xB8000`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/include/kernel/vga.h#L31-L35).
Each of these entries is 16 bits, and contains the foreground color, background
color and character. It has the following structure:

```
Background (0-15):   0bXXXX0000
Foreground (0-15):   0b0000XXXX
                     ----------
Final 8-bit color:   0bBBBBFFFF
Character ('A', 65): 0b0000000001000001
                     ------------------
Final VGA entry:     0bBBBBFFFFCCCCCCCC
```

Where:
  - `B` are the bits of the background color.
  - `F` are the bits of the foreground color.
  - `C` are the bits of the character we want in that entry.

The [`vga_entry_color` and `vga_entry`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/include/kernel/vga.h#L44-L63)
inline functions will be used to create these entries.

To initialize all the VGA variables, `kernel_main` calls [`vga_init`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L16).
All this function does is initialize the [`term_y` and `term_x`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L5-L6)
static variables to 0, set the default [foreground and background colors](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L19),
initialize the [`term_buf`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L21-L22)
pointer to `0xB8000`, and [clear the text buffer](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L24-L27).

After this, we can use other functions line [`vga_putchar`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L54)
and [`vga_print`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L84)
for printing characters to the VGA console. When printing special characters
like `'\n'`, we need to increase the Y position and reset the X position to 0,
and if the Y position can't be increased, [scroll/shift the console rows](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/kernel/vga.c#L42)).

Before adding our own [framebuffer console](framebuffer-console), libk's
[`putchar`](https://github.com/fs-os/fs-os/blob/a878c161835d4907d3cc500d37420dc408baa95c/src/libk/stdio.c#L569)
was a wrapper for `vga_putchar`.

## Framebuffer

<!-- TODO -->

The `kernel_main` function only uses the VGA console for printing a message
once it starts, and for printing an error message if the framebuffer is not
supported (the [type is not RGB](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/kernel.c#L157-L160)).
The framebuffer type is checked from the multiboot info returned by the
bootloader, for more info, see [multiboot](#multiboot-header).

Once we know the framebuffer type is right, we call [`fb_init`](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/framebuffer.c#L11-L12)
with the framebuffer info from the multiboot struct. This function just
initializes the global static [framebuffer variables](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/framebuffer.c#L4-L9)
and it will clear the framebuffer to black. The framebuffer is just an array of
32 bit entries (this value depends on `mb_info->framebuffer_bpp` (Bits per
pixel) but in our case should be 32). This array contains an entry for each
pixel on the screen, and the width and height is also returned by the
bootloader. The multiboot info also contains the `framebuffer_pitch`, which is
just the width of the framebuffer in **bytes** (Should be `(width * bpp / 8)`).
Example of an entry of the framebuffer:
```
+------------+------------+------------+------------+-----
| 0x00FF0000 | 0x00FFFF00 | 0x00800080 | 0x000000FF | ...
+------------+------------+------------+------------+-----
^
Framebuffer address

The first 4 pixels of the screen would be red, yellow, purple and blue. First
byte is unused (afaik). Next byte is red (0-255), next green (0-255) and next
blue (0-255).

The array will have an entry for every pixel on the screen. Once we iterated
the entries of the width of the screen (the number of bytes should be the
pitch), we know we are on the next row of the screen (y1, x0).
```

This file also has some functions for drawing [pixels](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/framebuffer.c#L27-L29)
or [rectangles](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/framebuffer.c#L36-L38)
to the framebuffer. There are also some inline wrappers for the functions in the
[header](https://github.com/fs-os/fs-os/blob/f49e066b7e12577925ef0a56748567b387181a59/src/kernel/include/kernel/framebuffer.h#L24-L25),
that instead of using a `uint32_t` color as parameter (like `0xFF0000` for red), it
uses 3 RGB parameters for each color.

## Framebuffer console

Once we initialize the framebuffer, we can use those functions to draw pixels
on the screen. We can use this to draw our own characters and make our own
console. All the related functions can be found in
[`src/kernel/framebuffer_console.c`](https://github.com/fs-os/fs-os/blob/main/src/kernel/framebuffer_console.c).

`kernel_main` calls [`fbc_init`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L64-L67)
with the following parameters:
- `y`: Y position of the console on the screen in pixels.
- `x`: X position of the console on the screen in pixels.
- `h`: Height of the console on the screen in pixel.
- `w`: Width of the console on the screen in pixel.
- `font`: A pointer to a font struct of the font we are going to use. See bellow.

The first thing this function will do is initialize the main framebuffer
console context ([`fbc_ctx`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/framebuffer_console.h#L19-L33)
struct). The first struct is declared in that same file as static
([`_first_ctx`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L16-L27))
but is only used to initialize the
[`ctx`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L28)
pointer. This pointer to the current fbc context is meant to replace the old
static global vars (see [old globals](https://github.com/fs-os/fs-os/blob/2b4009c2c34c3b69752d3f41026f15d0d69a0277/src/kernel/framebuffer_console.c#L11-L29)),
making it possible for apps to switch context (for example the [curses lib](https://github.com/fs-os/fs-os/blob/main/src/libc/curses.c)).

It gets the [size of the console](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L73-L75)
in chars, and stores them in [`ctx->ch_h` and `ctx->ch_w`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/framebuffer_console.h#L25-L26).
The number of chars of the console will be the size of the console in pixels
divided by the width or height of the font. It also saves the font pointer in
that struct so it can be used by other functions (usually other framebuffer
console functions, like [`fbc_putchar`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L310)).

This struct also contains [`cur_y` and `cur_x`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/framebuffer_console.h#L31-L32),
which are used by the functions to know where to put the next char. You can
think of it as a "current cursor/console location". We also store a [`color_pair`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/color.h#L7-L10),
which contains a foreground and background, in this case used to know the
current colors for printing. The colors are just 32 bit unsigned integers, and
the struct is defined in [`src/kernel/include/kernel/color.h`](https://github.com/fs-os/fs-os/blob/main/src/kernel/include/kernel/color.h).
This file also contains the `#define`'s for the [color palette](https://github.com/fs-os/fs-os/blob/2b4009c2c34c3b69752d3f41026f15d0d69a0277/src/kernel/include/kernel/color.h#L22),
which should be used for consistency across functions when printing text.

This file also has a static boolean variable used to know if we should shift
the console text on the next printed char. This is needed so we don't shift the
console when printing a line like `"test\n"`, leaving an empty line at the
bottom. If we print that, we should shift on the next char and then continue
printing. Not using this method also created a slight black blinking effect
when scrolling, because it was instantly clearing and shifting the line it just
printed. See `fbc_putchar` explanation bellow for more info.

Finally, the `fbc_init` function allocates the needed **entries** (one for each
console char) using [`malloc`](#heap). The [`fbc_entry`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/framebuffer_console.h#L12-L17)
struct is defined in `src/kernel/include/kernel/framebuffer_console.h` and it
contains the 8 bit character of the console, the foreground color of that
character and the foreground color. `fbc_init` initializes the entry array we
just allocated by calling [`fbc_clear`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L103-L105)
and displays the changes on the screen by calling [`fbc_refresh`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L349-L353).
The `fbc_refresh` function updates each character on the screen, so it should
not be used for every change we make to the console array. Instead, we update
the needed pixels when we draw each char.

For drawing the actual font characters on the screen we can use the inline
function [`fbc_refresh_entry`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L36-L38)
This function does the following:
1. Get the specific `fbc_entry` of the array from the y and x parameters.
2. Iterate the font height and width (see bellow).
3. Get the final position of the current font pixel on the screen:
    - Get the framebuffer console offsets (`ctx->y` and `ctx->x`)
    - Convert the position inside the framebuffer console array to pixels (array
      position * font height). This will give us the pixel position of 
      the first pixel of the char on the framebuffer (not on the screen).
    - Get the current pixel offset of the font position we are trying to draw.
    - Add those 3 values to get the real screen position of the pixel we want to
      draw.
4. Check if we should draw the current font pixel or not by calling the inline
   function [`get_font_bit`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/font.h#L14-L18),
   defined in `src/kernel/include/kernel/font.h` (see bellow).

The [font struct](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/font.h#L7-L12)
is defined in `src/kernel/include/kernel/font.h` and it contains the width and
height of the chars in px, the name of the font, and a pointer to the font
character array. The fonts have the following format:
```c
font_arr[256][] = {
    /* ... */

    /* 'A' */
    {
        0x00, /* 00000000 */
        0x00, /* 00000000 */
        0x38, /* 00111000 */
        0x44, /* 01000100 */
        0x44, /* 01000100 */
        0x44, /* 01000100 */
        0x7C, /* 01111100 */
        0x44, /* 01000100 */
        0x44, /* 01000100 */
        0x44, /* 01000100 */
        0x00, /* 00000000 */
        0x00, /* 00000000 */
        0x00, /* 00000000 */
    },

    /* ... */
};
```
To make it easier, there are [defines](https://github.com/fs-os/fs-os/blob/2b4009c2c34c3b69752d3f41026f15d0d69a0277/src/kernel/include/fonts/font_defines.h)
for the bytes of the font rows. You can see an example on the [main font file](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/fonts/main_font.h).

> **Note**  
> The main font is currently [cozette](https://github.com/slavfox/Cozette) and
> [bdf2c](https://github.com/pixelmatix/bdf2c) was used to convert it. Huge
> credits to both of those repos.

The `get_font_bit` function accesses the char index of the font array, the row
index of the font (*y*) and the **bit** for the current column (*x*).

In that same file there are also other useful functions for writing text like
[`fbc_write`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L128-L130),
[`fbc_sprint`](https://github.com/fs-os/fs-os/blob/2b4009c2c34c3b69752d3f41026f15d0d69a0277/src/kernel/framebuffer_console.c#L122-L124)
or [`fbc_putchar`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L135-L137).
Currently libk's [`putchar`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/libk/stdio.c#L359-L360)
is just a wrapper for `fbc_putchar`.  This function does the following:
1. Check if the char is `'\n'`, since we don't treat it as a normal char. If it
   is a newline:
    - Write the newline char to the `ctx->fbc` array, because although we don't
      print it, it's useful to know where the line ends.
    - If the terminal isn't full, jump to the next line, if it is full,
      **store** that we want to shift the rows and stay on the last line (see
      bellow).
    - Reset the *x* position.
2. Check if the char is `'\t'`, since we want to print [~](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L174-L175)
   [4](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/include/kernel/framebuffer_console.h#L10)
   spaces instead (Calling `fbc_putchar` recursively).
3. If it's a normal char, append it to `ctx->fbc` at the current *y* and *x*
   positions (`ctx->cur_y` and `ctx->cur_x`).
4. Refresh on the screen **only** the current char that we just printed.
5. Increase the *x* position and check if we reached the end of the line (jump
   to the next one).

When we encounter a newline, or if the line we are printing is too long, we
want to jump to the next line and set the position to 0. If we did this
immediately (for example when we encountered a newline), it would print the
current line and instantly shift the array, leaving the last line empty.
Instead, we use the [`should_shift`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L30-L32)
global variable to store that we want to shift the console [the next time](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L247-L254)
we print a char.

There are also some other functions for setting the current colors for the next
print. See [`fbc_getcols`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L425-L426),
[`fbc_setcol`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L431-L432),
[`fbc_setfore`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L437-L438),
[`fbc_setback`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L442-L443)
and [`fbc_setcol_rgb`](https://github.com/fs-os/fs-os/blob/e659d1528d60ca8c5f89a8b7f5996284f8488580/src/kernel/framebuffer_console.c#L447-L449).

## PIT

Next thing `kernel_main` does is [set up the PIT](https://github.com/fs-os/fs-os/blob/2dfd27803f6af76bcd3910b0f7cd205b6c300001/src/kernel/kernel.c#L180-L181),
or [Programmable Interval Timer](https://wiki.osdev.org/Programmable_Interval_Timer).
The way the PIT works is pretty simple (at least for our use). The PIT has an
oscillator that runs at [~1193182](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L7-L8)
hz per second, and we can configure it to emit a [hardware interrupt](#idt)
(IRQ) each *N* hz. If we wanted it to send us an interrupt every 500 ms, because
we know that the PIT oscillates 1193182 times in a sec, we can [divide it](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L10-L11)
by 2 so we get one every 500 ms. Basically, it would be "If 1 sec is 1193182
hz, and 500 ms is half a sec, we want an interrupt every 1193182 / 2 hz".

The PIT has 3 channels: 0, 1 and 2. We will be using channel 0 for stuff like
sleep and time functions, and channel 2 for the [PC speaker](#pc-speaker). We
can configure the channels by writing the channel and mode to the *command IO
port* for the PIT ([`0x43`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L17)):
- [**Bits 6..7**](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L21-L24)
  of the byte are the channel bits. They are used to select the channel we want
  to configure.
- [**Bits 4..5**](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L26-L29)
  of the byte are the access mode. It's used to select that byte we want to
  read/write (we can write 8 bits at a time but the PIT works with 16 bits). We
  can read/write the first 8 bits, the last 8 bits, or the 16 bits (will
  transfer lower 8 and then the high 8).
- [**Bits 1..3**](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L31-L38)
  of the byte are the [operating mode](https://wiki.osdev.org/Programmable_Interval_Timer#Operating_Modes)
  flag. Here we can select the mode of the interrupt/interval. In our case, we
  will be using the **rate** mode (`011`) most of the times.
- [**Bit 0**](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L40-L41)
  of the byte determines if we are using **binary mode** (`0`) or **BCD mode** (`1`).
  We will be using binary mode.

As you can see, there are `#define`'s for all of those flags, so we can *OR*
them and have a more readable code instead of just a `0x36` that we don't
understand.

`kernel_main` calls [`pit_init`](https://github.com/fs-os/fs-os/blob/2dfd27803f6af76bcd3910b0f7cd205b6c300001/src/kernel/pit.c#L7-L9)
with 1000 as frequency. This 1000 is the amount of interrupts we want in a
second (each 1 ms). The function [gets the real hz](https://github.com/fs-os/fs-os/blob/2dfd27803f6af76bcd3910b0f7cd205b6c300001/src/kernel/pit.c#L10-L13)
(defined in [`src/kernel/include/kernel/pit.h`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pit.h#L10-L11))
between interrupts for the PIT, [sets the mode](https://github.com/fs-os/fs-os/blob/2dfd27803f6af76bcd3910b0f7cd205b6c300001/src/kernel/pit.c#L15-L17)
using the command IO port, and [writes both halfs](https://github.com/fs-os/fs-os/blob/2dfd27803f6af76bcd3910b0f7cd205b6c300001/src/kernel/pit.c#L19-L21)
of the 16 bit hz delay to the channel IO port.

The main function of the PIT in our kernel is the `time.h` (sleep) functions
(Also the [PC speaker](#pc-speaker)). Because the PIT calls an interrupt every
*N* hz (in our case every ms), we can increase a count every interrupt so we
can keep track of how many ms have passed or how many we have left from a
count. First we set the PIT ISR (Interrupt Service Routine) in the IDT (It's
the first hardware exception). For more information see [IDT](#idt). We [set up](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/idt.c#L113)
the [PIT handler](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/idt_asm.asm#L53-L60),
which is defined in `src/kernel/idt_asm.asm`. This assembly function will be
called every 1 ms and it just calls [`pit_dec`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pit.c#L43-L45).
The `pit_dec` function simply decreases the [PIT tick count](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pit.c#L39-L41)
static variable if it's more than 0 and then [resumes interrupts](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pit.c#L49-L51).

Because we have a hardware interrupt every 1 ms that decreases a count, if we
want to, for example, sleep 500 ms, we can write 500 to that count and wait
until that count reaches 0. This is exactly how the [`time.h`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/libk/time.c)
functions work. We just set the tick count to the ms we want to wait with
[`pit_set_ticks`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pit.c#L54-L56)
and wait until [`pit_get_ticks`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pit.c#L60-L62)
returns 0.

## PC Speaker

We can use the channel 2 of the PIT for making noise with the [PC speaker](https://wiki.osdev.org/PC_Speaker).
The PC speaker can be in the *in* or *out* position, we can change this by setting
the **bit 1** (`0000 0010`) on the IO port [`0x61`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pcspkr.h#L7-L8).
Instead of setting it manually, we can use the **bit 0** (`0000 0001`) of the same
port to tell the PC speaker to read from the channel 2 of the PIT.

The way of [playing a frequency](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pcspkr.c#L10-L11)
through the PC speaker is similar to the way we initialize the PIT itself.
First we set the mode using the PIT's command port (We use channel 2, LO/HI
access, rate mode and in binary mode). Then we set the frequency for the
channel 2, and if both bits of the `0x61` IO port are not 1, we set them to 1.
When we want to make the [PC speaker stop](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pcspkr.c#L32-L33),
we just set those 2 bits to 0.

We can beep for a specific amount of time with a specific frequency using the
[`pcspkr_beep_custom`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/pcspkr.c#L39-L41)
function. The function uses the [`Beep`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/pcspkr.h#L10-L13)
struct for simplicity.

## RTC

The [RTC](https://wiki.osdev.org/RTC), or Real Time Clock, is a chip that keeps
the computer time up-to-date. We use this chip to get the computer's current
time and date by reading and writing to specific IO ports. When we want to read
some data (for example the current minute), we need to select the register that
we want to read by [writing](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L41)
to a specific IO port ([`0x70`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L12))
and then reading from the data IO port ([`0x71`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L13)).
The RTC obviously needs to update often, so we want to make sure we are not
reading some value when its being updated. We can check if the RTC is being
updated by reading the last bit (7) of the [*A* register](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L24).
We do this the same way we would check any other register, first write that we
want to read register *A*, and then [read it](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L28-L33)
from the data port.

Once [we know](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L37-L39)
that we are not updating, we can read and return the specified register. The
[`get_reg`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L35-L36)
static function just selects and returns the [specified register](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L16-L26)
when we know the RTC is not updating.

The [`rtc_get_data`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L45-L47)
function returns the actual value of a specific register from [the enum](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L16-L26).
On top of the `is_updating` check, we want to make sure we get the same values
[twice in a row](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L50-L54)
for consistency. When we know for sure we have the right values, we check the
third bit (2) of the [*B* register](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/rtc.c#L25)
to check if we should convert the data we got to binary.

<!-- TODO: The "binary conversion" part is a bit confusing, but it was in the osdev wiki example -->

With this `rtc_get_data` function we can check for each item of the current
date and time. This file also has other functions for returning filled [`Time`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/datetime.h#L5-L9)
and [`Date`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/datetime.h#L11-L16)
(and [`DateTime`](https://github.com/fs-os/fs-os/blob/e692728ed4b9f6d03c6f46cb334de2486ae35667/src/kernel/include/kernel/datetime.h#L18-L21))
structs. These structs are defined in `src/kernel/include/kernel/datetime.h`.

## Keyboard

As you saw in the [IDT](#idt) section, we mapped the keyboard handler to the
second hardware interrupt of the first Programmable Interrupt Controller
(Interrupt 33). We specifically map the [`irq_kb`](https://github.com/fs-os/fs-os/blob/3e86c94f25031e66063598dce50551e28bcac749/src/kernel/idt_asm.asm#L64-L76)
assembly function. This assembly function is just a wrapper for `kb_handler`.

Note that this function also [clears the direction flag](https://github.com/fs-os/fs-os/blob/3e86c94f25031e66063598dce50551e28bcac749/src/kernel/idt_asm.asm#L70-L73)
with the [`cld`](https://www.felixcloutier.com/x86/cld) assembly instruction. This
is required by the [i386 System V ABI](https://www.sco.com/developers/devspecs/abi386-4.pdf)
(This document contains really useful information):

> **i386 System V ABI - Registers and the Stack Frame (Page 38)**  
> The flags register contains the system flags, such as the direction
> flag and the carry flag. The direction flag must be set to the
> "forward" (that is, zero) direction before entry and upon exit
> from a function. Other user flags have no specified role in the
> standard calling sequence and are not preserved.

The `irq_kb` assembly function calls the [`kb_handler`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L86-L88)
function, located inside `src/kernel/keyboard.c`. This function first reads the
[status IO port](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L16)
(`0x64`), which contains some [flags](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L20-L32)
that we will use to know if we should read a key press (or release). We check
if the `KB_STATUS_BUFFER_OUT` flag (`0000 0001`) is set, and if it is, we [read
the character](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L95)
from the [data IO port](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L15)
(`0x60`). The highest bit of this byte, will be 1 if the key is being released,
or 0 if the key is being pressed. We store this value in a [variable](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L97-L98)
and we [clear](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L99)
that bit from the old key variable. If the key is being pressed, set the
`KB_FLAG_PRESSED` [flag](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L34-L37)
in the [`key_flags` array](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L44-L47).
Each byte of this array will contain flags in each bit, giving information
about that index char. For example:
```c
static uint8_t key_flags[128] = {
    /* ... */

    /* Index 72 ('H') */
    ['H'] = 00000001,

    /* ... */
};
```

In the last example, because the last bit of `key_flags['H']` is set to 1, we
know the key is being held. When the key is released, we [set that bit to 0](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L102-L103).

After storing the key state, we check if the current key is special (like
shift, caps lock, etc.) with the [`check_special`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L62-L63)
static inline function. This function checks (for now) if the current key is
shift or caps lock, and sets the specific variables to 1 if needed. It checks
if the current key is special by comparing it with the special indexes on the
`.special` array of the current layout (See bellow). The [`layout`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/include/kernel/keyboard.h#L49-L55)
struct is defined in the keyboard header, located in `src/kernel/include/kernel/keyboard.h`.
This layout struct contains a pointer to the default layout, the layout when
holding shift, and an array containing the key codes of the special keys that
don't have a char to display (Arrows, shift, caps, etc.).

<details>
    <summary>Example of the .special array in the US layout with left shift key code</summary>
    <br>

Key codes received when using an US layout:
```
+------+------------+
| 0x29 | ...        |
+------+------------+
| 0x2A | Left shift |
+------+------------+
| 0x2B | ...        |
+------+------------+
```

Because this key code might not be the same for a different layout, we store
the key codes for special keys in an array, inside the `layout` struct:
```c
en_layout.special[2] = 0x2A;
```

Left shift is in the index 2 of the special array because it's the second
special key in the key code list. To keep track of the special key indexes, we
use the [`kb_special_indexes`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/include/kernel/keyboard.h#L11-L16)
enum, defined in the same `keyboard.h` header:
```c
enum kb_special_indexes {
    KB_SPECIAL_IDX_ESC = 0,
    KB_SPECIAL_IDX_LCTRL,
    KB_SPECIAL_IDX_LSHIFT, /* <-- The key code we want */
    KB_SPECIAL_IDX_RSHIFT,
    /* ... */
};
```

Those indexes will remain the same across all layouts (even if the shift key
code is not the same in 2 layouts, it will be in the same index inside the
`.special` array).

Now that we know where our key code is, we can [store them](https://github.com/fs-os/fs-os/blob/3e86c94f25031e66063598dce50551e28bcac749/src/kernel/include/layouts/en.h#L79-L111)
in order when declaring the layout:
```c
en_layout.special = (uint16_t[]){
    [KB_SPECIAL_IDX_ESC]    = 0x1,
    [KB_SPECIAL_IDX_LCTRL]  = 0x1D,
    [KB_SPECIAL_IDX_LSHIFT] = 0x2A, /* <-- Index 2 of the .special array, key code 0x2A */
    [KB_SPECIAL_IDX_RSHIFT] = 0x36,
    /* ... */
};
```

So we can check if the [key code matches](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L65)
for the current layout using:
```c
if (key_code == cur_layout->special[KB_SPECIAL_IDX_LSHIFT])
    /* ... */
```

Because the key codes and the `.special` arrays depend on the used layout, and
its not constant at compile time, we can't use a `switch()` there.

You can see the key codes for the english layout in [the PS/2 keyboard page](https://wiki.osdev.org/PS2_Keyboard#Scan_Code_Set_1)
of the osdev wiki.

</details>

Once we know if we should use shift or something like that, we get the final
layout (default or shift) using the [`get_layout`](https://github.com/fs-os/fs-os/blob/1c12be5a0aeeb447e4fe7a0367f4d3ffd5660ae1/src/kernel/keyboard.c#L76-L78)
static inline function.

We get the final char to display from the current layout and store it in the
`final_key` char variable. If the key was not pressed and it was released, or
the char can't be printed, we don't need to do anything else.  We only continue
if a program is waiting for user input. To check this, we use the
[`getting_char`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L65-L66)
static variable, set to true when a program [calls `kb_getchar`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L252-L253).

Once we know someone wants the input, we check if [`wait_for_eol`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L61-L63)
is true or false. This static variable is set by [`kb_raw` and `kb_noraw`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L226-L234),
and it's used to know if we should use a line buffer and wait for a newline
before `kb_getchar` returns any user input (this is how it's usually managed in
modern terminals). If we [are not using](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L141-L144)
this line buffer feature, we can [write directly](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L146)
to the `getchar_buf` buffer instead of the line buffer (see `kb_getchar`
explanation bellow), and we are done.

So if we got [this far](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L158-L159),
we know the following:
- The key was **pressed** and not **released**. [We checked this earlier](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L129-L130).
- The char can be displayed. [We just continue](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L135-L137)
  if it's 0.
- We are [getting a char](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L139-L140).
  If a program is not waiting for input (sleeping, doing something else, etc.),
  we just ignore it. See `kb_getchar` explanation bellow.
- We [want to wait for EOL](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L141-L144)
  (`'\n'`).
- We [have room](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L155-L156)
  for the line input.

If all those conditions are met, we want to use the line buffer. We [write the
key char](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L158-L159)
to the [`getchar_line_buf`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L73)
array. We need 2 arrays ([`getchar_buf`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L71)
and `getchar_line_buf`) so the `kb_getchar` function doesn't read the input
chars until the user finished the line (just like in modern linux terminals).
As we explained above, to enable and disable this feature, we use the
`wait_for_eol` variable and `kb_raw`/`kb_noraw` functions.

Once we wrote the final char to the line buffer, we need to check if it was a
special char. For example:
- In the [case of `'\n'`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L163-L172),
  the user is done with the input, and we need to [copy the line buffer](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L165)
  to the final one, and also [clear the line](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L166)
  we just moved.
- In the [case of `'\b'`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L173-L184),
  because we are using a line buffer, we can edit the input before it gets sent
  to any program. In this case we [delete the last char](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L179-L184)
  of the input (if it was not empty) and print the `'\b'` char. The backspace
  char gets handled by the [framebuffer console](#framebuffer-console) (see
  [this line](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/framebuffer_console.c#L284-L305)),
  so we don't have to worry about that. We need to check if we have something
  to delete before printing because we don't want to delete another program's
  text, for example.

As you can see, we don't always display the character the user just pressed
(for example if it pressed backspace with no text to delete), so if the key we
just handled was not special, and we [want to print it](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L57-L59)
(set by [`kb_echo` and `kb_noecho`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L211-L219)),
we can safely [display it](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L185-L192).

Once we are done with the keyboard handler, we tell the CPU that we can [resume
hardware interrupts](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L197-L199).

The [`kb_getchar`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L250-L251)
function returns the user chars from the keyboard once the `getchar_buf` array
is not empty (libk's [`getchar`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/libk/stdio.c#L372-L373)
is just a wrapper for `kb_getchar`, no `stdin` yet). As we explained above,
this array will get filled by `kb_handler` either:
- When the user has finished writing a line (if `wait_for_eol` is true).
- When the user presses a key (if `wait_for_eol` is false).

First of all, it sets the [`getting_char`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L65-L66)
volatile variable [to true](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L252-L253)
so we only get input when `kb_getchar` has been called. On each call, it
returns a char of the `getchar_buf` array. We need a [volatile pointer](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L256)
so gcc doesn't optimize the [while loop](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L257-L258)
with `-O2`.

This file also has a [`kb_held`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L202-L204)
function for checking if a char is being held. This `key_flags` array is [set by
`kb_handler`](https://github.com/fs-os/fs-os/blob/420a2533fc9c876a969842fed218159baf2755ea/src/kernel/keyboard.c#L124-L133)
when receiving input.

## Multitasking

> **Note**
> The current multitasking system is a very simple Round Robin manual
> implementation, and its supposed to change soon. It is currently not being
> used by the OS itself.

The multitasking system is a very simple [Round Robin](https://wiki.osdev.org/Scheduling_Algorithms)
algorithm that needs to be switched manually. Each task has its own context, and
the current context is switched when we want to change tasks. The context
structure is defined as [`Ctx`](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/include/kernel/multitask.h#L9-L21)
in C, and [`ctx_t`](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/structs.asm#L66-L76)
in assembly (we will call it `Ctx` from now on).

The first thing we need to do is create the initial kernel task. We do this by
calling the [`mt_init`](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L27-L29)
function from `kernel_main`. This function is defined in
`src/kernel/multitask.asm`. The first `Ctx` struct is declared from that same
file, using the `istruc` NASM macro (structure instance).

The `Ctx` structs form a double linked list with the `.next` and `.prev`
property. The first context struct created by `mt_init` will have [itself](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L31-L33)
as `.next` and `.prev` contexts. This struct also contains a pointer to the
bottom of the stack of the current task. We [declared a label](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/boot.asm#L62-L68)
for the bottom of our main kernel stack in `src/kernel/boot.asm`, so we will
[use that](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L35-L36)
for the first task.

We [save](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L38-L39)
the current `esp` register and we also [save](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L41-L43)
the [current `cr3` register](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/paging.asm#L11-L12)
used for [paging](#paging) in that same task context.

The `.state` property is not currently being used, we [set it to
0](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L45-L46).
We [save](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L48-L49)
the first task name which is [declared](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L19-L20)
in that same file.

Once we fill the `first_ctx` struct, we [load it](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L51-L52)
to the [`mt_current_task`](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L5-L6)
pointer. This pointer, declared in that same file as *global*, will be used to
store the address of the current task context struct.

The [`mt_newtask`](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L56-L60)
assembly function creates a new task with a given name and entry point. We
allocate the size of a `Ctx` struct, which will be saved to the `eax` register.

> **Note**
> The `ctx_t_size` symbol is created aromatically by NASM when we create a
> `struc`. For example `struc NAME` will always create a `NAME_size`.

We [move](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L68-L70)
the first argument (task name) to `edx` and the second one (entry point) to
`ecx`. We immediately store the task name to the `.next` property of the new
context struct we allocated and we fill the flags with zeros.

We also use `edx` to [save](https://github.com/fs-os/fs-os/blob/81c8bfc3a50e38882c2a67e5f52eab4dea4de938/src/kernel/multitask.asm#L75-L77)
the `cr3` register (For now all tasks use the same virtual memory). We need to
use a register like `edx` to move `cr3` because we can't `mov` it directly to an
address.

After this, we insert the new task context pointer we just allocated into the
double linked list of context structs, right after the current task used to call
`mt_newtask`. We do the following
[steps](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L96-L103):

```
   [edx] (1)     [eax]       (2) [ecx]
 [cur_task] -> [new_task] -> [cur_task.next]
    | ^         | ^  ^ |         ^ |
    | |---(3)---| |  | |---(4)---| |
    |-----(5)-----|  |-----(6)-----|
```

1. Preserve entry point of the program (`ecx`) and store the address of the
   current task address into `edx`.
2. Store the current task's `.next` property into `ecx`.
3. Save that current context address into the new task's `.prev` property.
4. Save the `.next` property of the current task (`ecx`) into the new task's
   `.next` property.
5. Save the new task's address into the current task's `.next` property.
6. Save the new task's address into the `.prev` property of the old
   `cur_task.next` (`cur_task.next.prev = new_task`).
7. Restore `ecx` (entry point of task).

After that, we will [allocate the 16KiB
stack](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L105-L114)
of the new task. We preserve `eax` and `ecx` for the `malloc` call, and we save
the returned allocated stack to `edx`. We then save that to the `.stack`
property of the new task context. This property is used to store the top of
the stack (lowest address of the stack in memory), and it's used to call `free`
once we want to kill the task.

We then [save on the stack](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L131-L142)
the registers that will be popped when switching tasks in reverse order, the
last one being the entry point of our new function.

The [`mt_switch`](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L149-L152)
assembly function changes the current task context to the specified one.

It pushes `edi`, `esi`, `ebp` and `ebx` (System V ABI registers that need to be
preserved by called) to the stack, and they will be popped in reverse order on
the next switch call. After that it [updates](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L161-L169)
the `.esp` property of the current task.

We [move](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L171-L174)
the address of the new task (first parameter) to `esi` and then save that into
the current task address. We load the `esp` and `cr3` registers (only if `cr3`
should change).

We pop the `edi`, `esi`, `ebp` and `ebx` registers, which would have been pushed
by `mt_switch` (or initialized as 0 by `mt_newtask`).

Ending a task with [`mt_endtask`](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L195-L199)
is pretty similar to creating one, but we remove the item from the linked list.
First, we remove the `Ctx` from the linked list. Make the previous item's
`.next` point to the address at the `.next` property of the task we want to
free, and then make the next item's `.prev` point to the `.prev` pointer of the
task we want to free:

```
 [ prev task ] -> [ task to free ] -> [ next task ]
      ^   |                              ^   |
      |   |-------------(1st)------------|   |
      |-----------------(2nd)----------------|
```

There are also 2 small functions, one is [`mt_gettask`](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.asm#L240-L243),
declared in that same assembly file, and the other one is [`dump_task_list`](https://github.com/fs-os/fs-os/blob/cd501df904696d6ad19892f5c1901bd3631722cc/src/kernel/multitask.c#L6),
declared in `src/kernel/multitask.c`. `mt_gettask` returns a pointer to the
current `Ctx` struct being used, and `dump_task_list` prints the double linked
task list in a visual format starting from the current one.
