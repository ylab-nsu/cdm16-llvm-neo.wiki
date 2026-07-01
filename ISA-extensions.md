The CDM-16 LLVM backend has support for some optional ISA extensions that add extra instructions not available in the base architecture. These include:
- `cdm16m` - hardware multiplication and division ([see the docs](https://github.com/CrocoZaka/CdM-16_mul_div_extension/blob/master/docs/CdM-16%20Instruction%20set%20specifications.pdf))
- `cdm16e` - MMU, user/kernel mode, atomic exchange ([see the docs](https://github.com/cdm-processors/cdm-devkit/blob/master/docs/cdm16e/cdm16e-overview.md))

> [!NOTE]
> Ths `cdm16m` extension is still in development, so it is not available in stable versions of Cocas.
> To use this extension with `--target=cdm-cocas`, you will have to set up an [experimental version of Cocas](https://github.com/CrocoZaka/CdM-16_mul_div_extension) and [make Clang use it](https://github.com/ylab-nsu/cdm16-llvm-neo/wiki/LLVM-targets#31-cocas-location).

You can choose the extensions to use when compiling C or assembly code using the `-march=` option. The argument to this option must be the string `cdm16` followed by the one or more letters indicating the enabled extensions. The order of the letters does not matter.

Usage:
```sh
clang-cdm --target=cdm -march=cdm16em # ...
```
