<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Reading Chips

## Find your chip

`search` finds each chip whose part number contains the text.

```bash
firestarter search 27C256
```

The table shows the name, the manufacturer, the pin count, the chip ID, the type and the VPP of
each chip. `firestarter list` shows all chips in the database.

Use the name from the table in the other commands. For a name with alternative part numbers,
for example `W27C512,W27E512`, one part number is sufficient: `W27C512`.

A `*` after a name shows that more than one manufacturer uses that name for chips that program
differently. Add `@` and the manufacturer, for example `27C256@PHILIPS`. Refer to
[Naming a chip](Commands#naming-a-chip).

## Prepare the programmer

Do these steps for each new chip type.

**WARNING: A chip that gets the wrong voltage or the wrong jumper setting can be damaged.**

1. Show the data of the chip:

   ```bash
   firestarter info <chip>
   ```

   `info` shows the size, the type and the VPP of the chip, a drawing of the package, the jumper
   settings and the programming protocol. `info -a` also shows a table of the chip pins.

2. Set the jumpers. `info` shows them for each shield revision group. Use the revision printed
   on the shield: `firestarter hw` cannot tell Rev 2.0 to Rev 2.3 apart. Refer to
   [Jumper settings](Shield-Revisions#jumper-settings).

3. If `info` shows a `VPP` line, adjust the voltage:

   1. Select the command for the chip:

      | Chip | Command |
      |---|---|
      | 28-pin or 32-pin UV-EPROM | `firestarter vpp` |
      | 24-pin EPROM, or Intel flash (28F) | `firestarter vpe` |

      If `vpp` cannot reach the `VPP` value, the chip gets VPE directly: use `firestarter vpe`.

   2. Run the command, and turn the potentiometer until the voltage agrees with `VPP`.
   3. Push Ctrl+C.

   `vpp` and `vpe` do not connect the voltage to the socket.

4. Put the chip in the socket, pin 1 toward socket pin 1, at the end away from socket pin 1:

   | Chip | Chip pin 1 at | Empty socket pins |
   |---|---|---|
   | 32-pin | Socket pin 1 | None |
   | 28-pin | Socket pin 3 | 1, 2, 31, 32 |
   | 24-pin | Socket pin 5 | 1 to 4, 29 to 32 |

## Check the chip ID

`id` reads the manufacturer and device ID, and compares it with the database.

```bash
firestarter id <chip>
```

When the ID is different, `id` shows the database chips with the ID that it read.

**CAUTION: On the UV-EPROM protocols and the 28C EEPROM protocol, `id` puts the VPE rail on pin
A9 of the chip. Adjust the voltage for your chip before you use `id`.**

## Read the chip

```bash
firestarter read <chip> [OUTPUT_FILE]
```

The default `OUTPUT_FILE` is the chip name in capitals with `.bin`, for example `AM27C256.bin`.

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address. The default is 0. |
| `-s`, `--size` | The number of bytes to read. The default is to the end of the chip. |
| `-f`, `--force` | Read also when the chip ID does not agree with the database. |

Give a number in decimal, or in hexadecimal with `0x`, for example `-a 0x4000`.

With `-a`, the file keeps the chip addresses: the bytes before the start address are zero.

`firestarter dev read <chip>` shows the data on the screen. It has the same options.

## Example

Copy an AM27C256 to a file, and check the copy:

1. Find the chip, and show its data:

   ```bash
   firestarter search 27C256
   firestarter info AM27C256
   ```

2. Set the jumpers, adjust VPP with `firestarter vpp`, and put the chip in the socket.

3. Read the chip to a file:

   ```bash
   firestarter read AM27C256 backup.bin
   ```

4. Compare the chip with the file:

   ```bash
   firestarter verify AM27C256 backup.bin
   ```

   Exit code 0: the file and the chip are the same.
