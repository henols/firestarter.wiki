<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Chip Database Fields

The CLI includes a chip database with 746 entries from 59 manufacturers. This page tells you what
each field of an entry means, and how to add or change an entry in your own override file.

## An entry

The database groups the entries by manufacturer. Each entry has this shape:

```json
{
  "part_number": "W27C512,W27E512",
  "pinout": "DIP28_27512",
  "support_status": "supported",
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
    "pulse_duration_us": 100,
    "protect_off_before": false,
    "protect_on_after": false,
    "infoic_page_size_raw": 0
  }
}
```

## Top-level fields

| Field | Meaning |
|---|---|
| `part_number` | The part number. A comma separates alternative part numbers of the same chip. You can give each of them on the command line. |
| `pinout` | The pin map of the chip. Refer to [Pin Maps](Pin-Maps). |
| `support_status` | `supported` (736 entries), `adapter-required` (9) or `protocol-not-implemented` (1). |
| `unsupported_reason` | A text that tells why the entry is not `supported`. |

The CLI refuses every chip command for an entry that is not `supported`. `info` and `search`
still show it.

`supported` means that the project expects the chip to work. It does not mean that somebody
tested it. Refer to [Testing Chips](Testing-Chips).

## electrical

| Field | Meaning |
|---|---|
| `pin_count` | 24, 28 or 32. |
| `size_bytes` | The size of the chip, in bytes. |
| `type` | `UV-EPROM`, `EEPROM`, `Flash/EEPROM` or `SRAM`. `EEPROM` and `Flash/EEPROM` are electrically erasable. |
| `vcc_mv` | The operating supply voltage, in millivolts. `info` shows it as `VCC`. |
| `vdd_mv` | The supply voltage for programming, in millivolts. The shield supplies 5 V only. `info` shows a warning when this value is higher. |
| `vpp_mv` | The programming voltage, in millivolts. |

`info` shows `vpp_mv` only for the protocols that use a programming voltage: `0x07`, `0x08`,
`0x0B` and `0x10`. On the 5 V protocols, the database value is the voltage of the write-protect
pin of the chip. The firmware does not use it as VPP.

Adjust the shield voltage to `vpp_mv` before you write a chip that needs it. Refer to
[Shield Revisions](Shield-Revisions).

## programming

| Field | Meaning |
|---|---|
| `algorithm` | The protocol number. The CLI refuses an entry with no `algorithm` or with 0. Refer to [Programming Protocols](Programming-Protocols). |
| `pulse_duration_us` | The program pulse, in microseconds. `write --pulse-us` changes it for one write. |
| `chip_id_check` | `true` when the chip can give a manufacturer and device ID. |
| `chip_id_value` | The ID that the chip must give. |
| `page_size` | The size of a write page, in bytes. |

`page_size` is on 45 entries: all 27 entries on protocol `0x05` and 18 entries on protocol `0x0D`.
A protocol `0x05` write needs it. The CLI refuses the write when it is not there. On protocol
`0x0D`, the firmware uses 64 bytes when the entry has no page size.

When `chip_id_check` is `true`, the firmware reads the ID of the chip before a write, and compares
it with `chip_id_value`. When the ID is different, the write stops. `-f` changes this stop to a
warning. When `chip_id_check` is `false`, no such check is possible.

The CLI stores `protect_off_before`, `protect_on_after` and `infoic_page_size_raw`, but it does
not use them.

## The Flags line of info

`firestarter info` shows a `Flags:` line. The CLI calculates it from two fields:

| Bit | Mask | Meaning | Source |
|---:|---|---|---|
| 4 | `0x00000010` | Electrically erasable | `type` is `EEPROM` or `Flash/EEPROM` |
| 5 | `0x00000020` | Gives a readable manufacturer and device ID | `chip_id_check` is `true` |

The CLI sets no other bits.

## Your override file

You can add entries, or change the shipped entries, in your own file:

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

Run `firestarter info <chip>` to make sure that the CLI uses your values.

An override file from 2.0.x does not load. The old fields `vcc`, `vdd`, `vpp` and
`pulse_duration` changed to `vcc_mv`, `vdd_mv`, `vpp_mv` and `pulse_duration_us`, with numbers
and no units. A missing field stops the CLI with an error.
