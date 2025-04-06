
:warning: **OUTDATED**

### [Home](https://github.com/fs-os/fs-os/wiki)
- [Home](https://github.com/fs-os/fs-os/wiki)
- [Important notes](https://github.com/fs-os/fs-os/wiki#important-notes)
- [Acronyms](https://github.com/fs-os/fs-os/wiki#acronyms)

---

### [Compiling](https://github.com/fs-os/fs-os/wiki/Compiling)
- [Compiling](https://github.com/fs-os/fs-os/wiki/Compiling#compiling)
    - [Requisites](https://github.com/fs-os/fs-os/wiki/Compiling#requisites)
    - [Building](https://github.com/fs-os/fs-os/wiki/Compiling#building)
- [Makefile structure](https://github.com/fs-os/fs-os/wiki/Compiling#makefile-structure)
    - [Linker script](https://github.com/fs-os/fs-os/wiki/Compiling#linker-script)

---

### [Kernel and bootloader](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader)
- [Bootloader](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#bootloader)
- [Kernel](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#kernel)
    - [Multiboot header](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#multiboot-header)
    - [Entry point](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#entry-point)
    - [GDT](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#gdt)
    - [Main function](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#main-function)
    - [IDT](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#idt)
        - [What is an interrupt?](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#what-is-an-interrupt)
        - [Interrupt Service Routines (ISRs)](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#interrupt-service-routines-isrs)
        - [Filling the IDT](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#filling-the-idt)
        - [Exception handlers](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#exception-handlers)
        - [Loading the IDT](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#loading-the-idt)
    - [Paging](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#paging)
        - [Logical and physical memory](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#logical-and-physical-memory)
        - [Mapping pages](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#mapping-pages)
        - [Mapping from the code](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#mapping-from-the-code)
        - [Removing write permissions from read-only sections](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#removing-write-permissions-from-read-only-sections)
        - [Loading the page directory and enabling paging](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#loading-the-page-directory-and-enabling-paging)
    - [Heap](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#heap)
        - [Initializing the heap](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#initializing-the-heap)
        - [Allocating memory](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#allocating-memory)
        - [Freeing memory](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#freeing-memory)
    - [VGA](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#vga)
    - [Framebuffer](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#framebuffer)
    - [Framebuffer console](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#framebuffer-console)
    - [PIT](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#pit)
    - [PC Speaker](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#pc-speaker)
    - [RTC](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#rtc)
    - [Keyboard](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#keyboard)
    - [Multitasking](https://github.com/fs-os/fs-os/wiki/Kernel-and-bootloader#multitasking)

---

### [Apps](https://github.com/fs-os/fs-os/wiki/Apps)
- [sh](https://github.com/fs-os/fs-os/wiki/Apps#sh)
- [piano](https://github.com/fs-os/fs-os/wiki/Apps#piano)
