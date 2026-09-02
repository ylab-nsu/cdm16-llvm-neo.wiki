The LLVM backend supports some optional extensions to the CDM-16 ISA:
- `cdm16m` ([documentation](https://raw.githubusercontent.com/CrocoZaka/CdM-16_mul_div_extension/refs/heads/master/docs/CdM-16%20Instruction%20set%20specifications.pdf)) - hardware multiplication and division;
- `cdm16e` ([documentation](https://github.com/cdm-processors/cdm-devkit/blob/master/docs/cdm16e/cdm16e-overview.md)) - MMU, user/kernel mode, atomic exchange.

> [!NOTE]
> Ths `cdm16m` extension is still in development, so it is not currently available in any stable version of Cocas.
> To use this extension with `--target=cdm-cocas`, you will have to set up an [experimental version of Cocas](https://github.com/CrocoZaka/CdM-16_mul_div_extension) and [make Clang use it](https://github.com/ylab-nsu/cdm16-llvm-neo/wiki/LLVM-targets#31-cocas-location).

You can specify the extensions to use with the `-march=` Clang option. The argument to this option must be the string `cdm16` followed by the zero or more letters indicating the enabled extensions. The order of the letters does not matter.

Usage:
```sh
clang-cdm --target=cdm -march=cdm16em # ...
clang-cdm --target=cdm-cocas -march=cdm16em # ...
```

The enabled extensions can be detected in code using preprocessor definitions, e.g. `__CDM_EXT_E__`. See [[common definitions|Common API definitions]].