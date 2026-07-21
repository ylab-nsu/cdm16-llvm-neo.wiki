# 1 Data types

### Common type sizes and alignments

| Type        | Size    | Alignment |
| ----------- | ------- | --------- |
| `void*`     | 16 bits | 2 bytes   |
| `_Bool`     | 8 bits  | 1 byte    |
| `int`       | 16 bits | 2 bytes   |
| `short`     | 16 bits | 2 bytes   |
| `long`      | 32 bits | 2 bytes   |
| `long long` | 64 bits | 2 bytes   |
| `_Float16`  | 16 bits | 2 bytes   |
| `float`     | 32 bits | 2 bytes   |
| `double`    | 64 bits | 2 bytes   |

### Data representation

| Type                   | Representation                      |
| ---------------------- | ----------------------------------- |
| Boolean                | `0x00` is `false`, `0x01` is `true` |
| Signed integers        | 2's complement                      |
| Floating point numbers | IEEE 754                            |

# 2 Calling convention
TBD