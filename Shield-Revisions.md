<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Shield Revisions

This page tells you how the RURP shield revisions are different, how to set the jumpers, and how
to adjust the programming voltage.

## The revisions

| Revision | Jumpers | `firestarter hw` shows | Notes |
|---|---|---|---|
| Rev 0 | JP1, JP2, JP3 | `Rev 0` | Cannot measure VPP or VPE. |
| Rev 1 | JP1, JP2, JP3 | `Rev 1` | |
| Rev 2.0 | JP4 with 2 positions, JP5 | `Rev 2.0-class` | |
| Rev 2.1 | JP4 with 2 positions, JP5 | `Rev 2.0-class` | |
| Rev 2.2 | JP4 with 3 positions, JP5 | `Rev 2.0-class` | |
| Rev 2.3 | JP4 with 3 positions, JP5 | `Rev 2.3` or `Rev 2.0-class` | |

Rev 2.2 has the same JP4 as Rev 2.3, but the firmware detects it as Rev 2.0-class. The
revisions in the Rev 2.0-class group operate the chip in the same way.

## Jumper settings

`firestarter info <chip>` shows the jumper settings for the chip, for each revision group. It also
draws the jumper header and marks the jumper that the chip needs. The shield cannot sense its
jumpers, so `info` always shows all revision groups. Use the group of your shield.

```bash
firestarter info <chip>
```

### Rev 0 and Rev 1

| Jumper | What it connects | Setting |
|---|---|---|
| JP1 | Socket pin 28 to A13 or to 5 V | 5 V for 24-pin chips. A13 for 28-pin and 32-pin chips. |
| JP2 | Socket pin 30 to 5 V or to A17 | 5 V for 28-pin chips. A17 for 32-pin chips. |
| JP3 | The pin-1 VPP switch to socket pin 3 (`28pin`) or socket pin 1 (`32pin`) | `28pin` or `32pin` for a chip with VPP on pin 1. No jumper for other chips. |

Rev 0 and Rev 1 cannot connect VPP to pin 21 of a 24-pin chip. Use a Rev 2.2 or later shield to
program a 2716-type chip.

### Rev 2.0 and Rev 2.1

JP4 has two positions. The silkscreen reads "Only for ROMs with VPP on P1".

- **Closed**: for a 28-pin chip with VPP on pin 1, for example a 2764 or a 27256.
- **Open**: for all other chips.

The Closed setting comes from the schematic. It is not measured on a Rev 2.0 board. These
revisions cannot connect VPP to pin 21 of a 24-pin chip.

### Rev 2.2 and Rev 2.3

JP4 has three pads. The square common pad is at the corner.

- **28-pin pole, toward the ZIF socket**: for a 28-pin chip with VPP on pin 1.
- **24-pin pole, toward the board edge**: for a 24-pin chip with VPP on pin 21, for example a 2716.
- **No jumper**: for all other chips.

**CAUTION: The 24-pin pole connects socket pin 1 to socket pin 25. On a 28-pin or 32-pin chip,
socket pin 25 is a signal pin. Remove the jumper for these chips.**

### JP5 on Rev 2.x

JP5 is a solder jumper. It is bridged when the shield is new. It connects socket pin 1 to the
pin-1 VPP switch. The silkscreen reads "Cut for ROMs with A19 on P1".

- Keep JP5 bridged for a 32-pin chip with VPP on pin 1.
- Cut JP5 for a chip with address line A19 on pin 1, for example the 27C080 and M27C801.

**WARNING: If JP5 is bridged, a write or an erase puts the programming voltage on A19 of these
chips. The chip can be damaged.** `write` and `erase` ask you to confirm that JP5 is cut.

## Adjust the programming voltage

The shield has one regulator with a potentiometer. Its output is VPE. VPP is VPE through a drop
resistor, at about 13 V. You adjust both with the same potentiometer.

| Chip | Rail on the chip | Command to measure it |
|---|---|---|
| 28-pin and 32-pin UV-EPROMs (protocols `0x07` and `0x08`) | VPP | `firestarter vpp` |
| 24-pin UV-EPROMs (protocol `0x0B`) and Intel flash (protocol `0x10`) | VPE | `firestarter vpe` |
| A chip with a VPP above 17.38 V | VPE | `firestarter vpe` |

The steps to adjust the voltage are in
[Prepare the programmer](Reading-Chips#prepare-the-programmer). The `vpp` and `vpe` commands do
not connect the rail to the socket.

Before a write, the firmware measures the voltage. If it is more than 3 % or 500 mV (the larger
of the two) above the chip value, the write stops. `-f` changes this stop to a warning. If it is
less than 95 % of the chip value, the firmware shows a warning and continues.

### Voltage limits

- The dropped VPP is about 13 V. It is for the 28-pin and 32-pin UV-EPROMs.
- The database has VPP values up to 25 V, for some 24-pin UV-EPROMs. These chips get VPE directly.
  If your shield cannot reach the value, the firmware shows a low-voltage warning.
- A Rev 0 shield cannot measure the rails. The firmware skips the VPP check and shows a warning.

If your board has different resistors in the voltage divider, set their values. The firmware uses them
to calculate the voltage:

```bash
firestarter config --r16 <ohms> --r14r15 <ohms>
```

## Calibrate the voltage readings

The board measures the rails against a reference inside its microcontroller. That reference
differs from chip to chip, so a reading can be up to 10 % wrong. A board that reads high can
refuse a rail that is set correctly.

To calibrate, measure the 5 V pin on the Arduino header with a multimeter, and give the reading:

```bash
firestarter cal --vcc 5.09
```

`cal` with no option shows the calibration. `cal --reset` removes it. The chip can stay in the
socket, and no high voltage is used.

## Revision detection

At start-up, the firmware reads the revision from a resistor on the shield. A stock Rev 2.0, 2.1,
2.2 or 2.3 shows `Rev 2.0-class`. If `hw` shows `rev_unknown`, the firmware does not switch on a
programming voltage: set the revision with an override. The detection bands are in
[PINOUTS.md](https://github.com/henols/firestarter_fw/blob/main/PINOUTS.md#revision-detection) in
the firmware repository.

## Override the revision

The override tells the firmware which revision to use. The board keeps it.

```bash
firestarter config --rev <N>    # set the override
firestarter config --rev -1     # remove the override
firestarter config              # show the configuration
```

| N | Revision |
|---|---|
| 0 | Rev 0 |
| 1 | Rev 1 |
| 2 | Rev 2.0 |
| 3 | Rev 2.1 |
| 4 | Rev 2.2 |
| 5 | Rev 2.3 |

Give the number from the table, not the revision name. The CLI removes the fraction, so
`--rev 2.2` sets 2, which is Rev 2.0.

With an override, `hw` shows the override first, then the detected revision, for example
`Rev 2.2 (override), Override HW: Rev 2.0-class`.

Use an override only when the detected revision is wrong or unknown. Rev 0 and Rev 1 use a
different control register from Rev 2.x. A wrong override between these two groups sends the
wrong signals to the chip.

## Rev 0 and Rev 1 with 32-pin EPROMs

On Rev 0 and Rev 1, address line A16 and the VPP drop use the same control bit. The firmware
cannot keep the drop on while it sets the address of a 32-pin chip. So a 32-pin UV-EPROM
(protocol `0x08`) can get the higher VPE on pin 1 in place of the dropped VPP. Almost all chips on
protocol `0x08` are larger than 64 KB, so they use A16. On Rev 2.x, A16 and the drop
are different bits. Refer to [#4](https://github.com/henols/firestarter/issues/4).
