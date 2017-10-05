## Pokémon list

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | Capacity + 1 | Species |
| .... | Capacity * Pkx size | Pokémon structures |
| .... | Capacity * Name size | OT Names |
| .... | Capacity * Name size | Nicknames |

## Item list

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Count |
| 0001 | Capacity * 2 | Item structures |
| .... | 1 | Terminator |

| Offset (hex) | Size | Description |
|-------------:|------|-------------|
| 0000 | 1 | Item identifier |
| 0001 | 1 | Item count |
