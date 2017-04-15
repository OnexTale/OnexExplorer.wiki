### [WIP] ###

NStg, NStgeData

Coordinates may not be in right order (f.e. maybe its YZX instead of XZY)

| Offset    |   Size   | Type  | Description   |
|:---------:|:--------:|:-----:|:-------------:|
| 0x00      | 0x04     | float | render_min_x  |
| 0x04      | 0x04     | float | render_min_z  |
| 0x08      | 0x04     | float | render_min_y  |
||
| 0x0C      | 0x04     | float | render_max_x  |
| 0x10      | 0x04     | float | render_max_z  |
| 0x14      | 0x04     | float | render_max_y  |
||
| 0x18      | 0x04     | ?     | ???           |
| 0x1c      | 0x04     | ?     | ???           |
| 0x20      | 0x04     | ?     | ???           |
||
| 0x24      | 0x04     | ?     | ???           |
||
| 0x28      | 0x02     | ?     | ???           |
| 0x2a      | 0x02     | ?     | ???           |
| 0x2c      | 0x02     | ?     | ???           |
| 0x2e      | 0x02     | ?     | ???           |
||
| 0x30      | 0x04     | float | UV Map scale  |
||
| 0x34      | 0x02     | short | verticesCount - vC |
||
