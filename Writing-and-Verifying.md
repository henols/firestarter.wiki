<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Writing and Verifying

```bash
firestarter write <chip> <file>
firestarter verify <chip> <file>
firestarter blank <chip>
firestarter erase <chip>
```

## Before you write

Do the steps in [Prepare the programmer](Reading-Chips#prepare-the-programmer). If `info` gives
other names for the chip, use the name of your manufacturer. Refer to
[Naming a chip](Commands#naming-a-chip).

**WARNING: A chip that gets the wrong VPP or the wrong jumper setting can be damaged.**

## Write a chip

```bash
firestarter write <chip> <file>
```

`write` erases the chip, checks that the target region is blank, and writes the file. The table
gives the steps for each chip type.

If a byte is not blank, the CLI stops before the write:

```
Refusing write to <chip>: not blank at 0x000123, v: 0x4F.
```

| Chip | Erase before the write |
|---|---|
| UV-EPROM | No. Erase it with UV light first. |
| Electrically erasable EPROM and flash (protocols `0x06`, `0x07`, `0x08`, `0x0B`, `0x10`) | Yes |
| 28C EEPROM (`0x0D`) and page-write flash (`0x05`) | No. The chip erases each page when it writes it. |
| SRAM, FRAM and NVRAM | No |

The write does no blank check before it starts. The firmware checks each byte that it writes, so a
bit that cannot change shows as a write failure. To check a chip first, use `firestarter blank`.

### Write options

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address, in decimal or in hexadecimal with `0x`. |
| `-b`, `--no-blank-check` | No effect. The CLI accepts it so that old scripts continue to work. |
| `--skip-erase` | Skip the erase too. |
| `-f`, `--force` | Write also when the VPP or the chip ID does not agree with the database. |
| `--vpe-as-vpp` | Put the VPE rail on the VPP pin, and not the dropped VPP. |
| `--pulse-us N` | Use a program pulse of N microseconds for this write. |
| `--skip-sdp-unlock` | Do not unlock the software data protection of a 28C EEPROM. |
| `--verify` | Read the region again after the write, and compare it with the file. |
| `--full` | With `--verify`, show each range that is different. |

**CAUTION: `--skip-erase` on an electrically erasable chip that is not blank leaves bits that the
write cannot change.**

`--skip-sdp-unlock` applies only to protocol `0x0D`. With the protection on, the write fails.

The firmware refuses a `--pulse-us` value that is too long for the chip.

### Page-write flash

A protocol `0x05` chip writes a full page at a time. The start address and the file length must
be a multiple of the page size.

### A19 on socket pin 1

On some 8 Mbit UV-EPROMs, for example the 27C080, pin 1 is address line A19. On a Rev 2.x shield,
solder jumper JP5 must be cut for these chips. The CLI cannot see the jumper, so it does not ask.
Refer to [JP5 on Rev 2.x](Shield-Revisions#jp5-on-rev-2x).

## Check the write with --verify

`write --verify` reads the written region again and compares it with the file:

```
Write to <chip>: verified -- the read-back matches.
Write to <chip>: landed, but the read-back did not verify.
```

## verify

```bash
firestarter verify <chip> <file>
```

Compares the chip with the file. The default size is the file size.

## blank

```bash
firestarter blank <chip>
```

Checks that each byte is blank. The default size is the full chip.

## Options of verify and blank

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address. |
| `-s`, `--size` | The number of bytes to compare or to check. |
| `-f`, `--force` | Continue also when the VPP or the chip ID does not agree with the database. |
| `--full` | Show each range that is different, not only the first. |

The CLI refuses a region past the end of the chip, and a `verify --size` larger than the file.

With `--full`, the last line gives one of these results: `blank/contact`, `address-line`,
`match` or `indeterminate`. `blank/contact`: almost all bytes read `0xFF`. The chip is blank, or
it has no contact with the socket.

## erase

```bash
firestarter erase <chip>
```

Erases an electrically erasable chip. Not for a UV-EPROM or an SRAM. A protocol `0x05` chip needs
firmware 3.2.2 or later.

| Option | What it does |
|---|---|
| `-b`, `--blank-check` | Do a blank check after the erase. |
| `-s`, `--sector-address` | Erase one sector, for example `-s 0x10000`, on a protocol with sector erase. |
| `-f`, `--force` | Erase also when the VPP or the chip ID does not agree with the database. |
| `--ignore-unsupported` | Exit with 0, not 1, when the chip has no erase. |

`erase -b` checks after the erase. `write -b` has no effect. `-s` and `-b`
cannot be used together. For all ranges that are not blank: `firestarter blank <chip> --full`.

## Exit codes

| Command | 0 | 1 | 2 |
|---|---|---|---|
| `write` | written | failed | - |
| `write --verify` | written and verified | stopped by the CLI or the firmware | connection or hardware failure |
| `verify` | same data | different data | connection, hardware, setup or region failure |
| `blank` | blank | not blank | connection, hardware, setup or region failure |
| `erase` | erased | not erased | - |
| `erase -b` | erased and blank | erased but not blank | the check failed |
| `erase -s ... -b` | - | - | refused before the erase |
