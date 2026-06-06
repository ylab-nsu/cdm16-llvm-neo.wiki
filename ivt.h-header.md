```c
#include <cdm/ivt.h>
```

Macros for defining interrupt service routines and the interrupt vector table.

## `ISR` macro
```c
#define ISR

ISR void example_handler(void);
```
Declares an interrupt service routine. The function must not have no parameters and `void` return type.

> [!IMPORTANT] 
> Each C function referenced in the interrupt vector table **MUST** be marked with `ISR`.

## `ivt_vector_t` struct
```c
typedef struct {
    ISR void (*handler)(void);
    unsigned int psr;
} ivt_vector_t;
```

Interrupt vector table entry.

Fields:
- `handler` - pointer to the interrupt service routine
- `psr` - the value that will be put into PSR before handling the interrupt request

## `VECTOR()` macro
```c
#define VECTOR(handler, psr)
```

Constructs an instance of `ivt_vector_t`.

## `INTERRUPT_VECTORS()` macro
```c
#define INTERRUPT_VECTORS(...)

INTERRUPT_VECTORS(
    VECTOR(example_handler1, psr1),
    VECTOR(example_handler2, psr2)
);
```

> [!NOTE] 
> Only supported on the `cdm-unknown-unknown-unknown` target.

Defines one or more application specific interrupts in the IVT. 

Each argument of type `ivt_vector_t` (up to `INTERRUPT_COUNT` vectors) is placed in the IVT sequentially starting from index `INTERRUPT_START`.
The rest of the IVT is filled with `DEFAULT_VECTOR`.

> [!IMPORTANT] 
> Must be used **at most ONCE** in the entire application.

## `_interrupt_handler()` function
```c
ISR void _interrupt_handler(void);
```

The default interrupt service routine. Puts the value `0xDED0` into `r0` and halts the processor by default. 

This behavior can be overridden. See [[common definitions|Common-API-definitions]].

## `DEFAULT_VECTOR` macro
```c
#define DEFAULT_VECTOR
```

The default interrupt vector used for interrupts in absence of a specific handler.

## `EXCEPTION_COUNT` macro
```c
#define EXCEPTION_COUNT 4
```

The number of exception vectors in the IVT.

## `INTERRUPT_START` macro
```c
#define INTERRUPT_START 5
```

The starting index of application-specific interrupts in the IVT.

## `INTERRUPT_COUNT` macro
```c
#define INTERRUPT_COUNT 59
```

The number of application-specific interrupt vectors in the IVT.
