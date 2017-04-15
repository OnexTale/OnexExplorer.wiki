| Offset | Size |      Description     |
|:------:|:----:|:--------------------:|
|  0x00  | 0x02 |         width        |
|  0x02  | 0x02 |        height        |
|  0x04  | w*h  | array of value-bytes |

**Byte Values** *(+their color in OnexExplorer)*

- ![](https://placehold.it/15/ffffff/000000?text=+) `0x00 - 0000 0000`
- ![](https://placehold.it/15/646464/000000?text=+) `0x01 - 0000 0001`
- ![](https://placehold.it/15/649664/000000?text=+) `0x02 - 0000 0010`
- ![](https://placehold.it/15/000000/000000?text=+) `0x03 - 0000 0011`
- ![](https://placehold.it/15/646496/000000?text=+) `0x09 - 0000 1001`
- ![](https://placehold.it/15/0032c8/000000?text=+) `0x0a - 0000 1010`
- ![](https://placehold.it/15/966464/000000?text=+) `0x0b - 0000 1011`
- ![](https://placehold.it/15/969664/000000?text=+) `0x0d - 0000 1101`
- ![](https://placehold.it/15/966496/000000?text=+) `0x10 - 0001 0000`
- ![](https://placehold.it/15/00c832/000000?text=+) `0x11 - 0001 0001`
- ![](https://placehold.it/15/c83200/000000?text=+) `0x12 - 0001 0010`
- ![](https://placehold.it/15/fae60a/000000?text=+) `0x13 - 0001 0011`
- ![](https://placehold.it/15/9600ff/000000?text=+) `0x?? - ???? ????` - If you see it, please report us so we can add new case!

**Bit flags**

| Value| Description                                                              |
|:----:|:-------------------------------------------------------------------------|
| 0x01 | disableWalking (you can't walk through/on this cell)                     |
| 0x02 | disableAttackCrossing (you can't attack through(/in?) this cell)         |
| 0x04 | ?, something with raids                                                  |
| 0x08 | disableMobAggro (you can't be seen through/in this cell)                 |
| 0x10 | disablePvp (you can't do pvp on this cell, if pvp is enabled on the map) |