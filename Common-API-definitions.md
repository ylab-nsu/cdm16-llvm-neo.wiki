Built-in macros and definitions.

## `__CDM__` macro
```c
#define __CDM__
```

Defined automatically when compiling a source file for `cdm-cocas` or `cdm` target.

## `__COCAS__` macro
```c
#define __COCAS__
```

Defined automatically when compiling a source file for the `cdm-cocas` target.

## `__VON_NEUMANN__` macro
```c
#define __VON_NEUMANN__
```

Defined automatically when compiling for the [von Neumann memory architecture](https://en.wikipedia.org/wiki/Von_Neumann_architecture) (using `-mmem-model=vonNeumann`).

## `__HARVARD__` macro
```c
#define __HARVARD__
```

Defined automatically when compiling for the [Harvard memory architecture](https://en.wikipedia.org/wiki/Harvard_architecture) (using `-mmem-model=harvard`).

## `__progmem` macro
```c
#define __progmem __attribute__((__address_space__(1)))

__progmem const char example_constant[] = "Hello, world!";

void foo(__progmem const char *progmem_ptr);
```

Sets the address space of a global variable or a pointer to 1 (program memory).

- global variables marked with `__progmem` will be placed in program memory and accessed with `lcw`/`lcb`/`lcsb` commands
- pointers marked with `__progmem` will use `lcw`/`lcb`/`lcsb` commands when dereferenced

> [!IMPORTANT]
> Must be combined with `const`, as program memory is read-only.

## Exception handler functions
```c
__attribute__((noreturn)) void _exception_handler(void);
__attribute__((noreturn)) void _unaligned_sp(void);        // 0xDED1
__attribute__((noreturn)) void _unaligned_pc(void);        // 0xDED2
__attribute__((noreturn)) void _invalid_inst(void);        // 0xDED3
__attribute__((noreturn)) void _double_fault(void);        // 0xDED4
```

> [!NOTE] 
> Only supported on the `cdm` target.

These functions are called when a hardware exception is triggered. 

Default behavior: `0xDEDX` is loaded into `r0` (where X is the exception number) and the processor is halted.

The functions can be re-defined to override this behavior:
- `_exception_handler` - exception handler used in absence of a specific exception handler (any of the below)
- `_unaligned_sp` - unaligned stack pointer register (SP)
- `_unaligned_pc` - unaligned program counter register (PC)
- `_invalid_inst` - invalid instruction
- `_double_fault` - double fault

> [!IMPORTANT]
> Must not return.

## `_interrupt_handler()` function
```c
#include <cdm/ivt.h>

ISR void _interrupt_handler(void);
```

> [!NOTE] 
> Only supported on the `cdm` target.

This functon is called when handling an interrupt without a specific handler attached to it.

Default behavior: `0xDED0` is loaded into `r0` and the processor is halted. The function can be re-defined to override this behavior.

## `main()` function
```c
int main(void);
```

The main entry point to the application. The return value is left in `r0` when the processor halts.