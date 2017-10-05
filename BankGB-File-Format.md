| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 4 | Magic (BKGB) |
| 0004 | 4 | Version |
| 0008 | 4 |  |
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
| 0100 | 1762 | Pokémon list (32) 1 |
| ... | ... | ... |
| 83C6 | 1762 | Pokémon list (32) 20 |
| 8AA8 | 14 | Box 1 name |
| ... | ... | ... |
| 8BB2 | 14 | Box 20 name |
| 8BC0 | 402 | Item list (200) |
| 8D52 | 174 |  |

# Pokémon list

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | Capacity + 1 | Species |
| .... | Capacity * Pkx size | Pokémon structures |
| .... | Capacity * Name size | OT Names |
| .... | Capacity * Name size | Nicknames |

# Item list

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | Capacity * 2 | Item structures |
| .... | Terminator |

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Item identifier |
| 0001 | 1 | Item count |

