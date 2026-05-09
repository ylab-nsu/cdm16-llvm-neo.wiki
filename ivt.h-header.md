```c
#include <cdm/ivt.h>
```

Macros for defining interrupt service routines and the interrupt vector table.

## `ISR` macro
```c
#define ISR

ISR void example_handler(void);
```
Declares an interrupt service routine. The function must not have no parameters and `void` return type. \
Each C function referenced in the interrupt vector table **MUST** be marked with `ISR`.
