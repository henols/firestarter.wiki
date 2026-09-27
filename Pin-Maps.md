<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Pin Maps

This page gives the pin layout of each chip family that Firestarter operates. Each chip in the
database has one pin map. `firestarter info <chip>` shows the pin map of a chip and draws its
package.

The tables come from `pinouts.json` in the CLI. The two columns show the two sides of the chip
package, so pin 1 is opposite the last pin. A signal name with `/` is active low. `—` is a pin
with no signal.

## Put the chip in the socket

1. Find pin 1 of the chip. A notch or a dot on the package marks the pin 1 end.
2. Point pin 1 of the chip to the same end as pin 1 of the 32-pin socket.
3. Put a 28-pin chip or a 24-pin chip in the end of the socket that is away from socket pin 1.

| Chip | Chip pin 1 is at | Empty socket pins |
|---|---|---|
| 32-pin | Socket pin 1 | None |
| 28-pin | Socket pin 3 | 1, 2, 31, 32 |
| 24-pin | Socket pin 5 | 1 to 4, 29 to 32 |

## High voltage

**WARNING: Adjust the programming voltage and set the jumpers before you write a chip. Refer to
[Shield Revisions](Shield-Revisions).**

- Some 24-pin UV-EPROMs use a VPP of up to 25 V. The VPP value comes from the chip in the
  database, not from the pin map. `firestarter info <chip>` shows it.
- A pin map with no VPP pin never gets a programming voltage on the chip.
- Pin 21 of a 24-pin chip is not the same signal on each family. On the 2716 and 2532 layouts it
  is VPP. On the 5 V EEPROM and SRAM layouts it is /WE. The two layouts are otherwise the same,
  so Firestarter selects the pin map from the part number, not from the pin count.

## Summary

| Pin map | Pins | Database entries | VPP pin | Chip pin 1 |
|---|---:|---:|---|---|
| `DIP24_2716` | 24 | 15 | pin 21 | A7 |
| `DIP24_2532` | 24 | 1 | pin 21 | A7 |
| `DIP24_2732` | 24 | 16 | pin 20 | A7 |
| `DIP24_2816` | 24 | 19 | none | A7 |
| `DIP24_6116` | 24 | 7 | none | A7 |
| `DIP28_2764` | 28 | 58 | pin 1 | VPP |
| `DIP28_27256` | 28 | 67 | pin 1 | VPP |
| `DIP28_27512` | 28 | 45 | pin 22 | A15 |
| `DIP28_28C64` | 28 | 35 | none | NC |
| `DIP28_28C256` | 28 | 30 | none | A14 |
| `DIP28_JEDEC_SRAM_8K` | 28 | 14 | none | NC |
| `DIP32_STD` | 32 | 70 | pin 1 | VPP |
| `DIP32_27C020` | 32 | 88 | pin 1 | VPP |
| `DIP32_27C801` | 32 | 8 | pin 24 | A19 |
| `DIP32_SST39SF040` | 32 | 255 | none | A18 |
| `DIP32_28C512_EEPROM` | 32 | 18 | none | — |

## The pin maps

### `DIP24_2716`

JEDEC 2716, 2 KB 24-pin UV-EPROM.

Database entries: 15. VPP: pin 21.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A7 | 24 | VCC |
| 2 | A6 | 23 | A8 |
| 3 | A5 | 22 | A9 |
| 4 | A4 | 21 | VPP |
| 5 | A3 | 20 | /OE |
| 6 | A2 | 19 | A10 |
| 7 | A1 | 18 | /CE |
| 8 | A0 | 17 | D7 |
| 9 | D0 | 16 | D6 |
| 10 | D1 | 15 | D5 |
| 11 | D2 | 14 | D4 |
| 12 | GND | 13 | D3 |

### `DIP24_2532`

TI 2532, 4 KB 24-pin UV-EPROM. This layout is not the JEDEC 2732 layout.

Database entries: 1. VPP: pin 21.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A7 | 24 | VCC |
| 2 | A6 | 23 | A8 |
| 3 | A5 | 22 | A9 |
| 4 | A4 | 21 | VPP |
| 5 | A3 | 20 | /CE |
| 6 | A2 | 19 | A10 |
| 7 | A1 | 18 | A11 |
| 8 | A0 | 17 | D7 |
| 9 | D0 | 16 | D6 |
| 10 | D1 | 15 | D5 |
| 11 | D2 | 14 | D4 |
| 12 | GND | 13 | D3 |

### `DIP24_2732`

JEDEC 2732, 4 KB 24-pin UV-EPROM. VPP is on /OE.

Database entries: 16. VPP: pin 20.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A7 | 24 | VCC |
| 2 | A6 | 23 | A8 |
| 3 | A5 | 22 | A9 |
| 4 | A4 | 21 | A11 |
| 5 | A3 | 20 | /OE, VPP |
| 6 | A2 | 19 | A10 |
| 7 | A1 | 18 | /CE |
| 8 | A0 | 17 | D7 |
| 9 | D0 | 16 | D6 |
| 10 | D1 | 15 | D5 |
| 11 | D2 | 14 | D4 |
| 12 | GND | 13 | D3 |

### `DIP24_2816`

24-pin 5 V EEPROM, AT28C16 and AT28C04 family.

Database entries: 19. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A7 | 24 | VCC |
| 2 | A6 | 23 | A8 |
| 3 | A5 | 22 | A9 |
| 4 | A4 | 21 | /WE |
| 5 | A3 | 20 | /OE |
| 6 | A2 | 19 | A10 |
| 7 | A1 | 18 | /CE |
| 8 | A0 | 17 | D7 |
| 9 | D0 | 16 | D6 |
| 10 | D1 | 15 | D5 |
| 11 | D2 | 14 | D4 |
| 12 | GND | 13 | D3 |

### `DIP24_6116`

24-pin 5 V SRAM, 6116 family.

Database entries: 7. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A7 | 24 | VCC |
| 2 | A6 | 23 | A8 |
| 3 | A5 | 22 | A9 |
| 4 | A4 | 21 | /WE |
| 5 | A3 | 20 | /OE |
| 6 | A2 | 19 | A10 |
| 7 | A1 | 18 | /CE |
| 8 | A0 | 17 | D7 |
| 9 | D0 | 16 | D6 |
| 10 | D1 | 15 | D5 |
| 11 | D2 | 14 | D4 |
| 12 | GND | 13 | D3 |

### `DIP28_2764`

JEDEC 2764 and 27128, 28-pin UV-EPROM.

Database entries: 58. VPP: pin 1.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | VPP | 28 | VCC |
| 2 | A12 | 27 | /PGM |
| 3 | A7 | 26 | A13 or NC |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP28_27256`

JEDEC 27256, 28-pin UV-EPROM.

Database entries: 67. VPP: pin 1.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | VPP | 28 | VCC |
| 2 | A12 | 27 | A14 |
| 3 | A7 | 26 | A13 |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP28_27512`

JEDEC 27512, 28-pin UV-EPROM. VPP is on /OE.

Database entries: 45. VPP: pin 22.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A15 | 28 | VCC |
| 2 | A12 | 27 | A14 |
| 3 | A7 | 26 | A13 |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE, VPP |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP28_28C64`

28-pin 5 V EEPROM, 8 KB, 28C64 family.

Database entries: 35. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | NC | 28 | VCC |
| 2 | A12 | 27 | /WE |
| 3 | A7 | 26 | NC |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP28_28C256`

28-pin 5 V EEPROM, 28C256 family.

Database entries: 30. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A14 | 28 | VCC |
| 2 | A12 | 27 | /WE |
| 3 | A7 | 26 | A13 |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP28_JEDEC_SRAM_8K`

28-pin SRAM and FRAM, 8 KB, 6264 and FM1608 family.

Database entries: 14. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | NC | 28 | VCC |
| 2 | A12 | 27 | /WE |
| 3 | A7 | 26 | NC |
| 4 | A6 | 25 | A8 |
| 5 | A5 | 24 | A9 |
| 6 | A4 | 23 | A11 |
| 7 | A3 | 22 | /OE |
| 8 | A2 | 21 | A10 |
| 9 | A1 | 20 | /CE |
| 10 | A0 | 19 | D7 |
| 11 | D0 | 18 | D6 |
| 12 | D1 | 17 | D5 |
| 13 | D2 | 16 | D4 |
| 14 | GND | 15 | D3 |

### `DIP32_STD`

JEDEC 32-pin UV-EPROM, 27C040 family.

Database entries: 70. VPP: pin 1.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | VPP | 32 | VCC |
| 2 | A16 | 31 | A18 |
| 3 | A15 | 30 | A17 |
| 4 | A12 | 29 | A14 |
| 5 | A7 | 28 | A13 |
| 6 | A6 | 27 | A8 |
| 7 | A5 | 26 | A9 |
| 8 | A4 | 25 | A11 |
| 9 | A3 | 24 | /OE |
| 10 | A2 | 23 | A10 |
| 11 | A1 | 22 | /CE |
| 12 | A0 | 21 | D7 |
| 13 | D0 | 20 | D6 |
| 14 | D1 | 19 | D5 |
| 15 | D2 | 18 | D4 |
| 16 | GND | 17 | D3 |

### `DIP32_27C020`

JEDEC 32-pin UV-EPROM up to 256 KB, 27C010 and 27C020 family. /PGM is on pin 31.

Database entries: 88. VPP: pin 1.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | VPP | 32 | VCC |
| 2 | A16 | 31 | /PGM |
| 3 | A15 | 30 | A17 |
| 4 | A12 | 29 | A14 |
| 5 | A7 | 28 | A13 |
| 6 | A6 | 27 | A8 |
| 7 | A5 | 26 | A9 |
| 8 | A4 | 25 | A11 |
| 9 | A3 | 24 | /OE |
| 10 | A2 | 23 | A10 |
| 11 | A1 | 22 | /CE |
| 12 | A0 | 21 | D7 |
| 13 | D0 | 20 | D6 |
| 14 | D1 | 19 | D5 |
| 15 | D2 | 18 | D4 |
| 16 | GND | 17 | D3 |

### `DIP32_27C801`

JEDEC 32-pin UV-EPROM, 1 MB, 27C080 and M27C801 family. A19 is on pin 1. VPP is on /OE.

Database entries: 8. VPP: pin 24.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A19 | 32 | VCC |
| 2 | A16 | 31 | A18 |
| 3 | A15 | 30 | A17 |
| 4 | A12 | 29 | A14 |
| 5 | A7 | 28 | A13 |
| 6 | A6 | 27 | A8 |
| 7 | A5 | 26 | A9 |
| 8 | A4 | 25 | A11 |
| 9 | A3 | 24 | /OE, VPP |
| 10 | A2 | 23 | A10 |
| 11 | A1 | 22 | /CE |
| 12 | A0 | 21 | D7 |
| 13 | D0 | 20 | D6 |
| 14 | D1 | 19 | D5 |
| 15 | D2 | 18 | D4 |
| 16 | GND | 17 | D3 |

### `DIP32_SST39SF040`

32-pin 5 V flash, SST39SF040 and AM29F040 family.

Database entries: 255. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | A18 | 32 | VCC |
| 2 | A16 | 31 | /WE |
| 3 | A15 | 30 | A17 |
| 4 | A12 | 29 | A14 |
| 5 | A7 | 28 | A13 |
| 6 | A6 | 27 | A8 |
| 7 | A5 | 26 | A9 |
| 8 | A4 | 25 | A11 |
| 9 | A3 | 24 | /OE |
| 10 | A2 | 23 | A10 |
| 11 | A1 | 22 | /CE |
| 12 | A0 | 21 | D7 |
| 13 | D0 | 20 | D6 |
| 14 | D1 | 19 | D5 |
| 15 | D2 | 18 | D4 |
| 16 | GND | 17 | D3 |

### `DIP32_28C512_EEPROM`

32-pin 5 V EEPROM, 64 KB, 28C512 family.

Database entries: 18. VPP: none. The chip uses 5 V only.

| Pin | Signal | Pin | Signal |
|---:|---|---:|---|
| 1 | — | 32 | VCC |
| 2 | — | 31 | — |
| 3 | A15 | 30 | /WE |
| 4 | A12 | 29 | A14 |
| 5 | A7 | 28 | A13 |
| 6 | A6 | 27 | A8 |
| 7 | A5 | 26 | A9 |
| 8 | A4 | 25 | A11 |
| 9 | A3 | 24 | /OE |
| 10 | A2 | 23 | A10 |
| 11 | A1 | 22 | /CE |
| 12 | A0 | 21 | D7 |
| 13 | D0 | 20 | D6 |
| 14 | D1 | 19 | D5 |
| 15 | D2 | 18 | D4 |
| 16 | GND | 17 | D3 |

## 24-pin chips in the 32-pin socket

A 24-pin chip sits at the end of the socket that is away from socket pin 1. Pin N of the chip is
at socket pin N + 4:

| Chip pins | Socket pins | Note |
|---|---|---|
| 1 to 12 | 5 to 16 | |
| 13 to 20 | 17 to 24 | |
| 21 | 25 | The A11 line of the shield. The pin map tells the CLI what this pin carries. |
| 22 and 23 | 26 and 27 | |
| 24 (VCC) | 28 | On Rev 0 and Rev 1, JP1 at 5 V connects socket pin 28 to 5 V. |

Chip pin 21 is at socket pin 25. It is not at the D7 line. On the `DIP24_2816` and `DIP24_6116`
pin maps, the CLI uses that line as /WE.

## 24-pin EEPROMs marked adapter-required

The `DIP24_2816` pin map has 19 database entries. Ten have the status `supported`, and they go
directly in the socket. Nine have the status `adapter-required`: the AT28C04 and AT28C16
families, the 28C04A and 28C16A families, and the UPD28C04.

**Firestarter 3.1.0 refuses every chip command for a chip with the status `adapter-required`.**
`info` and `search` still show these chips. The reason text of these entries names the
`DIP24_2716` pin map, where pin 21 is VPP. These chips now use the `DIP24_2816` pin map, where
pin 21 is /WE.

**CAUTION: On a Rev 2.2 or Rev 2.3 shield, do not fit the JP4 jumper on the 24-pin pole for a
24-pin EEPROM or SRAM.** That pole connects socket pin 1 to socket pin 25, the /WE pin of these
chips.

## Shield internals

The Arduino pins, the analog inputs and the control register of the shield are in
[PINOUTS.md](https://github.com/henols/firestarter_fw/blob/main/PINOUTS.md) in the firmware
repository.
