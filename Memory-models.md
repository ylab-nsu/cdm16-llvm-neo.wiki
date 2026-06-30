# 1 Introduction
The CDM-16 processor supports two memory models: [von Neumann](https://en.wikipedia.org/wiki/Von_Neumann_architecture) and [Harvard](https://en.wikipedia.org/wiki/Harvard_architecture).

- In von Neumann mode, program code and data are located in a single address space.
- In Harvard mode, there are separate memory address spaces for program code and data. Program memory is read-only, and is accessed by the processor during the fetch phase to read the next instruction or with special instructions (`lcw`, `lcb`, `lcsb`) to read constants at arbitrary addresses.

The `cdm` target has support for both memory models. The choice of a memory model can be controlled with the `-mmem-model=` option:
- `vonNeumann` or `vn` - von Neumann memory model
- `harvard` or `hv` - Harvard memory model

This option does not change the codegen in any way. The only things it affects are the version of `crt0.o` and the linker script (see [[Standard library]]).
The default memory model used when no `-mmem-model=` option is provided is von Neumann. 

> [!NOTE]
> Due to the limitations of Cocas, `-mmem-model=` is not supported with `--target=cdm-cocas` (see [[LLVM targets]]).
> von Neumann memory model is always used.

# 2 von Neumann memory model
Usage:
```sh
clang-cdm --target=cdm -mmem-model=vonNeumann # ...
```

This memory model allows for self-modifying code and a faster startup sequence, as no data needs to be copied from ROM to RAM.

> [!WARNING]
> It is impossible to perform a complete [soft reset](https://github.com/ylab-nsu/cdm16-llvm-neo/wiki/execution.h-header#reset-function) when using this memory model, because there are no backups of the `.data` section in memory. When it is modified, its previous contents are lost forever.

# 3 Harvard memory model
Usage:
```sh
clang-cdm --target=cdm -mmem-model=harvard # ...
```

This memory model allows for much larger programs that span the entire 64K address space. The program startup sequence involves copying the `.data` section from ROM to RAM and zeroing out the `.bss` section. This can take a bit of time, but it allows for complete and safe [soft resets](https://github.com/ylab-nsu/cdm16-llvm-neo/wiki/execution.h-header#reset-function).

Constants are NOT placed in program memory by default. They are placed in `.rodata`, which is merged into `.data` when using `-mmem-model=harvard`.
For a constant to be placed in program memory, its declaration has to be marked with the `__progmem` macro:
```c
__progmem const long foo = 0xDEADBEEF;
```

`__progmem` can also be used with pointers:
```c
void bar(__progmem const int *ptr);
```

See the [docs for `__progmem`](https://github.com/ylab-nsu/cdm16-llvm-neo/wiki/Common-API-definitions#__progmem-macro) for more information.
