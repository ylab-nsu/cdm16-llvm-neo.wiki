## Authors
- Andrey Eliseev ([@aelsi2](https://github.com/aelsi2), a.eliseev2@g.nsu.ru) — core backend, no-cocas target, rust
- Matvey Zenin ([@proletcultist](https://github.com/proletcultist), m.zenin1@g.nsu.ru) — core backend, cocas target, cdm-rt
- Alexander Volk ([@sxrose](https://github.com/sxrose), a.volk@g.nsu.ru) — core backend, optimization, CI/CD
- Stepan Kuchenkov ([@netscapenav](https://github.com/netscapenav), s.kuchenkov@g.nsu.ru) — cocas asm streamer, cdm-rt builtins

## 1 Goals and limitations
### 1.1 Key functional requirements
- Compilers for C and Rust programming languages
- Targeting the CDM-16 processor, an unhosted platform
- Ability of both compilers to produce LLVM bitcode files
- Ability of the C compiler to produce Cocas object files

### 1.2 Non-functional requirements
- Ubuntu 24.04 and macOS 26 support
- Support for C's freestanding environment
- Support for Rust's `core` crate

### 1.3 Architectural goals
- The compilers must use a modular architecture to reuse as much code as possible and reduce maintenance costs.
- The C compiler (**BUT NOT RUST**) must be able to generate assembly and object files that can be assembled and linked by Cocas.
- There must be a standard library with an implementation of the C freestanding environment.
- There must be a library that implements the functions the compiler uses to replace operations not natively supported by the platform, such as integer multiplication and division.
- Users of the compilers must have a way to access the hardware features of CDM-16, like interrupts, by calling cdm-specific builtin functions.
- The compilers need to be able to strip out as much unused code as possible because of the tight memory constraints of CDM-16 (only 64K).
- An automated CI/CD system is required to build and test the compiler for both operating systems and publish distribution artifacts.

### 1.4 Additional goals
- Any additional tools should be written in Python, because it's used in the existing SDK. They could also be written in C++ or Rust, if they are closely tied to the C and Rust compilers respectively.
- The distribution artifacts for each compiler should ideally be a single archive and require no setup, other than extraction. This is so that the compilers are easily accessible to students, the intended user base.
- Compiler source code must be well-structured and easy to understand for students, who will likely maintain it in the future.

## 2 Goals analysis

### 2.1 Modular architecture

A common approach to compiler architecture is [three-phase design](https://aosabook.org/en/v1/llvm.html). Its three major components are:
- Frontend, compiling source language to an intermediate representation
- Middle-end optimizer, applying target and language independent optimizations
- Backend, translating optimized intermediate representation to machine code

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

The LLVM fork already has CDM-16 support in Clang, but Rustc has never been worked on to bring in CDM-16 support, so it needs some modifications to integrate it with the backend.

### 2.2 Assembly and object files

The existing LLVM backend already has a Cocas assembly writer, but it needs some work, because the generated code is often invalid. 

Object file generation, however, is not supported in the existing backend. There are two ways it could be handled:
- Have the C compiler generate Cocas assembly files, and invoke Cocas to assemble them into object files.
- Implement the Cocas object format in the compiler and write objects directly.

The first option allows us to have no external dependencies, but it requires a lot of effort to re-implement a large part of Cocas, including the assembler, the object writer and the linker.
The second option makes it possible to re-use the existing assembler and linker, but it ties our compiler to Cocas as an external dependency. Writing machine code as a text file first, and having Cocas read it back to produce an object file is also not ideal for performance, especially since Cocas is written in Python.

It should also be stated that the object and assembly formats used in Cocas are quite limited, and do not support all features our compilers may use, like weak symbols and label assignment.
An alternative, more feature-complete compilation pipeline that uses common formats, like ELF and GNU assembly syntax, could be provided alongside the Cocas pipeline.
Adding ELF support to the LLVM backend is much easier than implementing the Cocas format, and makes it possible to use the compiler without Cocas, bypassing its limited feature set and the performance hit from writing and reading back a text file. 

If ELF files are used, they also need linker support. There are a few options:
- Add ELF support to Cocas
- Write a linker from scratch
- Add ELF support to LLVM LLD

The first two options are very time-consuming. The last option is more viable, because LLD already has generic ELF support.

Users may want to link Cocas object files together with ELF files. There should ideally be a tool to convert Cocas objects to ELF objects (or the other way around).

### 2.3 Standard library

[The C23 standard (ISO/IEC 9899:2024)](https://www.open-std.org/jtc1/sc22/wg14/www/docs/n3220.pdf#page=22) requires conforming freestanding implementations to fully support `<float.h>`, `<iso646.h>`, `<limits.h>`, `<stdalign.h>`, `<stdarg.h>`, `<stdbit.h>`, `<stdbool.h>`, `<stddef.h>` and `<stdint.h>` headers. These headers do not declare any functions, so we can use the existing implementations, except `<stdint.h>`, which needs the integer types to be properly defined for CDM-16.

The standard also requires a subset of `<string.h>` and `memalignment` from `<stdlib.h>` to be available. This means that we need to implement a runtime library with these functions.

We could:
- Use an existing implementation of libc (e.g. the one from LLVM).
- Use some other libc implementation.
- Write our own minimal libc.

A full libc implementation is overkill for our platform because the CPU is quite slow (simulated in Logisim with frequencies of up to 10KHz), there is very little RAM, and there is no OS support (yet). We can't use LLVM's libc because it uses C++, which we do not support. Any other libc implementation would need to be supported in the Cocas target and integrated with our build system, which may be problematic. 

The MOS LLVM fork, which is quite similar to the CDM fork, has its own [libc implementation](https://github.com/llvm-mos/llvm-mos-sdk/tree/6d9998192969293345f0c1d5db67938abe61af92/mos-platform/common/c).

Rust's core crate depends on the memory functions from `<string.h>`. Rust's `compiler-builtins` crate already has definitions for these functions, but they are written in Rust, so their performance would be nonoptimal. These functions could be rewritten in assembly inside `compiler-builtins`, but this would obviously mean code duplication. A separate crate could be used, but this would harm the user experience, requiring them to add a dependency in every project. Alternatively, Rust could use Clang as a linker frontend, and Clang would link the same default libraries as when compiling C code. This approach has the downside of making Rustc depend on Clang.

### 2.4 Compiler-generated builtins

CDM-16 has no hardware multiplication and division. The standard approach to handling this in LLVM backends is generating a call to a library function, such as `__mulhi3` (16-bit multiplication). It is also possible to make the backend generate the software algorithms in-line, but this would require much more effort.

These functions could be:
- Made a part of the builtin LLVM library, `compiler-rt`.
- Put into a separate library.

Official targets like AVR put their builtins into this library. Putting our builtins in `compiler-rt` is problematic because of the need to support the Cocas target that requires special build logic.

The MOS fork has a separate [library for this](https://github.com/llvm-mos/llvm-mos-sdk/tree/6d9998192969293345f0c1d5db67938abe61af92/mos-platform/common/crt).

The last paragraph of section 2.3 applies to this as well.

### 2.5 CDM-specific builtins

Users need to have access to hardware features of CDM-16 in high-level code. They need to be able to:
- disable interrupts,
- enable interrupts,
- get interrupt state,
- set interrupt state,
- wait for an interrupt,
- trigger software interrupt,
- reset processor to interrupt vector,
- halt processor.

Most of these directly map to a hardware instruction.

There are two ways these functions can be implemented in the compilers:
- As regular functions in a library written in assembly.
- As macros or inline functions that expand to inline assembly blocks.
- As intrinsics in LLVM that will expand into appropriate machine instructions.

Implementing these as regular functions would add a bit of runtime overhead. 
Inline assembly and intrinsics don't add extra overhead. Inline assembly requires a lot of work to get working in Clang and Rustc.
Adding LLVM intrinsics requires less effort.

### 2.6 Unused code stripping

Clang has flags that make it put each function and global variable into a separate section. Rustc can also split big sections into multiple smaller ones. Unused sections can then be at link time. This is supported by both Cocas and LLD.

This may still not be enough to fit the tight memory constraints.

In this case link time optimization can be enabled in both Clang and Rustc. It replaces object files with binary LLVM IR files. They are compiled into machine code as a whole by the linker. This is obviously impossible with Cocas as the linker.

### 2.7 CI/CD

There two ways we could set up an automated build system for our compilers:
- Use our own build server with a CI/CD system, like Jenkins.
- Use GitHub Actions.

Although the first approach gives us a wide range of customization options, it requires a server, which we may need to rent, and also need additional configuration to integrate with GitHub.

GitHub Actions gives us both servers (it is also possible to use our own server) and integration with the repository out of the box. The environment GitHub Actions provides meets the requirements for LLVM's build system.

## 3 Solution description
### 3.1 Modules and subsystems
Our toolchain consists of the following primary parts:
- Compilers
    - Clang - part of LLVM, written in C++
    - Rustc - separate from LLVM, but uses it for code generation, written in Rust
- LLVM backend - common LLVM IR to CDM-16 machine code compilation logic shared between compilers, written in C++
- Assemblers
    - Cocas - part of `cdm-devkit`, written in Python, used for generating object files from the proprietary syntax
    - Built-in LLVM assembler - part of the backend, can be invoked through Clang or `llvm-mc`, used for generating ELF object files directly from IR or from GNU assembly syntax
- Linkers
    - Cocas - used for linking objects in the proprietary format
    - LLVM LLD - part of LLVM, written in C++, used for linking ELF object files
- Runtime library - written in CDM-16 assembly, linked with user's code, provides implementations of various standard functions
- Testing system
    - `llvm-lit` - written in Python, LLVM's testing system for verifying code generation correctness
    - End-to-end testing system - written in Python, compiles C code with Clang and runs it on a CDM-16 emulator

The compilation process is described in more detail in section 4.2.

### 3.2 Runtime library and platform API
Interrupt API is implemented as LLVM intrinsics. Each intrinsic directly maps to an instruction. These intrinsics are accessible in Clang through builtin functions and in Rustc through the functions in the `core::arch` module.

Naming scheme (`INSTRUCTION` is the name of the instruction, as specified in the ISA):
|LLVM intrinsic        |Clang builtin              |Rust function                 |
|----------------------|---------------------------|------------------------------|
|`llvm.cdm.INSTRUCTION`|`__builtin_cdm_INSTRUCTION`|`core::arch::cdm::INSTRUCTION`|

All CDM-specific libraries are grouped into `cdm-rt`, a separate project in the LLVM repository.
`cdm-rt` consists of the following parts:
- `builtins` - implementation of compiler-generated functions (like `__mulhi3`)
- `crt0` - default interrupt vector table, minimal startup code
- `c` - implementation of the standard C library functions required in freestanding environments

All functions in `cdm-rt` are implemented in assembly to ensure maximum performance.

Rustc links these libraries indirectly, by using Clang as its linker.

### 3.3 Build system
Our projects use the existing build systems from LLVM (based on CMake) and Rust (custom Rust build scripts).

`cdm-rt` is built as a part of LLVM. It is first compiled into ELF files for the `cdm` target (see section 4.1) and then converted into Cocas object files for the `cdm-cocas` target with `llvm-objcopy`. 
This is done so that Cocas is not required for building the compiler itself.

Both compilers are built in the cloud using GitHub Actions. Releases are made automatically when a Git tag is created.

### 3.4 Testing system
Our testing system consists of two parts:
- assembly-based codegen tests
- end-to-end integration tests

Codegen tests are implemented using LLVM's testing system called `llvm-lit`. These tests mostly verify that LLVM IR code is compiled into machine code correctly. Some of these tests also verify compilation of C source code.
End-to-end tests use a custom testing system written in Python that compiles C programs and runs them on the CDM-16 emulator from `cdm-devkit`.

Both kinds of tests are run automatically when building the compiler with GitHub Actions.

## 4 Key architectural elements
### 4.1 Targets
Our toolchain support two LLVM target triples that differ in which assembler and linker is used:

|Target triple|Assembler (syntax)             |Linker (format)    |Supported by                      |
|-------------|-------------------------------|-------------------|----------------------------------|
|`cdm`        |Integrated LLVM assembler (GNU)|LLVM LLD (ELF)     |Clang, Rustc (known as `cdm_none`)|
|`cdm-cocas`  |Cocas (proprietary)            |Cocas (proprietary)|Clang                             |

Code generated for the `cdm` target may be used with Cocas by converting ELF object files to Cocas' proprietary format using the `llvm-objcopy` tool.

### 4.2 Compilation process

Both Clang and Rustc implement a so-called compilation driver. A compilation driver is a subsystem that orchestrates the process of compilation by invoking different tools, like the compiler, assembler, linker and possibly others.

Clang allows targets to customize any part of the toolchain, including the assembler and the linker. Our two targets have different driver implementations:
- `cdm-cocas` driver implements abstract interfaces for Cocas as both the linker and the assembler and forbids direct source-to-object compilation
- `cdm` driver implements an interface for LLD but does not implement an interface for an assembler and instead allows direct compilation to object files

Unlike Clang, Rustc does not allow such customization. The only thing that can be swapped is the linker. Rustc's `cdm_none` target uses Clang as its linker to link the same default libraries as when compiling C code.

The compilation steps for Rustc and Clang (both targets) shown on the image below.

![compilation steps](compilation_steps.svg)

## 5 Platform
- OS/Arch (any of the following): 
    - Ubuntu 24.04/x86\_64
    - macOS 26/aarch64
- Dependencies: 
    - `cdm-devkit` 0.2.3 or later (`cdm-cocas` target only)-
    - Clang CDM-16 (for Rust)
- Languages: 
    - C++ (LLVM) 
    - Rust (Rust toolchain)
    - Python (Cocas, testing system)
- Build dependencies: 
    - Clang 17 or later 
    - CMake 3.28.3 or later 
    - Ninja 1.11.1 or later 
    - Python 3.10 or later 
    - Rust 1.89 or later (can be auto-downloaded)
- Test dependencies: 
    - GNU Make 3.81 or later 
    - `cdm-devkit` 0.2.3 or later 
    - Python 3.10 or later
