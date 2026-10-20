---
title: "Learning ELF: The Foundation of Linux Binary Analysis"
source: "https://can-ozkan.medium.com/learning-elf-the-foundation-of-linux-binary-analysis-c4f1f8df83e4"
author:
  - "[[Can Özkan]]"
published: 2025-06-24
created: 2026-07-29
description: "In the world of Unix-like operating systems, understanding the structure and behavior of executable files is essential for anyone who wants"
tags:
  - "clippings"
---
## 1\. Introduction

In the world of Unix-like operating systems, understanding the structure and behavior of executable files is essential for anyone who wants to understand systems programming, reverse engineering, or operating system internals. One of the most fundamental formats in this room is the **ELF (Executable and Linkable Format)** file. The ELF format is the standard binary format used for executables, object code, and shared libraries in most Unix-based systems, including Linux and BSD.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*XVeVTplvyji_ZdfbFOc8PQ.png)

An **ELF file** acts as a container that organizes various components of a program, including machine instructions, symbols, and data, in a way that both the operating system and the runtime linker/loader can understand. Whether you’re compiling a simple C program or running a complex piece of software like a web server, what ends up being executed on a Linux system is typically an ELF binary.

The significance of ELF goes beyond just being a file format. It’s a **bridge between high-level code and machine-level execution**. The format supports powerful features like dynamic linking, symbol resolution, and separate sections for code and data, which makes it flexible and efficient for different stages of software development, from compilation and linking to loading and debugging.

ELF is crucial because it has become the **de facto standard binary format** for Linux and many other Unix-like platforms. Its widespread adoption means that toolchains (like GCC and Clang), debuggers (such as GDB), and system utilities (like `readelf`, `ldd`, and `objdump`) are designed to work with ELF files. It is also at the heart of modern security features such as Address Space Layout Randomization (ASLR), Position-Independent Executables (PIE), and stack canaries, which rely on metadata embedded within the ELF structure.

To put ELF in context, comparing it with other executable formats used by different operating systems is helpful. On the other hand, the **PE (Portable Executable)** format serves a similar role on Windows. Like ELF, the PE format organizes code, data, and metadata in a structured way, supports dynamic linking (DLLs), and includes headers to instruct the loader on how to map the file into memory. While these formats share conceptual similarities, each one addresses the needs of its respective OS architecture, toolchains, and runtime behavior.

## 2\. ELF File Types

Every ELF file carries a descriptor in its header that identifies its **type,** which is a field named `e_type` that tells the operating system and loader how the file should be treated. Understanding these ELF types is crucial for learning how binaries are created, linked, loaded, and debugged in Unix-like environments.

## Executable (ET\_EXEC)

An **executable** ELF file (`ET_EXEC`) is the most recognisable form to users. It is the file you run when you type a command in the shell. These binaries are usually **statically or dynamically linked programs**, ready to launch by the loader. An `ET_EXEC` file contains complete program code, symbol tables, relocation entries (if not already resolved), and all metadata required for runtime execution. Once it’s mapped into memory, the OS jumps to its entry point (specified in the ELF header) to begin execution. Examples include compiled C applications like `/bin/ls` or `/usr/bin/vim` They may rely on shared libraries, but their ELF files are self-contained enough to be executed directly.

## Relocatable (ET\_REL)

**Relocatable** ELF files (`ET_REL`) typically appear during compilation before the linking stage. These are object files (commonly `.o` files) that contain **fragmented code or data**, which have not yet been merged into a complete program. Each such file includes relocation entries that mark addresses needing adjustment when combined with other object files. For instance, when compiling `main.c`, the compiler may generate `main.o`, which is ELF type `ET_REL`. These files can’t be executed by themselves; they need a linker to resolve inter-file references, merge sections, and produce an `ET_EXEC` or `ET_DYN` file.

## Shared Object (ET\_DYN)

The **shared object** or shared library format (`ET_DYN`) is the format for dynamically linked libraries, namely, files with `.so` extensions on Unix systems. These are **position-independent** and compiled so that they can be loaded at various base addresses at runtime. Shared objects are loaded either by programs at launch or even during execution via dynamic calls (e.g., `dlopen`). They may contain code and data to be shared across multiple binaries, promoting reuse and saving memory. A key use case is the C standard library (`libc.so`), loaded and used by virtually all dynamically linked Unix programs. The loader uses entries in the `.dynamic` section to relocate symbols, resolve dependencies, and link the library into the process’s address space.

## 3\. High-Level ELF Structure

The ELF file format is designed to serve multiple roles: it can act as a blueprint for runtime execution, a container for linkable code, and a record of metadata for debugging and analysis. ELF files follow a **modular structure to achieve this flexibility**, with different parts fulfilling different roles during the software lifecycle.

At a high level, an ELF file is divided into three primary components: the **ELF Header**, the **Program Header Table**, and the **Section Header Table**. Each plays a unique role, and understanding how they work together is crucial for analyzing ELF files, whether you’re building, executing, or simply reverse engineering them.

## ELF Header

The **ELF Header** is the first part of any ELF file and serves as a summary of the file’s layout and purpose. It contains essential metadata such as the file type (e.g., executable or shared object), the target architecture (like x86 or ARM), the entry point address (where execution begins), and offsets to other structures like the program and section headers.

The header begins with a **magic number;** the first four bytes must be `0x7f` followed by the characters `ELF`, which identifies the file as an ELF binary. It also specifies whether the file uses 32-bit or 64-bit addressing (`ELFCLASS32` or `ELFCLASS64`) and whether it’s little-endian or big-endian.

Other important fields include `e_phoff` (offset to the Program Header Table), `e_shoff` (offset to the Section Header Table), `e_entry` (program entry point), and `e_type` (the ELF file type). This header is essential for both the loader and tools like `readelf`, which rely on it to interpret the file correctly.

## Program Header Table

The **Program Header Table** is used **at runtime** by the OS loader. It describes how the file should be **mapped into memory** for execution. Each entry in the Table represents a **segment** that is a contiguous region of the binary that must be loaded into memory, such as code, data, or dynamic linking information.

Each segment has attributes like offset in the file, virtual address in memory, size, and permissions (read/write/execute). Common segment types include `PT_LOAD` (loadable segments), `PT_INTERP` (interpreter for dynamic linking), and `PT_DYNAMIC` (dynamic linking information).

This table is critical for execution: when you run an ELF executable, the kernel uses the Program Header Table to determine what parts of the file to load and where. It’s also where **runtime protections** like **NX** (non-executable memory) and **ASLR** (Address Space Layout Randomization) are enforced.

## Section Header Table

In contrast, the **Section Header Table** is designed **for linkers and debuggers**, not the runtime loader. It describes the **sections** of the file, which are logical divisions of code and data used during linking and debugging. Common sections include `.text` (executable code), `.data` (initialized data), `.bss` (uninitialized data), `.symtab` (symbol table), and `.strtab` (string table).

Each section has attributes such as its type (`SHT_PROGBITS`, `SHT_SYMTAB`), its offset in the file, and its alignment. Linkers use this table to resolve symbols and relocate code. Debuggers use it to read symbols and line information. However, once a program is compiled into an executable, the section headers are **not required for execution** and may even be stripped out using tools like `strip` to reduce binary size.

## Segments vs Sections

One of the most **commonly misunderstood** aspects of ELF is the difference between **segments** and **sections**. Although they may contain similar content, their purposes and audiences differ significantly.

- **Segments** (described by the Program Header Table) are for the **runtime environment**. They define what parts of the file are loaded into memory and with what permissions. Segments are typically larger and may encompass multiple sections.
- **Sections** (described by the Section Header Table) are for **link-time and debug-time** usage. They provide fine-grained details about the file’s contents, such as individual functions, variable symbols, and relocation entries.

Simply put**, segments are for execution, and sections are for development**. For example, the `.text` section (containing executable code) may be part of a `PT_LOAD` segment that the loader maps into memory with execute permissions. A `.debug_info` section used by a debugger has no segment and is never loaded into memory during normal execution.

## 4\. ELF Header

The **ELF Header** is the first structure found at the beginning of every ELF file. It gives tools and operating systems the essential information to correctly interpret the rest of the file. A file cannot be treated as an ELF binary without a valid ELF header. This header is usually only 64 bytes (for 32-bit files) or 64–128 bytes (for 64-bit files), but it contains vital information that influences how the entire file is processed.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*O-Ake-003E9NF8i0HiV4wg.png)

ELF Header File

## Magic Number (0x7f 'E' 'L' 'F')

The first four bytes of any ELF file must be the **magic number**: `0x7f`, followed by the ASCII characters `'E'`, `'L'`, and `'F'`. This sequence,`0x7f 45 4C 46` in hexadecimal, is used to uniquely identify the file as being in ELF format. It serves as a quick check for tools and loaders to validate the file type. If these bytes do not match, the operating system or a parsing tool will typically reject the file as invalid or unrecognized.

## Architecture and Endianness

Following the magic number, the ELF header specifies the **target architecture** through the `e_machine` field. This tells the system whether the binary was compiled for x86, x86\_64, ARM, RISC-V, or some other instruction set. It is crucial for compatibility, that is, trying to run an ARM ELF binary on an x86 system will result in an execution error.

The header also indicates the **endianness** of the binary, whether data in the file is stored in **little-endian** or **big-endian** byte order. This is represented by the `EI_DATA` field, where `1` indicates little-endian (`ELFDATA2LSB`) and `2` means big-endian (`ELFDATA2MSB`). Since x86 and x86\_64 architectures are little-endian, most Linux ELF binaries use little-endian encoding.

## Entry Point

The `e_entry` field in the ELF header specifies the **virtual address where execution starts**. For executable files, this address points to the program’s entry function, usually `_start`, which eventually calls `main()`. For shared objects, this field may point to initialization code that runs before control is transferred to the main application.

This value is critical during process startup, as the OS loader reads it to determine where to begin execution. The entry point must lie within a loadable segment, and altering it can change the program's behavior, which makes it a frequent target in binary exploitation and reverse engineering scenarios.

## Offsets to Program and Section Headers

The ELF header includes two important offset fields:

- `e_phoff`: This field indicates the offset (in bytes) from the start of the file to the **Program Header Table**. This table is used during execution to determine which parts of the file should be loaded into memory.
- `e_shoff`: This field provides the offset to the **Section Header Table**, which is used during linking and debugging. It tells tools like `readelf` or `objdump` where to find metadata about individual code and data sections.

These offsets enable the file to be parsed efficiently without relying on hardcoded assumptions about layout.

## ELF Class: 32-bit vs 64-bit

Another key field in the ELF header is `EI_CLASS`, which distinguishes between **32-bit (**`**ELFCLASS32**`**)** and **64-bit (**`**ELFCLASS64**`**)** ELF files. This classification affects how all other data structures in the file are interpreted. For instance, addresses and offsets are 32 bits wide in a 32-bit ELF file and 64 bits wide in a 64-bit file.

## Data Encoding: Little vs Big Endian

As I mentioned earlier, ELF files explicitly define their **byte order** using the `EI_DATA` field. This tells the system whether multi-byte integers in the file (such as addresses and sizes) should be interpreted in little-endian or big-endian format.

For example, an integer `0x12345678` would be stored as `78 56 34 12` in little-endian and `12 34 56 78` in big-endian. If the byte order is misinterpreted, addresses and sizes will appear corrupted, which can completely break execution or analysis.

## HexDump of an ELF Header

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*KllbYyBktHC97R9LsiGzZQ.png)

The screenshot above shows the raw 64-byte ELF header in hexadecimal. You can annotate the output to match:

- Bytes 0–3 → Magic number
- Byte 4 → Class (32/64-bit)
- Byte 5 → Endianness
- Byte 16 → e\_type
- Byte 24 → Entry point

## 5\. Program Header Table (for Runtime Execution)

The **Program Header Table** is a central component of any ELF file to be executed or dynamically loaded. While the Section Header Table serves primarily to linkers and debuggers, the Program Header Table mainly serves the **operating system’s loader**, stating how the binary should be **mapped into memory** and prepared for execution.

Each entry in this table describes a **segment,** a continuous region of the file that needs to be loaded into memory. The loader reads this table, copies relevant parts of the file into the process’s address space, and sets up permissions as needed. If the ELF file is a shared library or a position-independent executable (PIE), the segment information is also used to handle relocation and symbol resolution dynamically at runtime.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*vFXbh5dBaACIG-PePnAG9g.png)

## Segment Types: PT\_LOAD, PT\_INTERP, PT\_DYNAMIC, PT\_NOTE, etc.

Every segment described by the Program Header Table has a type, which defines its role in the execution of the program. The most common types include:

- `**PT_LOAD**`: This type indicates that the segment should be **loaded into memory**. These segments form the core of the executable, including things like the `.text` (code) and `.data` (initialized data) sections. The loader uses these entries to determine what parts of the file to map into the process’s address space.
- `**PT_INTERP**`: This segment specifies the **path to the dynamic linker/loader**, such as `/lib64/ld-linux-x86-64.so.2`. When present, it tells the kernel that this binary is dynamically linked and needs to be handled by the interpreter before execution begins.
- `**PT_DYNAMIC**`: This segment contains information needed for **dynamic linking**, including the locations of symbol tables, relocation entries, and dependencies on shared libraries. It enables the dynamic linker to resolve external symbols at runtime.
- `**PT_NOTE**`: This segment contains auxiliary information such as build IDs, OS-specific metadata, or process notes in core dumps. These entries aren’t required for execution but can be useful for diagnostics or debugging purposes.
- `**PT_TLS**`, `**PT_GNU_RELRO**`, and other specialized types: These are used for advanced features like **Thread-Local Storage**, **read-only memory enforcement**, or **exception handling frames**.

Each segment entry also includes fields such as file offset, virtual memory address, size in file, size in memory, and alignment, which allows precise control over how the file maps to the runtime environment.

## Memory Layout: Mapping Segments into Memory

When an ELF executable is launched, the kernel reads the Program Header Table and uses it to **map segments into virtual memory** using mechanisms like `mmap()`. Each `PT_LOAD` segment maps a region of the ELF file into the process’s address space, starting at a specified virtual address and extending to a defined length.

This mapping forms the **memory image of the program**, including code, initialized data, and even zero-initialized regions like `.bss`. The layout created by the Program Header Table enables the program to run correctly by placing code and data exactly where the compiler and linker expect them to be.

Unlike sections, which are abstract and exist mainly during compilation/linking, **segments are real memory regions**. They must be contiguous, aligned, and may span multiple sections. This is why multiple ELF sections can live within a single segment.

## Permissions: Read, Write, Execute

Each `PT_LOAD` segment also specifies **memory permissions**, indicating whether the region should be readable (`R`), writable (`W`), or executable (`E`). These permissions are enforced by the OS’s memory management unit (MMU) and are critical for both **functionality and security**.

- The **code segment** (often containing `.text`) is marked `R-X` readable and executable, but not writable.
- The **data segment** (holding `.data` and `.bss`) is typically `RW-`.
- Some systems include **read-only data** (`.rodata`) in a separate `R--` segment.

These permission flags also tie into modern binary protections such as **W^X** (Write XOR Execute), which prevents regions from being writable and executable and eventually mitigates code injection attacks.

## Role in Dynamic Linking and Execution

When an ELF binary is dynamically linked, the Program Header Table plays a critical role in **handing off control to the dynamic linker**. The presence of a `PT_INTERP` segment tells the kernel to **load the specified interpreter** (usually `ld.so`) instead of executing the binary directly.

The kernel loads the interpreter as another ELF binary, passes control to it, and the interpreter then uses the `PT_DYNAMIC` segment to find necessary symbol tables, relocation entries, and library dependencies. From there, it resolves all dynamic symbols, patches up memory as needed, and finally transfers control to the program’s `e_entry` address.

The data in the Program Header Table manages this cooperation between the ELF binary, kernel, and dynamic linker. Without it, dynamic execution and linking would not be possible.

In summary of this section, the **Program Header Table is the execution roadmap** for ELF binaries. It determines what memory regions to load, what permissions to enforce, how to find the dynamic linker, and how to prepare the process for execution.

## 6\. Section Header Table (for Linking and Debugging)

While the **Program Header Table** is vital for execution, the **Section Header Table** serves a very different purpose. It is designed for tools involved in **compilation, linking, and debugging,** not for the operating system or runtime loader. The Section Header Table provides a complete index of the various **sections** in an ELF file, each of which contains a specific kind of data: code, variables, symbols, relocation information, debug metadata, and more.

Each section has a name, type, offset in the file, size, flags (e.g., writable or executable), and alignment constraints. The section header table gives linkers and debuggers the information they need to stitch together object files, resolve symbols, apply relocations, and produce working executables.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*amb3JR2mgC-psmwP2JbRtg.png)

## Common Section Types

ELF sections are logically separated regions that contain different types of content used in the binary lifecycle. Here are some of the most commonly encountered sections:

- `**.text**`: This section includes **executable machine code**. It is typically marked as read-only and executable (`R E`). It's the core of the program's functionality.
- `**.data**`: This holds **initialized global and static variables**. It is usually marked as writable and readable (`RW`).
- `**.bss**`: This section contains **uninitialized global and static variables**. Since its contents are all zeros at startup, it doesn't occupy space in the file, only in memory.
- `**.rodata**`: Stores **read-only data**, such as constant strings or lookup tables. It is marked `R--`.
- `**.symtab**`: Contains a **symbol table**, which lists all global and local functions and variables in the file. This is used primarily during linking.
- `**.strtab**`: The **string table** that holds the names for all the symbols in `.symtab`. Symbol names are not stored directly in the symbol table but as indices in this section.
- `**.rel**` **/** `**.rela**`: These sections store **relocation entries** used during linking to patch addresses that depend on other symbols.
- `**.debug_***`: A family of sections like `.debug_info`, `.debug_line`, etc., used for **debugging information** (DWARF format). These are not required for execution and can be stripped from release binaries.
- `**.got**` **(Global Offset Table)**: A section used in **dynamic linking**. It holds addresses of global variables and functions that are resolved at runtime. The dynamic linker fills this table during program startup. It’s central to supporting **position-independent code (PIC)**.
- `**.plt**` **(Procedure Linkage Table)**: Contains **stubs for calling external functions**. When the program first calls an external function (like `printf`), control jumps to an entry in the PLT, which uses the GOT to resolve the actual function address. After the first call, the GOT is updated so future calls go directly to the resolved function.
- `**.plt.got**` **or** `**.got.plt**`: An optional, architecture-dependent hybrid section used to assist lazy binding by holding jump targets used by PLT entries. It facilitates dynamic linking and optimizations.

## How Linkers Use Sections

During the linking process, tools like `ld` or `gold` read the section header tables of object files (`.o`) and **merge** corresponding sections across files. For example, all `.text` sections are combined into one executable code segment, all `.data` sections are merged into a writable data segment, and so on.

The linker also uses the `.symtab` and `.rel` sections to resolve symbol references and apply relocations. If a function is declared in one object file and used in another, the linker uses symbol and relocation information to adjust the final addresses in the merged binary.

Once linking is complete, many of these sections become unnecessary for execution. That’s why production binaries often use the `strip` tool to remove sections like `.symtab`, `.strtab`, and `.debug_*` to reduce file size and make reverse engineering harder.

## 7\. Symbols and Relocations

Symbols and relocations are core concepts in the ELF format that support modularity, reuse, and dynamic behavior in compiled programs. Understanding how symbols and relocations work is crucial when compiling multiple source files, linking against shared libraries, or analyzing a binary for reverse engineering.

At a high level, **symbols** represent named entities, such as functions, global variables, constants, and more, while **relocation entries** indicate places in the binary where references to these symbols need to be adjusted during linking or loading.

## Static vs Dynamic Symbols

In ELF binaries, symbols fall into two broad categories: **static** and **dynamic**.

- **Static symbols** are stored in the `.symtab` section, typically alongside the `.strtab` (string table). These symbols include **all named entities**, including local (file-scoped) and global symbols, and are mostly used during **static linking**. For instance, a compiler will place all defined and undefined symbols from a `.c` file into the object file's `.symtab`.
- **Dynamic symbols** are stored in the `.dynsym` section, paired with `.dynstr` for string names. These include only **global symbols that need to be exposed for dynamic linking,** either to resolve references in this binary or for other binaries to import. They are used by the dynamic linker at runtime to resolve function calls and shared variables from external libraries.

In stripped binaries, the `.symtab` section is usually removed, leaving only `.dynsym,`which still contains necessary information for dynamic linking, but hides internal details like local variable names or helper functions.

## Relocation Entries: R\_X86\_64\_PC32, etc.

When a compiler or assembler generates references to symbols whose final addresses aren’t yet known (such as an external function), it places **placeholders** in the binary and adds a **relocation entry**. These entries are used later by the linker or dynamic loader to “patch” the binary with the correct addresses.

Each relocation has a **type that** describes how to compute the final address or value. Common relocation types on the x86–64 architecture include:

- `**R_X86_64_PC32**`: A 32-bit **PC-relative** relocation, often used for function calls or jumps. It encodes the distance between the current instruction and the target.
- `**R_X86_64_32**` / `**R_X86_64_64**`: Absolute relocations for storing full 32-bit or 64-bit addresses.
- `**R_X86_64_GLOB_DAT**`: Used in the **GOT** for global variables.
- `**R_X86_64_JUMP_SLOT**`: Used in the **PLT** for external function calls.
- `**R_X86_64_RELATIVE**`: Indicates that a value is relative to the base address of the loaded object.

Relocation entries are stored in `.rel.text`, `.rela.text`, `.rel.plt`, etc., depending on which section they apply to. The suffix `.rela` indicates that the relocation includes an added value, while `.rel` implies the addend is stored elsewhere.

## How Relocation Is Performed During Linking and Loading

Relocation can happen at **two stages**: **link time** and **load time**.

1. **Link-Time Relocation (Static Linking)**:  
	When you compile and link a program statically, the linker uses the `.symtab` and relocation sections to:
- Resolve references between object files
- Compute final symbol addresses
- Patch all relocation entries so that no unresolved symbols remain

Once done, the relocation sections can be discarded, as all addresses are fixed.

1. **Load-Time Relocation (Dynamic Linking)**:  
	Some symbols remain unresolved for dynamically linked binaries (PIE or shared objects) until the program is loaded into memory. The dynamic linker (`ld.so`) uses the `.dynsym` and `.rela.plt` / `.rela.dyn` sections to:
- Find unresolved references
- Lookup real addresses in shared libraries
- Patch the process memory at runtime

This process enables memory savings and modularity but adds a small runtime cost.

## Global Offset Table (GOT) and Procedure Linkage Table (PLT)

Two important structures facilitate **dynamic symbol resolution** in ELF binaries: the **GOT** and the **PLT**.

- **GOT**:  
	The GOT is an array of pointers that stores the resolved addresses of global symbols (functions and variables). Initially, entries in the GOT may point to stub code or placeholders. As the dynamic linker resolves symbols, the GOT is updated to contain the actual runtime addresses. This indirection is especially useful in **position-independent code (PIC)**, where absolute addresses can’t be hardcoded.
- **PLT**:  
	The PLT is a mechanism used to call **external functions**. When a function like `printf()` is first called:
1. Control jumps to a PLT stub
2. The stub calls into the dynamic linker via the GOT
3. The real address of `printf()` is resolved and written into the GOT
4. Future calls to `printf()` go directly via the updated GOT

This mechanism is known as **lazy binding,** in whichsymbols are only resolved when first used, improving startup performance.

PLT and GOT sections are architecture-specific and typically appear in the ELF binary as `.plt`, `.got`, `.got.plt`, and associated relocation sections.

## 8\. Dynamic Linking Internals

Dynamic linking allows executables to depend on external libraries that are not bundled directly into the binary. This provides important advantages: **smaller binary size**, **shared memory usage**, **modularity**, and the ability to **update libraries without recompiling dependent applications**. The key component behind this mechanism is the **dynamic linker**, which resolves and connects external symbols to their definitions at runtime.

## The Role of the Dynamic Linker (ld-linux.so)

When you execute a dynamically linked ELF binary, the kernel does **not transfer control directly to the entry point** specified in the ELF header. Instead, it checks for the presence of a `PT_INTERP` segment in the Program Header Table. This segment specifies the path to the **dynamic linker**, typically something like:

```cs
/lib64/ld-linux-x86-64.so.2
```

Instead of executing the binary itself, the kernel loads this interpreter and passes it control, along with a memory-mapped binary version. From here, the dynamic linker performs several critical tasks:

- **Parses the dynamic section** (from the `PT_DYNAMIC` segment) to locate required libraries, relocation entries, symbol tables, and string tables
- **Loads required shared libraries** (e.g., `libc.so.6`, `libm.so.6`)
- **Resolves symbol references** using the **.dynsym** and **.rela.dyn /.rela.plt** sections
- **Patches the GOT** so that future references go directly to the correct address
- **Transfers control** to the program’s real entry point (`_start`)

This entire process happens transparently to the user and is typically fast, although lazy binding (used with the PLT) defers some symbol resolutions until the symbols are actually called.

## How Shared Libraries Are Resolved

Shared libraries are resolved through a **search process** that happens during dynamic linking. When an ELF binary declares a dependency on a shared object (e.g., `libssl.so.3`), the dynamic linker looks for it in a set of **predefined paths** in the following order:

1. `**DT_RUNPATH**` **or** `**DT_RPATH**` (if present in the binary)
2. **Environment variable** `**LD_LIBRARY_PATH**`
3. **Default system paths** (e.g., `/lib`, `/usr/lib`, `/lib64`, `/usr/lib64`)
4. **Cache file** `**/etc/ld.so.cache**` generated by `ldconfig`

One can inspect what libraries a binary depends on using the following.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*1zLsyfZ7pGCPcusl111yBg.png)

## 9\. ELF and Security

**Binary security** has become essential in protecting applications from memory corruption attacks like buffer overflows, use-after-free, and return-oriented programming (ROP). Modern ELF binaries are often compiled and linked with several **security hardening features**, which can be detected directly from the ELF headers.

## Get Can Özkan’s stories in your inbox

Join Medium for free to get updates from this writer.

These protections are implemented by the compiler and linker and enforced by the kernel and dynamic linker at runtime. Together, they form multiple layers of defense that significantly raise the bar for successful exploitation.

## Stack Canaries

**Stack canaries** are a defense against **stack-based buffer overflows**, where an attacker attempts to overwrite a function’s return address. A **canary value,** a small, random integer, is placed between local variables and the return address on the stack. Before a function returns, it checks whether the canary is intact. If it’s been overwritten, the program terminates.

While stack canaries aren’t directly indicated in the ELF header, their presence usually implies the binary was compiled with `-fstack-protector` or `-fstack-protector-strong`. You can sometimes spot canary-related symbols such as `__stack_chk_fail` using tools like `nm` or `readelf -s`.

## RELRO (Relocation Read-Only)

**RELRO** stands for **Relocation Read-Only**, a feature that makes specific ELF segments (like the GOT) **read-only after relocations are applied**. This helps prevent attackers from overwriting GOT entries during exploitation.

There are two RELRO levels:

- **Partial RELRO**: Enables some memory protection but leaves GOT writable.
- **Full RELRO**: Makes the GOT read-only, requiring dynamic symbols to be fully resolved at startup.

In the ELF header, RELRO is visible as a `**PT_GNU_RELRO**` segment in the Program Header Table. Additionally, the dynamic section may include a `BIND_NOW` flag for full RELRO, indicating that lazy binding should be disabled.

## NX (Non-Executable Stack)

The **NX bit** (also known as **DEP**, Data Execution Prevention) ensures that the stack region of memory is **not executable**. This mitigates classic shellcode injection attacks that rely on executing code from the stack.

In ELF binaries, this is typically indicated by the presence of the `**GNU_STACK**` program header. If the flags on this header are `RW`, the stack is **non-executable**. If it includes the `E` (execute) flag, then the stack is executable, which is considered insecure and outdated.

## PIE (Position-Independent Executable)

A **Position-Independent Executable (PIE)** is a binary compiled to be **loaded at a random memory address**, similar to shared libraries. This is a requirement for effective **Address Space Layout Randomization (ASLR)**, which we’ll cover next.

You can detect a PIE by checking the ELF type:

- **PIE binary**: ELF type is `DYN` (shared object)
- **Non-PIE binary**: ELF type is `EXEC` (executable)

## ASLR (Address Space Layout Randomization)

**ASLR** is a runtime memory protection that randomizes the base addresses of various memory regions (stack, heap, libraries, etc.) each time a program is executed. It makes it significantly harder for an attacker to predict where to jump in memory.

ASLR is **enabled at the OS level**, but **requires the binary to be compiled as a PIE** to affect code segments. If a binary is not position-independent, its text segment is loaded at a fixed address, which undermines the purpose of ASLR for that region.

![](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*zY9vnhMklGJ_gFJsC9N5aQ.png)

checksec tool in action

## 12\. ELF in Reverse Engineering

Reverse engineering is the process of deconstructing a compiled binary to understand how it works, identify security vulnerabilities, recover lost source code logic, or analyze potentially malicious behavior.

## Methodology in Reverse Engineering

The process of reverse engineering a binary generally follows a structured methodology, which can be divided into **static** and **dynamic analysis**.

- **Static analysis** involves examining the binary **without running it**. You inspect the ELF headers, disassemble the code, analyze control flow, look at symbols (if any), and try to reconstruct high-level behavior from low-level instructions.
- **Dynamic analysis** involves executing the binary in a **controlled environment** (like a VM or sandbox) and observing its behavior using debuggers, syscall tracers, or instrumentation tools.

Both approaches complement each other. Static analysis is safer and provides a foundational understanding, but dynamic analysis reveals runtime behavior that can be obscured or obfuscated in static code.

## ELF’s Role in Static and Dynamic Analysis

The ELF format plays a critical role in both phases of reverse engineering:

- In **static analysis**, the ELF file gives you the **map of the binary**. The Section Header Table tells you where the `.text` (code), `.data`, `.bss`, and `.rodata` sections are located. The Symbol Table (if present) lists function names and global variables. The Dynamic Section reveals shared library dependencies and relocation entries.
- The **Program Header Table** (used at runtime) helps you understand how segments are mapped into memory and how permissions are enforced (read, write, execute). This is vital when reconstructing memory layouts during reverse engineering.

During **dynamic analysis**, understanding the ELF structure lets you trace how the operating system loads the binary, how the PLT and GOT are used for dynamic linking, and where you can set breakpoints or observe function resolution.

## Symbol Recovery

Symbols are names of functions, variables, and other objects in the binary. In reverse engineering, symbols help you quickly identify **entry points** and **API usage**. If the binary is **unstripped**, you can easily extract symbol names using tools like `nm` or `readelf -s`. This makes analysis straightforward, since you can work with meaningful function names like `main`, `printf`, or `validate_license`.

However, many production binaries are **stripped**, meaning that symbol names are removed to reduce size and hinder analysis. In this case, symbol recovery becomes a manual and skill-based task.

Symbol recovery techniques include:

- **Disassembly pattern recognition**: Tools like Ghidra and IDA Pro can recognize standard function prologues/epilogues and infer function boundaries.
- **Function signature matching**: Tools like FLIRT in IDA Pro or Ghidra’s function ID can match known patterns (like libc functions) and rename them accordingly.
- **PLT and GOT analysis**: Even stripped binaries must expose **dynamic symbols** (in `.dynsym`) for functions like `printf`, `malloc`, or `execve`. By analyzing the PLT, you can recover the names of imported functions.
- **Debug information leaks**: Occasionally, binaries are stripped but still retain `.debug` or `.comment` sections that leak useful information, like file paths or compiler flags.

## Use in Binary Patching

Binary patching is the process of modifying a compiled binary to change its behavior. This may include:

- Removing licensing or integrity checks
- Redirecting function calls
- Injecting new behavior
- Fixing bugs in closed-source binaries

The ELF format allows precise patching by revealing where code and data reside. For example:

- You can find a function in `.text` using disassembly tools, then patch its instructions using a hex editor or a tool like `radare2`.
- The `.plt` and `.got` sections can be edited to **reroute function calls** to custom code.
- You can add **custom sections** (like `.mycode`) and redirect control flow to them by changing addresses or inserting jump instructions.
- Tools like `patchelf` let you change the **interpreter**, **rpath**, or linked libraries, which is useful for repurposing or analyzing closed-source binaries.

## 13\. Tools for ELF Binary Analysis and Reverse Engineering

Below, I compiled a comprehensive tool list for analysing and reverse engineering ELF binaries.

## Structure Inspection Tools

These tools help you explore the internal structure of ELF binaries (headers, sections, segments, symbols, etc.).

- `readelf` – Standard tool to inspect ELF headers, sections, and dynamic linking info.
- `objdump` – Disassembler and ELF parser with rich detail.
- `file` – Quick summary of ELF class, architecture, linking type, etc.
- `nm` – Lists symbols from object files.
- `size` – Shows size of `.text`, `.data`, `.bss`, and total binary size.
- `strings` – Extracts printable ASCII and Unicode strings from binaries.
- `hexdump` / `xxd` – Byte-level inspection of binaries.
- `elfdump` – Solaris/BSD equivalent to `readelf` (also available on Linux).
- `eu-readelf`, `eu-objdump` – From the `elfutils` package; faster, modern alternatives.

## Disassembly and Decompilation

These tools provide disassembled or decompiled views of ELF binaries.

- **Ghidra** — Free, powerful reverse engineering suite with GUI and decompiler.
- **IDA Pro** — Commercial disassembler and decompiler, industry standard.
- **Radare2** — Open-source command-line reverse engineering toolkit.
- **Cutter** — GUI frontend for Radare2 (good for beginners).
- **Binary Ninja** — Commercial, scriptable reverse engineering tool (lite & pro versions).
- `objdump -d` – Disassemble with standard tools.
- `ndisasm`, `udis86` – Lightweight disassemblers.

## Debugging and Dynamic Analysis

These tools monitor or control ELF binaries during execution.

- `gdb` – GNU debugger for source-level and assembly debugging.
- `pwndbg` – GDB plugin focused on exploitation/debugging.
- `gef` – Another GDB enhancement framework.
- `strace` – Traces system calls made by the binary.
- `ltrace` – Traces library calls and dynamic symbols.
- `valgrind` – Memory leak checker and dynamic analyzer.
- `perf` – Performance analysis and profiling.
- `gcore` – Dumps a process’s memory as a core file for offline analysis.
- `ptrace` – Linux API used by debuggers (also abused by anti-debugging code).

## Binary Modification & Patching

Modify or rewrite parts of ELF binaries or their metadata.

- `patchelf` – Change interpreter, rpath, SONAME, and more.
- `chrpath` – Modify or delete rpath/runpath fields.
- `strip` / `objcopy` – Remove symbols, extract sections, clone or transform ELF content.
- `hexedit`, `bless`, `wxHexEditor` – Hex editors for raw binary patching.
- **Radare2** — Also supports patching instructions and data.
- **Binja / Ghidra / IDA** — Provide built-in patching in GUI.

## Symbol and Relocation Analysis

Useful for understanding how functions and variables are resolved.

- `readelf -s` – List symbol tables (`.symtab`, `.dynsym`).
- `readelf -r` – Show relocation entries.
- `ldd` – List shared library dependencies.
- `objdump -R` – Show dynamic relocations.
- `dlopen`, `dlsym` (via C code) – Dynamically load and inspect shared objects.

## Security Analysis

Check the binary for security hardening features like RELRO, NX, PIE, etc.

- **checksec** — Summary of all major ELF security features.
- `readelf -l` – Shows `PT_GNU_RELRO`, `PT_GNU_STACK`.
- `paxctl`, `execstack` – Inspect/set executable stack permissions.
- `hardening-check` – Script for checking compiler hardening options.

## Scriptable Libraries and Frameworks

Automate ELF inspection and reverse engineering workflows.

- `pyelftools` – Python library for parsing ELF files (very useful!).
- `lief` – Library for Instrumenting Executable Formats (C++/Python).
- `angr` – Binary analysis framework focused on symbolic execution (Python).
- `capstone` – Multi-architecture disassembly engine.
- `unicorn` – CPU emulator for fuzzing/sandboxing.

## Linux-Specific / Embedded / Forensics

Helpful when working on low-level, embedded, or forensic reverse engineering.

- `binwalk` – Great for firmware and ELF image extraction.
- `firmwalker`, `firmadyne` – Firmware analysis tools.
- `qemu-user` – Emulates ELF binaries for foreign architectures.
- `gdbserver` – Debug binaries on remote or embedded targets.
- `LD_DEBUG=all` – Built-in dynamic linker debug tracing.
- `/proc/<pid>` – Live introspection of running ELF binaries.

## 14\. Challenges in Reverse Engineering of ELF Binaries

Reverse engineering ELF binaries presents many fascinating opportunities; however, they also come with several **real-world challenges** that can make analysis time-consuming or difficult, especially for beginners. Below are the key challenges typically encountered when reverse engineering ELF binaries on Linux systems:

## Stripped Binaries (No Symbols)

Many production binaries are **stripped**, meaning all non-essential symbols (function and variable names) and debug information have been removed. Without these:

- Functions appear as anonymous memory addresses.
- Data structures must be reconstructed manually.
- It becomes harder to distinguish between internal logic and external API calls.

## Position-Independent Executables (PIE)

Modern binaries are often compiled as **PIE**, which means they can be loaded at **random memory addresses** to support **ASLR** (Address Space Layout Randomization).

- Code and data addresses change with every execution.
- Makes setting static breakpoints or analyzing memory regions more complex.

## Dynamic Linking and Lazy Binding

ELF binaries use **dynamic linking**, and functions imported from shared libraries are often resolved lazily via the **PLT** and **GOT**.

- Calls to functions like `printf` or `execve` may first go through PLT stubs.
- Actual function addresses are only resolved during execution.

**Mitigation**: Understand PLT/GOT mechanics and trace dynamic resolution with `ltrace`, `gdb`, or `readelf`.

## Packed or Obfuscated Binaries

Malware and DRM-protected applications often use **packing, encryption, or obfuscation** to hide the real code.

- You’ll see only a small stub of instructions at the entry point.
- Actual logic is unpacked dynamically into memory at runtime.
- Code flow may be heavily obfuscated or use anti-debugging tricks.

**Mitigation**: Use dynamic tracing tools like `gdb`, `strace`, or QEMU to dump memory after unpacking. Familiarity with unpacking techniques is important.

## Custom Loaders or Embedded Interpreters

Some ELF binaries use **custom interpreters** or embedded scripting engines (e.g., Lua, Python, Java bytecode) instead of conventional compiled code.

- The ELF file might just bootstrap the interpreter.
- Actual logic may reside in encrypted or external data blobs.

**Mitigation**: Analyze the behavior of the interpreter and extract or trace the loaded scripts or bytecode.

## Anti-Debugging and Anti-Reversing Techniques

Advanced binaries may include checks for:

- Running under a debugger (e.g., using `ptrace` detection)
- Modifications to memory layout or stack state
- Timing-based detection to detect analysis delays

**Mitigation**: Patch anti-debugging checks, use custom gdb plugins, or virtual machines designed for analysis.

## Lack of High-Level Context (No Source Code Access)

In many cases, ELF binaries are compiled from C/C++ without source code access:

- You don’t know original data structures, function purposes, or code logic.
- Code is flattened: loops, conditionals, and abstractions are turned into basic assembly.

**Mitigation**: Use decompilers like Ghidra or IDA Pro to recover high-level C-like representations, but expect inaccuracies.

## Dependency on Specific Kernel Features or Devices

Some ELF binaries interact with kernel modules, device drivers, or special hardware interfaces (e.g., `/dev`, `ioctl`, `/proc`).

- May not behave correctly in a sandbox or VM.
- Analysis may miss behavior dependent on specific runtime conditions.

**Mitigation**: Reconstruct the environment or emulate system interfaces with tools like QEMU or kernel tracing.

## ELF Variants and Architecture Differences

Not all ELF files are for x86\_64. You may encounter:

- **ARM or RISC-V ELF files** on IoT or embedded systems.
- **MIPS or PowerPC** binaries in routers or industrial systems.
- Differences in relocation types, calling conventions, and toolchains.

**Mitigation**: Use cross-platform disassemblers (Ghidra, Binary Ninja), and install architecture-specific toolchains and `qemu-user`.

Thanks for reading,

Can