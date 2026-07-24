The toolchain includes a set of standard CDM-specific headers:
- `<cdm/execution.h>` ([API reference](execution.h-header)) - processor execution control functions (halt, reset)
- `<cdm/register.h>` ([API reference](register.h-header)) - functions for accessing the processor's special registers (`PSR`, `PC`, `SP`, `FP`)
- `<cdm/interrupt.h>` ([API reference](interrupt.h-header)) - interrupt control functions (enable, disable, trigger, wait)
- `<cdm/ivt.h>` ([API reference](ivt.h-header)) - IVT helpers (`ISR` specifier, IVT definition macro)

These headers do not require any libraries, as they only contain preprocessor definitions and `inline` functions.

> [!NOTE]
> Some of the features provided by these headers are not supported when targeting `cdm-cocas`. Check the notes for individual definitions in the API reference.