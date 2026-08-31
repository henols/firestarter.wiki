# Protocol Flags

Each chip carries a 32-bit `flags` value describing what the part can do. Most
bits have a known meaning; a few appear in real chip data with no definition
available, and those are marked unknown rather than guessed at.

| Bit | Mask | Meaning |
|---:|---|---|
| 1 | `0x00000002` | Package pin numbering is reversed |
| 3 | `0x00000008` | Unknown — no definition available |
| 4 | `0x00000010` | Can be erased electrically |
| 5 | `0x00000020` | Has a readable manufacturer and device ID |
| 6 | `0x00000040` | Unknown — no definition available |
| 7 | `0x00000080` | Unknown — no definition available |
| 12 | `0x00001000` | Has a data memory offset |
| 13 | `0x00002000` | Data bus width: clear = 8-bit, set = 16-bit |
| 14 | `0x00004000` | Turn protection off before the operation |
| 15 | `0x00008000` | Turn protection on after the operation |
| 18 | `0x00040000` | Lock bit is write-only |
| 19 | `0x00080000` | Has calibration data |
| 20–21 | `0x00300000` | Programming support level |

Bits 3, 6 and 7 occur in real chip data. Older documentation guessed at their
meaning from the chips they appeared on; those guesses were never confirmed and
are not repeated here.

Bits 14 and 15 are decoded into the database but nothing in Firestarter
currently reads them — see [Chip Database Fields](Chip-Database-Fields).

**5 V EEPROMs never receive a high voltage**, whatever their flags say. Some
arrive tagged as UV-EPROMs; those are corrected before they reach the firmware,
and the handler that drives them never engages the VPP regulator. See
[Pin Maps](Pin-Maps).

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
