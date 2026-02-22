## Authors
- Andrey Eliseev ([@aelsi2](https://github.com/aelsi2), a.eliseev2@g.nsu.ru) — core backend, no-cocas target, rust
- Matvey Zenin ([@proletcultist](https://github.com/proletcultist), m.zenin1@g.nsu.ru) — core backend, cocas target, cdm-rt
- Alexander Volk ([@sxrose](https://github.com/sxrose), a.volk@g.nsu.ru) — core backend, optimization, CI/CD
- Stepan Kuchenkov ([@netscapenav](https://github.com/netscapenav), s.kuchenkov@g.nsu.ru) — cocas asm streamer, cdm-rt builtins

## Goals and limitations
### Key functional requirements
- Compilers for C and Rust programming languages
- Targetting the CDM-16 processor, an unhosted platform
- Ability of both compilers to produce LLVM bitcode files
- Ability of the C compiler to produce Cocas object files

### Non-functional requirements
- Ubuntu and MacOS support
- Support for C's freestanding environment
- Support for Rust's `core` crate

### Architectural goals
- The compilers must use a modular architecture to reuse as much code as possible and reduce maintenance costs.
- The C compiler (**BUT NOT RUST**) must be able to generate assembly and object files that can be assembled and linked by Cocas.
- There must be a standard library with an implmentation of the C freestanding environment.
- There must be a library that implements the functions the compiler uses to replace operations not natively supported by the platform, such as integer multiplication and division.
- Users of the compilers must have a way to access the hardware features of CDM-16, like interrupts, by calling cdm-specific builtin functions.
- The compilers need to be able to strip out as much unused code as possible because of the tight memory constraints of CDM-16 (only 64K).
- An automated CI/CD system is required to build and test the compiler for both operating systems and publish distribution artifacts.

### Additional goals
- Any additional tools should be written in Python, because it's used in the existing SDK. They could also be written in C++ or Rust, if they are closely tied to the C and Rust compilers respectively.
- The distribution artifacts for each compiler should ideally be a single archive and require no setup, other than extraction. This is so that the compilers are easily accessible to students, the intended user base.
- Compiler source code must be well-structured and easy to understand for students, who will likely maintain it in the future.

## Goals analysis

### Modular architecture

A common aproach to compiler architecture is [three-phase design](https://aosabook.org/en/v1/llvm.html). Its three major components are:
- Frontend, compiling source language to an intermidiate representation
- Middle-end optimizer, applying target and language independent optimizations
- Backend, translating optimized intermidiate representation to machine code

Implementing these components as weakly coupled modules would allow both C and Rust compilers to share middle-end and backend:

There are three options for implementing such a modular architecture:
- Writing the entire system from scratch
- Adding a CDM-16 backend to GCC
- Adding a CDM-16 backend to LLVM

The first option isn't feasible, because developing the entire three-phase architecture requires a massive amount of time, effort and qualification that we don't have.

The last option, working with LLVM, is much more viable compared to working with GCC:
- Rustc, the Rust compiler, is built on top of LLVM; there is an alternative [GCC backend for Rustc](https://github.com/rust-lang/rust/tree/main/compiler/rustc_codegen_gcc), and even an alternative [Rust compiler using GCC](https://github.com/Rust-GCC/gccrs), but both of these are still in development.
- LLVM is generally considered more modular and easier to write a backend for.
- There already is a fork of LLVM with a CDM-16 backend, but it is in a very rough state, needing a refactor and missing a lot of features.

Considering all this, we decided to take the exiting CDM-16 LLVM backend and work on it, adding the missing features required by the compilers. Both compilers (Clang and Rustc) use this backend. The LLVM fork already has CDM-16 support in Clang, but Rustc has never been worked on to bring in CDM-16 support, so it needs some modifications to integrate it with the backend.

### Assembly and object files

The existing LLVM backend already has a Cocas assembly writer, but it needs some work, because the generated code is often invalid. 

Object file generation, however, is not supported in the existing backend. There are two ways it could be handled:
- Have the C compiler generate Cocas assembly files, and invoke Cocas to assemble them into an object files.
- Implement the Cocas object format in LLVM and write objects directly.

The first option allows us to have no external dependencies, but it requires a lot of effort to re-implement a large part of Cocas, including the assembler, the object writer and the linker.
The second option makes it possible to use the existing toolchain, but ties our compiler to Cocas as an external dependency. Writing machine code as a text file first, and having Cocas read it back to produce an object file is also not ideal for performance, especially since Cocas is written in Python.

It should also be stated that the object and assembly formats used in Cocas are quite limited, and do not support all features our compilers may use, like weak symbols and label assignment.

Thus we decided to take a compromise. Our backend is going to have two variants: 
- One that retains compatibility with Cocas and uses it to generate and link objects.
- One that compiles to object files directly, but uses a different format for object and assembly files (ELF and GNU assembly syntax) used by most other LLVM backends.

Adding ELF support to the backend is much easier than implementing the Cocas format, and makes it possible to use the compiler without Cocas, bypassing its limited feature set and the performance hit from writing an reading back a text file. 

There also needs to be a way to link the generated ELF files. ELF support could be added to Cocas, but it defeats the point of not having external dependencies. So we decided to extend LLD, the LLVM linker, which already has support for ELF files, but not CDM-specific features. One possible issue is that some users may want to link a Cocas object file together with an ELF file. This means that we should ideally have a tool to convert Cocas objects to ELF objects (the other way around is less viable because Cocas objects are more limited).

### Standard library

[The C23 standard (ISO/IEC 9899:2024)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf#page=22) requires conforming freestanding implmentations to fully support `<float.h>`, `<iso646.h>`, `<limits.h>`, `<stdalign.h>`, `<stdarg.h>`, `<stdbit.h>`, `<stdbool.h>`, `<stddef.h>` and `<stdint.h>` headers. These headers do not declare any functions, so we can use the existing implementations, except `<stdint.h>`, which needs the integer types to be properly defined for CDM-16.

The standard also requires a subset of `<string.h>` and `memalignment` from `<stdlib.h>` to be available. This means that we need to implement a runtime library with these functions.

We could:
- Use the libc implementation from LLVM.
- Use some other libc implementation.
- Write our own minimal libc.

A full libc implementation is overkill for our platform because the CPU is quite slow (simulated in logisim with frequencies of up to 10KHz), there is very little RAM, and there is no OS support (yet). We can't use LLVM's libc because it uses C++, which we do not support. Any other libc implementation would need to be supported in the Cocas target and integrated with our build system, which may be problematic. 

The MOS LLVM fork, which is quite similar to the CDM fork, has its own [libc implmentation](https://github.com/llvm-mos/llvm-mos-sdk/tree/6d9998192969293345f0c1d5db67938abe61af92/mos-platform/common/c).

This is why we decided to write our own minimal libc implementation in CDM-16 assembly with only the required functions. 

### Compiler-generated builtins

CDM-16 has no hardware multiplication and division. The standard approach to handling this in LLVM backends is generating a call to a library function, such as `__mulhi3` (16-bit multiplication). It is also possible to make the backend generate the software algorithms in-line, but this would require much more effort.

These functions could be:
- Made a part of the builtin LLVM library, `compiler-rt`.
- Put into a separate library.

Official targets like AVR put their builtins into this library. Putting our builtins in `compiler-rt` is problematic because of the need to support the Cocas target that requires special build logic.

The MOS fork has a separate [library for this](https://github.com/llvm-mos/llvm-mos-sdk/tree/6d9998192969293345f0c1d5db67938abe61af92/mos-platform/common/crt).

This is why we decided to make a separate library for builtins.

### CDM-specific builtins

Users need to have access to hardware features of CDM-16 in high-level code. They need to be able to:
- disable interrupts (and get previous state),
- restore interrupts (from state),
- enable interrupts,
- wait for an interrupt,
- trigger software interrupt,
- reset processor to interrupt vector,
- halt processor.

Most of these directly map to a hardware instruction.

There are two ways these functions can be implemented in the compilers:
- As regular functions in a library written in assembly.
- As intrinsics in LLVM that will expand into appropriate machine instructions.

The second option excludes the overhead from function calls, so we chose it.

### Unused code stripping

Clang also has flags that make it put each each function and global variable into a separate section. Rustc can also split big sections into multiple smaller ones. Unused sections can then be at link time. This is supported by both Cocas and LLD.

This may still not be enough to fit the tight memory constrains.

In this case link time optimization can be enabled in both Clang and Rustc. It replaces object files with binary LLVM IR files. They are compiled into machine code as a whole by the linker. This is obviously impossible with Cocas as the linker.

### CI/CD

There two ways we could set up an automated build system for our compilers:
- Use our own build server with a CI/CD system, like Jenkins.
- Use GitHub Actions.

Although the first approach gives us a wide range of customization options, it requires a server, which we may need to rent, and also need additional configuration to integrate with GitHub.

GitHub Actions gives us both servers (it is also possible to use our own server) and integration with the repository out of the box. The environment GitHub Actions provides meets the requirements for LLVM's build system.

Therefore we decided to go with GitHub Actions as our CI system.
