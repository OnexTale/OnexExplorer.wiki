Main raw image format (NSip, NStp, NStpe, NStpu)

| Offset |      Size      |  Type  |          Description         |
|:------:|:--------------:|:------:|:----------------------------:|
| 0x00   | 0x02           | short  | width                        |
| 0x02   | 0x02           | short  | height                       |
| 0x04   | 0x01           | char   | pixelFormat                  |
| 0x05   | 0x03           | chars? | 3 unknown options            |
| 0x08   | width\*height\*x |    -   | pixels, where x = pixel size |
