<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Chip Database

Each database entry gives the size, the voltages, the pin map and the programming protocol of
one chip.

`firestarter info <chip>` shows the entry of a chip. `firestarter info -c <chip>` prints it as
JSON.

An entry holds only facts about the chip. It has no support status. Tested chips are in
[Testing Chips](Testing-Chips).

## When the CLI refuses a chip

The CLI refuses a chip command only when the shield cannot do it. It calculates the reason from
the facts in the entry:

| Reason | `--force` |
|---|---|
| The entry has no programming protocol. | No effect |
| The programming voltage is more than 25 V. | No effect |
| CE, OE or an address line is on a socket pin that the shield cannot drive. The chip needs an adapter. | No effect |
| The pin map has too few address lines for the size of the chip. | No effect |
| The operating voltage is less than 4.5 V. The shield supplies 5 V. | Continues, with a warning |

`info` and `search` show all entries. When the CLI cannot program an entry, `info` shows the
reason on the `Cannot program:` line.

## Programming protocols

The protocol tells the firmware how to write, erase and identify the chip. `info` shows it on the
`Protocol:` line.

| Protocol | Chip family | Examples | Programming voltage |
|---|---|---|---|
| `0x05` | Page-write flash | AT29C010A, W29C020, SST29EE010 | None |
| `0x06` | NOR flash with an unlock sequence | AM29F040, SST39SF040, W49F002 | None |
| `0x07` | 28-pin EPROM | 2764, 27C256, 27C512, W27C512 | VPP |
| `0x08` | 32-pin EPROM | 27C010, 27C020, 27C040, 27C080 | VPP |
| `0x0B` | 24-pin EPROM | 2716, 2732, 27C16 | VPE |
| `0x0D` | Parallel EEPROM | AT28C16, AT28C64, AT28C256, AT28C010 | None |
| `0x10` | Intel flash | 28F256, 28F512, 28F010, 28F020 | VPE |
| `0x27`, `0x28`, `0x29`, `0x0E` | SRAM, FRAM and NVRAM | 6116, 6264, 62256, FM1608, DS1225, DS1245 | None |

On a protocol with no programming voltage, the firmware never switches on the high voltage.

- **`0x05`**: the chip erases each page when it writes it. `erase` sends the software
  chip-erase sequence. It needs firmware 3.2.2 or later. A write needs the page size of the chip.
- **`0x06`**: `write` erases the chip before the write.
- **`0x07`** and **`0x08`**: VPP goes to pin 1 or to /OE, one byte at a time, with a check of each
  byte. Some electrically erasable chips, for example the W27C512, also use `0x07`. `erase`
  erases them.
- **`0x0B`**: the chip gets VPE directly. A 2716-type chip needs a Rev 2.2 or later shield.
- **`0x0D`**: the chip writes a page at a time. The write unlocks the software data protection
  first. `erase` sends the software chip-erase sequence.
- **`0x10`**: the chip gets VPE on pin 1 for a write or an erase.
- **SRAM, FRAM and NVRAM**: these chips read and write like memory. They have no erase and no
  blank state.

The firmware side of each protocol is in
[PROTOCOLS.md](https://github.com/henols/firestarter_fw/blob/main/PROTOCOLS.md) in the firmware
repository.

## An entry

The database groups the entries by manufacturer. Each entry has this shape:

```json
{
  "part_number": "W27C512,W27E512",
  "pinout": "DIP28_27512",
  "electrical": {
    "pin_count": 28,
    "size_bytes": 65536,
    "type": "EEPROM",
    "vcc_mv": 5000,
    "vdd_mv": 5000,
    "vpp_mv": 12000
  },
  "programming": {
    "algorithm": 7,
    "chip_id_check": true,
    "chip_id_value": "0x0000da08",
    "pulse_duration_us": 100
  }
}
```

| Field | Meaning |
|---|---|
| `part_number` | The part number. A comma separates alternative part numbers of the same chip. Each one works on the command line. |
| `pinout` | The pin map of the chip. Refer to [Pin Maps](Pin-Maps). |
| `electrical.pin_count` | 24, 28 or 32. |
| `electrical.size_bytes` | The size of the chip, in bytes. |
| `electrical.type` | `UV-EPROM`, `EEPROM`, `Flash/EEPROM` or `SRAM`. `EEPROM` and `Flash/EEPROM` are electrically erasable. |
| `electrical.vcc_mv` | The operating supply voltage, in millivolts. |
| `electrical.vdd_mv` | The supply voltage for programming. The shield supplies 5 V only. `info` shows a warning when this value is higher. |
| `electrical.vpp_mv` | The programming voltage, in millivolts. Only an entry with a programming voltage (protocols `0x07`, `0x08`, `0x0B` and `0x10`) and a VPP pin has it. Adjust the shield to it before a write. |
| `programming.algorithm` | The protocol number. |
| `programming.pulse_duration_us` | The program pulse, in microseconds. `write --pulse-us` changes it for one write. |
| `programming.chip_id_check` | `true` when the chip can give a manufacturer and device ID. |
| `programming.chip_id_value` | The ID that the chip must give. |
| `programming.page_size` | The size of a write page, in bytes. Protocol `0x05` needs it. |

When `chip_id_check` is `true`, the firmware reads the ID of the chip before a write and compares
it with `chip_id_value`. When the ID is different, the write stops. `-f` changes this stop to a
warning.

The `Flags:` line of `info` comes from two fields: `0x10` means that the chip is electrically
erasable, and `0x20` means that it gives a readable ID.

## Your override file

Add entries, or change the shipped entries, in:

```
~/.firestarter/database.json
```

If you set the environment variable `FIRESTARTER_CONFIG_DIR`, the CLI uses that directory in
place of `~/.firestarter`.

The file has the same shape as the shipped database: a manufacturer name, then a list of entries.

- **To add a chip**, give a full entry with all the fields above, under a new or an existing
  manufacturer.
- **To change a shipped chip**, give an entry under the same manufacturer, with a `name` field
  that is the same as the shipped `part_number`. Each top-level field in your entry replaces the
  shipped field. A field such as `electrical` replaces the full group, so give all of its fields.

This example sets a VPP of 13 V for the W27C512:

```json
{
  "WINBOND": [
    {
      "name": "W27C512,W27E512",
      "electrical": {
        "pin_count": 28,
        "size_bytes": 65536,
        "type": "EEPROM",
        "vcc_mv": 5000,
        "vdd_mv": 5000,
        "vpp_mv": 13000
      }
    }
  ]
}
```

A missing field stops the CLI with an error. An override file from 2.0.x does not load: the old
fields `vcc`, `vdd`, `vpp` and `pulse_duration` are now `vcc_mv`, `vdd_mv`, `vpp_mv` and
`pulse_duration_us`, with numbers and no units.
