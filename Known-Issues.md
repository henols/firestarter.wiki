<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Known Issues

This page lists open problems that you can find before you start. It is a snapshot of the open
issues on 2026-09-27, for release 3.1.0. The tracker has the current state:

- [All open issues](https://github.com/henols/firestarter/issues)
- [Open chip test reports](https://github.com/henols/firestarter/issues?q=is%3Aissue+is%3Aopen+label%3Adev-test)

If your chip does not work and it is not on this page, report it. Refer to
[Contributing](Contributing).

## Chips

| Chip | Problem | Issues |
|---|---|---|
| AT28C256 | The write fails. | [#21](https://github.com/henols/firestarter/issues/21), [#11](https://github.com/henols/firestarter/issues/11) |
| AT28C family | No command enables or disables the write protection. | [#12](https://github.com/henols/firestarter/issues/12) |
| SST39SF040 | The test stops at a different address in each run. | [#86](https://github.com/henols/firestarter/issues/86), [#90](https://github.com/henols/firestarter/issues/90) |
| AE29F2008 | `erase` refuses the chip. | [#62](https://github.com/henols/firestarter/issues/62) |
| TMS27C010A | The write fails. | [#14](https://github.com/henols/firestarter/issues/14) |
| 62256 | The reads do not agree from run to run. | [#83](https://github.com/henols/firestarter/issues/83) |
| MBM27128, MBM27C1000, MBM27C4001 | The test fails. The database entries got corrections. | [#71](https://github.com/henols/firestarter/issues/71), [#70](https://github.com/henols/firestarter/issues/70), [#66](https://github.com/henols/firestarter/issues/66) |
| M27C512, M27C1001, W27E257 | The test fails, or the result is not clear. | [#28](https://github.com/henols/firestarter/issues/28), [#31](https://github.com/henols/firestarter/issues/31), [#23](https://github.com/henols/firestarter/issues/23) |
| TMM27128AD | The chip is not in the database. | [#73](https://github.com/henols/firestarter/issues/73) |
| 24-pin 5 V EEPROMs on `DIP24_2816` (X2816A, CAT28C16A, AM28C16A, 2804, 2816 and others) | The write fails verification. `erase` reports success but does not erase the chip, and it stores bytes in it. | Fixed in 3.1.0b6 |

## AT28C EEPROMs

The 28C EEPROMs use protocol `0x0D`. No chip on this protocol is in the validated list. Each write unlocks the software data protection automatically.
`write --skip-sdp-unlock` stops that unlock. No command turns the protection on or off by itself.

## Pre-release 3.1.0b6: overrides with `name`

In 3.1.0b6, an entry in `~/.firestarter/database.json` that names a shipped chip in `name` does
not replace the shipped entry. The CLI adds it as a second entry and uses the shipped entry. To
work around it, put the shipped part number in `part_number` in your entry. `info -c` prints
entries in that form. 3.1.0 is not affected. The next pre-release has the fix.

## 24-pin 5 V EEPROMs

In 3.1.0 and 3.1.0b5, the ten supported chips on the `DIP24_2816` pin map do not work:

- A write fails verification. The tool sends 64-byte pages, but these chips accept one byte in
  each write cycle.
- **Do not use `erase` on these chips.** They have no erase command. The erase stores bytes in the
  chip as data and then reports success.

To clear such a chip, write a file of `0xFF` bytes to it. Pre-release 3.1.0b6 writes these chips
one byte at a time and refuses `erase` for them. It also makes AT28C04, AT28C16, 28C04A, 28C16A
and UPD28C04 supported. Refer to the
[CHANGELOG](https://github.com/henols/firestarter/blob/main/CHANGELOG.md).

## AE29F2008 and other page-write flash

`firestarter erase` refuses each protocol `0x05` chip with `Erase not supported for <chip>`.
These chips erase each page when they write it, so a write does not need an erase first.
AE29F2008 is in the validated list: the write, the read and the compare work.

AE29F2008 and W29C020 are the same silicon with two names. A result for one applies to the other.

## Shield and firmware install

- **Rev 0 and Rev 1 shields**: some large chips can be difficult to program, because VPP and
  address lines share control lines. Refer to [Shield Revisions](Shield-Revisions) and
  [#4](https://github.com/henols/firestarter/issues/4).
- **`fw -f` does not skip the avrdude signature check.** A 328PB clone whose bootloader reports an
  ATmega328P signature cannot get the firmware with `-f`.
  [#95](https://github.com/henols/firestarter/issues/95) asks for this.

## Protocols with no validated chip

No chip on these protocols is in the validated list: `0x0B` (24-pin EPROMs), `0x0D` (28C
EEPROMs), `0x10` (Intel flash), and the SRAM and NVRAM protocols `0x0E`, `0x27` and `0x29`. These
chips can work, but nobody has shown it. If you have one, a test report helps. Refer to
[Testing Chips](Testing-Chips).
