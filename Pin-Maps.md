<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Pin Maps

Each chip in the database has one pin map. The pin map tells Firestarter which signal is on each
pin of the chip. You do not select it: the database gives it for the part number.

## Show the pin map of a chip

```bash
firestarter info <chip>       # draws the package with the signal on each pin
firestarter info -a <chip>    # also prints the pin map as a table, with its name
```

A signal name with `/` is active low. `NC` is a pin that the chip does not connect.

## Where the chip goes in the socket

The socket has 32 pins. A smaller chip goes in the end of the socket that is away from socket
pin 1. The steps are in [Prepare the programmer](Reading-Chips#prepare-the-programmer).

A 24-pin chip starts at socket pin 5, so chip pin N is at socket pin N + 4:

| Chip pins | Socket pins | Note |
|---|---|---|
| 1 to 20 | 5 to 24 | |
| 21 | 25 | The A11 line of the shield. The pin map tells the CLI what this pin carries. |
| 22 and 23 | 26 and 27 | |
| 24 (VCC) | 28 | On Rev 0 and Rev 1, JP1 at 5 V connects socket pin 28 to 5 V. |

## High voltage

**WARNING: Adjust the programming voltage and set the jumpers before you write a chip. Refer to
[Prepare the programmer](Reading-Chips#prepare-the-programmer).**

- Some 24-pin UV-EPROMs use a VPP of up to 25 V. The VPP value comes from the chip in the
  database, not from the pin map. `firestarter info <chip>` shows it.
- A pin map with no VPP pin never gets a programming voltage on the chip.
- Pin 21 of a 24-pin chip is not the same signal on each family. On the 2716 and 2532 layouts it
  is VPP. On the 5 V EEPROM and SRAM layouts it is /WE. The two layouts are otherwise the same,
  so Firestarter selects the pin map from the part number, not from the pin count.

**CAUTION: On a Rev 2.2 or Rev 2.3 shield, do not fit the JP4 jumper on the 24-pin pole for a
24-pin EEPROM or SRAM.** That pole connects socket pin 1 to socket pin 25, the /WE pin of these
chips.

## Your own pin maps

You can add pin maps in `~/.firestarter/pin-maps.json`. They have priority over the shipped pin
maps. Refer to [Commands](Commands#files).

The Arduino pins and the control register of the shield are in
[PINOUTS.md](https://github.com/henols/firestarter_fw/blob/main/PINOUTS.md) in the firmware
repository.
