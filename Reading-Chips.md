<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Reading Chips

This page tells you how to find your chip, prepare the programmer for it, and read it to a file.
To install Firestarter first, refer to [Install](Install).

## Find your chip

`search` finds each chip whose part number contains your text. Case is not important.

```bash
firestarter search 27C256
```

The table shows the name, the manufacturer, the pin count, the chip ID, the type and the VPP of
each chip. `firestarter list` shows all chips in the database.

Use the name from the table in the other commands. A database name can hold alternative part
numbers, for example `W27C512,W27E512`. You can give one of them, for example `W27C512`.

A `*` after a name shows that more than one manufacturer uses that name for chips that program
differently. Add `@` and the manufacturer, for example `27C256@PHILIPS`. Refer to
[Naming a chip](Commands#naming-a-chip).

## Prepare the programmer

Do these steps for each new chip type, before you read, write or test it.

**WARNING: A chip that gets the wrong voltage or the wrong jumper setting can be damaged.**

1. Show the data of the chip. `info` does not use the programmer.

   ```bash
   firestarter info <chip>
   ```

   `info` shows the size, the type and the VPP of the chip, a drawing of the package, the jumper
   settings and the programming protocol. `info -a` also shows a table of the chip pins.

2. Set the jumpers. `info` shows the jumpers for each group of shield revisions. Use the group
   that has the revision printed on your shield. `firestarter hw` cannot tell Rev 2.0 to Rev 2.3
   apart, so read the board. [Shield Revisions](Shield-Revisions#jumper-settings) tells what each
   jumper does.

3. Adjust the voltage. Do this step only if `info` shows a `VPP` line. A 5 V chip has no `VPP`
   line.

   1. Select the command for the chip:

      | Chip | Command |
      |---|---|
      | 28-pin or 32-pin UV-EPROM | `firestarter vpp` |
      | 24-pin EPROM, or Intel flash (28F) | `firestarter vpe` |

      If `vpp` cannot reach the `VPP` line of `info`, the chip gets VPE directly: use
      `firestarter vpe` in its place.

   2. Run the command. It shows the voltage again and again.
   3. Turn the potentiometer on the shield until the voltage agrees with the `VPP` line of `info`.
   4. Push Ctrl+C to stop the command.

   The `vpp` and `vpe` commands do not connect the voltage to the socket.

4. Put the chip in the socket:

   1. Find pin 1 of the chip. A notch or a dot on the package marks the pin 1 end.
   2. Point pin 1 of the chip to the same end as pin 1 of the 32-pin socket.
   3. Put the chip in the end of the socket that is away from socket pin 1:

      | Chip | Chip pin 1 is at | Empty socket pins |
      |---|---|---|
      | 32-pin | Socket pin 1 | None |
      | 28-pin | Socket pin 3 | 1, 2, 31, 32 |
      | 24-pin | Socket pin 5 | 1 to 4, 29 to 32 |

   4. Close the lever of the socket.

## Check the chip ID

`id` reads the manufacturer and device ID of the chip. It compares the ID with the database.

```bash
firestarter id <chip>
```

When the ID is different, `id` shows the database chips that have the ID that it found.

**CAUTION: On the UV-EPROM protocols and the 28C EEPROM protocol, `id` puts the VPE rail on pin
A9 of the chip. Adjust the voltage for your chip before you use `id`.**

## Read the chip

```bash
firestarter read <chip> [OUTPUT_FILE]
```

Without `OUTPUT_FILE`, the file name is the chip name that you gave, in capital letters, with
`.bin`. For example, `firestarter read am27c256` writes `AM27C256.bin` in the current directory.

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address. The default is 0. |
| `-s`, `--size` | The number of bytes to read. The default is to the end of the chip. |
| `-f`, `--force` | Read also when the chip ID does not agree with the database. |

Give a number in decimal, or in hexadecimal with `0x`, for example `-a 0x4000`.

With `-a`, the file keeps the chip addresses. The data from address A starts at byte A of the
file. The bytes before it are zero.

To show the data on the screen and not in a file, use `firestarter dev read <chip>`. It has the
same `-a`, `-s` and `-f` options.

## Example

This example makes a copy of an AM27C256 and checks the copy:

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

   Exit code 0 tells you that the file and the chip are the same.
