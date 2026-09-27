<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Programming Protocols

Each chip in the database has a protocol number. The protocol tells the firmware how to write,
erase and identify the chip: which voltage, which sequence of commands, and which timing. You do
not select the protocol. The database gives it for the part number that you use.

`firestarter info <chip>` shows the protocol of a chip, for example
`Protocol: EPROM - 28-pin UV/EE, 13V VPP (ID: 0x07)`.

For developers, the firmware repository describes each protocol in
[PROTOCOLS.md](https://github.com/henols/firestarter_fw/blob/main/PROTOCOLS.md).

## The protocols

| Protocol | Chip family | Examples | Pins | Chips | VPP |
|---|---|---|---|---:|---|
| `0x05` | Page-write flash | AT29C010A, W29C020, SST29EE010, AE29F2008 | 28, 32 | 27 | None, 5 V |
| `0x06` | NOR flash with an unlock sequence | AM29F040, SST39SF040, W49F002 | 32 | 190 | None, 5 V |
| `0x07` | 28-pin EPROM | 2764, 27C256, 27C512, W27C512 | 28 | 170 | 12 V to 21 V |
| `0x08` | 32-pin EPROM | 27C010, 27C020, 27C040, 27C080 | 32 | 127 | 12 V to 13 V |
| `0x0B` | 24-pin EPROM | 2716, 2732, 27C16 | 24 | 32 | 12 V to 25 V |
| `0x0D` | Parallel EEPROM | AT28C16, AT28C64, AT28C256, AT28C010 | 24, 28, 32 | 84 | None, 5 V |
| `0x10` | Intel flash | 28F256, 28F512, 28F010, 28F020 | 32 | 39 | 12 V |
| `0x27` | 24-pin SRAM | 6116 | 24 | 2 | None, 5 V |
| `0x28` | 28-pin SRAM, FRAM and NVRAM | 6264, 62256, FM1608, DS1225 | 24, 28 | 34 | None, 5 V |
| `0x0E` | 32-pin NVRAM | DS1245, DS1249, M48Z128 | 32 | 20 | None, 5 V |
| `0x29` | 32-pin SRAM and NVRAM | 628128, 62512, DS1245 | 32 | 20 | None, 5 V |

The VPP column gives the range of the VPP values in the database. `info` shows the value for each
chip. On a 5 V protocol, the firmware never switches on the programming voltage.

## Notes on each protocol

- **`0x05`**: the chip erases each page when it writes it. So there is no separate erase, and
  `erase` refuses these chips. The database gives the page size of each chip.
- **`0x06`**: the most common type of parallel flash. `write` erases the chip before the write.
- **`0x07`**: VPP goes to pin 1 or to /OE, one byte at a time, with a check of each byte. Some
  electrically erasable chips, for example the W27C512 and the SST27SF512, also use this protocol.
  `erase` erases them.
- **`0x08`**: the same method on 32-pin chips. 126 of the 127 chips are larger than 64 KB. On a
  Rev 0 or Rev 1 shield, this is important. Refer to [Shield Revisions](Shield-Revisions).
- **`0x0B`**: the chip gets VPE directly. Adjust VPE to the value of your chip. A 2716-type chip
  needs a Rev 2.2 or later shield. Firestarter has no programming mode for the TI 2532.
- **`0x0D`**: the chip writes a page at a time and tells when it is ready. The write unlocks the
  software data protection first. `erase` sends the software chip-erase sequence. Nine 24-pin
  chips have the status `adapter-required`. Refer to [Pin Maps](Pin-Maps).
- **`0x10`**: the chip gets VPE on pin 1 for a write or an erase. Adjust VPE to 12 V.
- **SRAM, FRAM and NVRAM**: these chips read and write like memory. They have no programming
  voltage, no erase and no blank state.

## Which protocols have a validated chip

A validated chip passed a `dev test` run on real hardware. The list is in
[VALIDATED-EPROMS.md](https://github.com/henols/firestarter/blob/main/VALIDATED-EPROMS.md).

| Protocol | Validated chips |
|---|---|
| `0x05` | AE29F2008, W29C020, W29C040 |
| `0x06` | SST39SF020 |
| `0x07` | SST27SF512, W27C512, TMS27C512 |
| `0x08` | W27E020, W27C040, MX27C4000 |
| `0x28` | FM1608 |
| `0x0B`, `0x0D`, `0x10`, `0x27`, `0x0E`, `0x29` | None |

A validated chip is evidence for that chip, its pin map and its programming method. Other chips
on the same protocol can work, but nobody has shown it. To test a chip, refer to
[Testing Chips](Testing-Chips).

## Unsupported devices

The database holds only parallel memory chips in DIP packages. These device types are not in it:

- Firmware hub flash, which uses a 4-wire serial bus at 3.3 V.
- GAL logic devices.
- PIC32 microcontrollers and ITE embedded controllers.

One chip in the database has a protocol that the firmware does not have: the Xicor X88C64. It
has the status `protocol-not-implemented`.

The capability flags of each chip are in [Chip Database Fields](Chip-Database-Fields).
