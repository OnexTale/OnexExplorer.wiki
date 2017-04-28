Pixels formats

| pixelFormat |   Name   | Pixel size |              Description              |
|:-----------:|:--------:|:----------:|:-------------------------------------:|
|     0x00    | GBAR4444 |   2 bytes  |         4 bits for each value         |
|   0x00 (2)  | BARG4444 |   2 bytes  |         4 bits for each value         |
|     0x01    | ARGB1555 |   2 bytes  | 1 bit of alpha, 5 bits for each color |
|     0x02    | BGRA8888 |   4 bytes  |         8 bits for each value         |

Not sure if the order is right on 0x01, will check (and change if needed) later

***

| NOS file | Existing formats |
|:--------:|:----------------:|
|   NSip   |       0x00       |
| NSip2006 |       0x00 (2)   |
|   NStp   | 0x01, 0x02, 0x03 |
|   NStpe  | 0x01, 0x02, 0x03 |
|   NStpu  |       0x02       |
|   NSpp   |       0x00       |
|   NSmp   |       0x00       |
|   NS4Bb  | 0x02 interlaced  |

***

Single raw image format

| Offset |      Size      |  Type  |          Description         |
|:------:|:--------------:|:------:|:----------------------------:|
| 0x00   | 0x02           | short  | width                        |
| 0x02   | 0x02           | short  | height                       |
| 0x04   | 0x01           | byte   | pixelFormat                  |
| 0x05   | 0x03           | bytes? | 3 unknown options            |
| 0x08   | width\*height\*x |    -   | pixels, where x = pixel size |

***

Sprite raw image format

| Offset    |   Size   |  Type  |            Description           |
|:---------:|:--------:|:------:|:--------------------------------:|
| 0x00      | 0x01     | byte   | spriteAmount (sA)                |
| 0x01      | sA\*0x0C | sHeader| sprites headers                  |
| sA\*0x0C+1| -        | -      | sprites pixels (0x00 - GBAR4444) |

sHeader (Sprite Header)

| Offset | Size |      Description     |
|:------:|:----:|:--------------------:|
|  0x00  | 0x02 |         width        |
|  0x02  | 0x02 |        height        |
|  0x04  | 0x02 |      width origin    |
|  0x06  | 0x02 |     height origin    |
|  0x08  | 0x04 | sprite pixels offset |