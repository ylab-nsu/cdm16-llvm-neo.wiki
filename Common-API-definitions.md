Built-in macros and definitions.

## `__CDM__` macro
```c
#define __CDM__
```

Defined automatically when compiling for the  `cdm-cocas` or the `cdm` target.

## `__COCAS__` macro
```c
#define __COCAS__
```

Defined automatically when compiling for the `cdm-cocas` target.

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
#include <ivt.h>

ISR void _exception_handler(void);
ISR void _ex_unaligned_sp(void);        // 0xDED1
ISR void _ex_unaligned_pc(void);        // 0xDED2
ISR void _ex_invalid_inst(void);        // 0xDED3
ISR void _ex_double_fault(void);        // 0xDED4
ISR void _ex_priv_violation(void);      // 0xDED5
ISR void _ex_reserved_6(void);          // 0xDED6
ISR void _ex_syscall(void);             // 0xDED7
ISR void _ex_reserved_8(void);          // 0xDED8
ISR void _ex_reserved_9(void);          // 0xDED9
ISR void _ex_reserved_a(void);          // 0xDEDA
ISR void _ex_reserved_b(void);          // 0xDEDB
ISR void _ex_reserved_c(void);          // 0xDEDC
ISR void _ex_reserved_d(void);          // 0xDEDD
ISR void _ex_reserved_e(void);          // 0xDEDE
ISR void _ex_reserved_f(void);          // 0xDEDF
```

> [!NOTE] 
> Only supported on the `cdm` target.

These functions are called when a hardware exception is triggered. 

Default behavior: `0xDEDY` is loaded into `r0` (where Y is the exception number) and the processor is halted.

The functions can be re-defined to override this behavior:
- `_ex_exception_handler` - exception handler used in absence of a specific exception handler (any of the below)
- `_ex_unaligned_sp` - unaligned stack pointer register (SP)
- `_ex_unaligned_pc` - unaligned program counter register (PC)
- `_ex_invalid_inst` - invalid instruction
- `_ex_double_fault` - double fault
- `_ex_priv_violation` - privilege violation ([`-march=cdm16e`](ISA-extensions.md) only)
- `_ex_syscall` - system call ([`-march=cdm16e`](ISA-extensions.md) only)

> [!NOTE]
> You should not return from these functions, because the processor will try to re-execute the instruction that
> triggered the exception. If you want to do something like software instruction emulation, where you return from an exception handler,
> you should make the handler a [naked function](https://clang.llvm.org/docs/AttributeReference.html#naked) and write it completely in assembly.

## `_interrupt_handler()` function
```c
#include <cdm/ivt.h>

ISR void _interrupt_handler(void);
```

> [!NOTE] 
> Only supported on the `cdm` target.

This functon is called when handling an interrupt without a specific handler attached to it.

Default behavior: `0xDED0` is loaded into `r0`, and the processor halts. The function can be re-defined to override this behavior.

## `main()` function
```c
int main(void);
```

The main entry point to the application. The return value is left in `r0` when the processor halts.