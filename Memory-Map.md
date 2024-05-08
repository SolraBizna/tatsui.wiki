| First byte | Last byte  | What |
|------------|------------|------|
| 0x00000000 | 0x00000FFF | Reserved for Debug extension |
| 0x00001000 | 0x00002FFF | (unoccupied) |
| 0x00003000 | 0x00003FFF | Will never be occupied, will always yield an access fault |
| 0x00004000 | 0x00004FFF | [Environment ROM](Environment_ROM) |
| 0x00005000 | 0x0003FFFF | (unoccupied) |
| 0x00040000 | 0x00FFFFFF | [BIOS](BIOS) RAM (accessible only to M mode) |
| 0x01000000 | 0x01FFFFFF | BIOS ROM |
| 0x02000000 | 0x0200FFFF | Reserved for FE310-alike CLINT |
| 0x02010000 | 0x0BFFFFFF | (unoccupied)
| 0x0C000000 | 0x0FFFFFFF | Reserved for FE310-alike PLIC |
| 0x10000000 | 0x1FFFFFFF | [LoBus](LoBus) slot 1 |
| 0x20000000 | 0x2FFFFFFF | LoBus slot 2 |
| 0x30000000 | 0x3FFFFFFF | LoBus slot 3 |
| 0x40000000 | 0x4FFFFFFF | LoBus slot 4 |
| 0x50000000 | 0x5FFFFFFF | LoBus slot 5 |
| 0x60000000 | 0x6FFFFFFF | LoBus slot 6 |
| 0x70000000 | 0x7FFFFFFF | LoBus slot 7 |
| 0x80000000 | …          | Main RAM |

Unaligned word and half-word access are supported only in main RAM (addresses above 0x80000000). AMOs and reserved load/store are allowed to any properly-aligned address. All memory accesses are in-order and atomic.
