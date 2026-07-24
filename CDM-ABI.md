> [!NOTE]
> This document is not an ABI *specification*. It describes the compiler's current behavior that may change in the future.

# 1 Data types

### Primitive type sizes and alignments
| Type                                           | Size    | Alignment |
| ---------------------------------------------- | ------- | --------- |
| `void*`                                        | 2 bytes | 2 bytes   |
| `void(*)(void)`                                | 2 bytes | 2 bytes   |
| `_Bool` <br> `bool`                            | 1 byte  | 1 byte    |
| `singed char` <br> `unsigned char` <br> `char` | 1 byte  | 1 byte    |
| `unsigned int` <br> `int`                      | 2 bytes | 2 bytes   |
| `unsigned short` <br> `short`                  | 2 bytes | 2 bytes   |
| `unsigned long` <br> `long`                    | 4 bytes | 2 bytes   |
| `unsigned long long` <br> `long long`          | 8 bytes | 2 bytes   |
| `float`                                        | 4 bytes | 2 bytes   |
| `double`                                       | 8 bytes | 2 bytes   |
| `long double`                                  | 16 bytes | 2 bytes  |

### Common type definitions
| Type          | Defined as              | Size    | Alignment |
| ------------- | ----------------------- | ------- | --------- |
| `size_t`      | `unsigned int`          | 2 bytes | 2 bytes   |
| `ptrdiff_t`   | `int`                   | 2 bytes | 2 bytes   |
| `max_align_t` | `int`                   | 2 bytes | 2 bytes   |
| `intptr_t`    | `int`                   | 2 bytes | 2 bytes   |
| `uintptr_t`   | `unsigned int`          | 2 bytes | 2 bytes   |
| `intmax_t`    | `long long`             | 8 bytes | 2 bytes   |
| `uintmax_t`   | `unsigned long long`    | 8 bytes | 2 bytes   |
| `wchar_t`     | `long`                  | 4 bytes | 2 bytes   |
| `wint_t`      | `long`                  | 4 bytes | 2 bytes   |

### Other
- Byte order is little-endian.
- All primitive types at least 2 bytes large are exactly 2-byte aligned.
- Composite types (`struct` and `union`) use the strictest alignment of their fields and are padded to alignment.
- `enum` types use `int` as their underlying type by default.
- Floating point types use the bit representation specified by IEEE 754.

# 2 Calling convention
Register usage:
- Caller-saved: `r0`, `r1`, `r2`, `r3`, processor status (PS)
- Callee-saved: `r4`, `r5`, `r6`, `r7` (`fp`), stack pointer (SP)

TBD