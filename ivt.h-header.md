```c
#include <cdm/ivt.h>
```

Macros for defining interrupt service routines and the interrupt vector table.

## `ISR` macro
```c
#define ISR
```
Declares an interrupt service routine. The function must have the same signature as [`isr_t`](ivt.h-header#isr_t-type).

> [!IMPORTANT] 
> This macro must be applied as a modifier to the signatures of all C functions referenced in the interrupt vector table.<br>
> Example: `ISR void my_isr(context_t *context) { /* ... */ }`

## `isr_t` type
```c
typedef ISR void isr_t(context_t *context);
```

The type of interrupt service routines. The parameter is a pointer to the saved processor context. See [`context_t`](./register.h-header#context_t-struct).

> [!NOTE]
> You don't need to explicitly include [`<cdm/register.h>`](./register.h-header) to use [`context_t`](./register.h-header#context_t-struct). It is also defined in [`<cdm/ivt.h>`](ivt.h-header).

## `ivt_vector_t` struct
```c
typedef struct {
    isr_t *handler;
    psr_t psr;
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

Constructs an instance of [`ivt_vector_t`](./ivt.h-header#ivt_vector_t-struct).

## `INTERRUPT_VECTORS()` macro
```c
#define INTERRUPT_VECTORS(...)

INTERRUPT_VECTORS(
    VECTOR(example_handler1, psr1),
    VECTOR(example_handler2, psr2)
);
```

> [!NOTE] 
> Only supported on the `cdm` target.

Defines one or more application specific interrupts in the IVT. 

Each argument of type [`ivt_vector_t`](./ivt.h-header#ivt_vector_t-struct) (up to [`INTERRUPT_COUNT`](./ivt.h-header#interrupt_count-macro) vectors) is placed in the IVT sequentially starting from index [`EXCEPTION_COUNT`](./ivt.h-header#exception_count-macro).
The rest of the IVT is filled with [`DEFAULT_VECTOR`](./ivt.h-header#default_vector-macro).

> [!IMPORTANT] 
> Must not be used more than once in the entire application.

## `_interrupt_handler()` function
```c
isr_t _interrupt_handler;
```

The default interrupt service routine. Puts the value `0xDED0` into `r0` and halts the processor by default. 

This behavior can be overridden. See [[common definitions|Common-API-definitions#_interrupt_handler-function]].

## `DEFAULT_VECTOR` macro
```c
#define DEFAULT_VECTOR
```

The default interrupt vector used for interrupts in absence of a specific handler.

## `EXCEPTION_COUNT` macro
```c
#define EXCEPTION_COUNT 16
```

The number of exception vectors in the IVT, including the reset vector.

## `INTERRUPT_COUNT` macro
```c
#define INTERRUPT_COUNT 48
```

The number of application-specific interrupt vectors in the IVT.
