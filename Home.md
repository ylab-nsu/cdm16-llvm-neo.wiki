<table>
  <tr>
    <td>
      <img src="./palm_treeguard.png" width="128"/>
    </td>
    <td>
      <h3>Welcome to the CDM-16 LLVM wiki!</h3>
      <p>Here you can find general information about the project, technical details, CDM-specific API docs and some step-by-step guides.</p>
    </td>
  </tr>
</table>

## What is this project

CDM-16 is an educational RISC processor architecture created at [Novosibirsk State University](https://nsu.ru/) for studying at the digital platforms course. Development is primarily done in the [`cdm-processors`](https://github.com/cdm-processors/) GitHub organization. The main way of programming for the CDM-16 processor is in assembly, using Cocas, an assembler/linker written in Python specifically for CDM-16. It is part of [`cdm-devkit`](https://github.com/cdm-processors/cdm-devkit), the official toolchain for the CDM processor family.

There has been an ongoing effort to build a fully-fledged C compiler targeting CDM-16 based on the LLVM compiler infrastructure. This project is the latest iteration.

### Features

The C compiler has the following notable features:
- two target triples with different compilation drivers
  - `cdm-cocas` - uses Cocas for assembling and linking, compatible with existing projects
  - `cdm` - independent from Cocas, uses common formats (GNU assembly, ELF objects), much more flexible
- support for [von Neumann](https://en.wikipedia.org/wiki/Von_Neumann_architecture) and [Harvard](https://en.wikipedia.org/wiki/Harvard_architecture) memory models
- support for CDM-16 ISA extensions
- standard library (startup code, software arithmetic, freestanding subset of `libc`)
- platform-specific API headers (special registers, interrupts, processor state)

Each of these features is covered in a separate page of this wiki.

### Rust compiler
[**Compiler**](https://github.com/ylab-nsu/cdm16-rust) | [**Support crates**](https://github.com/aelsi2/cdm-rs) | [**Example project**](https://github.com/aelsi2/cdm-paint-rs)

In addition to the C compiler, there is also an experimental version of the Rust toolchain based on the CDM-16 LLVM backend. It is already working well enough to write non-trivial programs with relatively little friction. It is located in a separate GitHub repository: [`ylab-nsu/cdm16-rust`](https://github.com/ylab-nsu/cdm16-rust). The compiler supports a `no_std` environment, including `core` and `alloc`. A separate GitHub repository hosts a set of Rust crates inspired by [`rust-embedded`](https://github.com/rust-embedded/) made to simplify development for the CDM-16 platform: [`aelsi2/cdm-rs`](https://github.com/aelsi2/cdm-rs).