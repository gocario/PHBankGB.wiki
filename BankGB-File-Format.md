## BankGB

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 4 | Magic (BKGB) |
| 0004 | 4 |  |
| 0008 | 4 | Version |
| 000C | 4 | Bank file size |
| 0010 | 4 |  |
| 0014 | 1 | Generation |
| 0015 | 1 | Language |
| 0016 | 1 | Pokémon struct size |
| 0017 | 1 | OT/NK name size |
| 0018 | 1 | Box count |
| 0019 | 1 | Box capacity |
| 001A | 1 | Current box |
| 001B | 1 | Box name size |
| 001C | 1 | Item list count |
| 001D | 1 | Item list capacity |
| 001E | 2 |  |
| 0020 | 4 | Box data offset |
| 0024 | 4 | Box names offset |
| 0028 | 4 | Item data offset |
| 002C | 4 |  |
| 0030 | 208 |  |
| 0100 | 1762 | [Pokémon list (32)](#bankgb-pokémon-list-32) 1 |
| ... | ... | ... |
| 83C6 | 1762 | [Pokémon list (32)](#bankgb-pokémon-list-32) 20 |
| 8AA8 | 9 | Box 1 name |
| ... | ... | ... |
| 8B53 | 9 | Box 20 name |
| 8B5C | 100 |  |
| 8BC0 | 402 | [Item list (200)](#bankgb-item-list-200) |
| 8D52 | 174 |  |

## BankGB [Pokémon list (32)](Game-\(Boy\)-File-Format#pokémon-list)

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | 33 | Species |
| 0022 | 1024 | Pokémon structures |
| 0422 | 352 | OT Names |
| 0582 | 352 | Nicknames |

## BankGB [Item list (200)](Game-\(Boy\)-File-Format#item-list)

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | 400 | Item structures |
| 0191 | 1 | Terminator |

