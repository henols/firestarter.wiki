# Protocol ID

Every chip in the database carries a protocol ID. It is the single value that
decides how the firmware drives that chip — which voltages, which sequence,
which timing. If you want to know what Firestarter will actually do with a
part, this is the field that tells you.

The full behaviour behind each one is in [Programming Protocols](Programming-Protocols).

---

## Supported protocols

<!-- firestarter-claims-begin -->
| Protocol ID | Algorithm |
|---|---|
| `0x05` | **Flash, AMD standard** — AMD and Fujitsu 5 V page-write flash |
| `0x06` | **Flash, AMD alternate** — Winbond and SST flash using the AMD unlock sequence, 5 V |
| `0x07` | **EPROM standard** — 28-pin UV-EPROM. Some EEPROMs arrive tagged here and are corrected to `0x0D` |
| `0x08` | **EPROM quick** — 32-pin UV-EPROM: 27C010, 27C020, 27C040 |
| `0x0B` | **EPROM legacy** — 24-pin UV-EPROM: 2716, 2732 |
| `0x0D` | **EEPROM with polling** — 28 and 32-pin 5 V EEPROM, 28C series, DQ7 polling. The family has a standalone software chip erase, advertised for all 84 chips in the bucket — **proven in software and not yet validated on silicon** |
| `0x0E` | **SRAM, 32-pin** |
| `0x10` | **Flash, Intel** — Intel 28F parallel flash, 12 V VPP with a command register |
| `0x27` | **SRAM, 24-pin** — 6116 family |
| `0x28` | **SRAM, 28-pin** |
| `0x29` | **SRAM, 512K and 1M, 32-pin** |
<!-- firestarter-claims-end -->

---

## Not supported

These protocol IDs exist in the upstream chip data but no chip using them can be
programmed on this hardware:

| Protocol ID | Why not |
|---|---|
| `0x11` | Intel firmware hub — a 4-wire serial bus at 3.3 V, not a parallel interface |
| `0x2A`, `0x2C` | GAL logic devices, not memory |
| `0x2E` | PIC32 microcontrollers, not memory |
| `0x35` | ITE embedded controllers, and not available in a DIP package |

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
