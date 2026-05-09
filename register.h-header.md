```c
#include <cdm/register.h>
```

Functions for accessing the special registers of the processor.

## `psr_t` enum
```c
typedef enum : unsigned int {
  PS_NONE = 0x0,
  PS_NEGATIVE = 0x1,
  PS_ZERO = 0x2,
  PS_OVERFLOW = 0x4,
  PS_CARRY = 0x8,
  PS_INTERRUPT = 0x8000,
} psr_t;
```
Processor status register bit field.

Variants:
- `PS_NONE` - no flags
- `PS_NEGATIVE` - arithmetic negative flag (`N`) 
- `PS_ZERO` - arithmetic zero flag (`Z`) 
- `PS_OVERFLOW` - arithmetic overflow flag (`V`)
- `PS_CARRY` - arithmetic carry flag (`C`)
- `PS_INTERRUPT` - interrupt enable flag (`I`)

## `ldps()` function
```c
psr_t ldps(void);
```
Gets the current value of the status register (`PSR`). \
Lowered into `ldps $rd` processor instruction.

## `stps()` function
```c
void stps(psr_t value);
```
Sets the value of the status register (`PSR`). \
Lowered into `stps $rd` processor instruction.

## `ldpc()` function
```c
void *ldpc(void);
```
Gets the value of the program counter register (`PC`). \
Lowered into `ldpc $rd` processor instruction.

## `ldsp()` function
```c
void *ldsp(void);
```
Gets the value of the stack pointer register (`SP`). \
Lowered into `ldsp $rd` processor instruction.

## `ldfp()` function
```c
void *ldfp(void);
```
Gets the value of the frame pointer register (`FP`). \
Lowered into `move fp, $rd` processor instruction.
