<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Writing and Verifying

This page tells you how to write a file to a chip, and how to check the chip after the write. To
find a chip and put it in the socket, refer to [Reading Chips](Reading-Chips).

```bash
firestarter write <chip> <file>
firestarter verify <chip> <file>
firestarter blank <chip>
firestarter erase <chip>
```

The CLI does the blank check and the compare on your computer. The firmware only reads and writes
the chip.

## Before you write

1. Run `firestarter info <chip>`, and set the jumpers for your shield revision. If `info` gives
   other names for the chip, use the name of your manufacturer. Refer to
   [Naming a chip](Commands#naming-a-chip).
2. If `info` shows a VPP line, adjust the voltage for the chip. Refer to
   [Shield Revisions](Shield-Revisions).
3. Put the chip in the socket.

**WARNING: A chip that gets the wrong VPP or the wrong jumper setting can be damaged. Do these
steps for each new chip type.**

## Write a chip

```bash
firestarter write <chip> <file>
```

`write` does these steps:

1. It erases an electrically erasable chip on the EPROM and flash protocols (`0x06`, `0x07`,
   `0x08`, `0x0B` and `0x10`).
2. It reads the target region and makes sure that each byte is blank.
3. It writes the file.

If a byte is not blank, the CLI stops before the write with a line like this:

```
Refusing write to <chip>: not blank at 0x000123, v: 0x4F.
```

The blank check applies to these chips:

- **UV-EPROMs**: always.
- **Electrically erasable chips on the EPROM and flash protocols**: only when the erase did not
  occur, for example with `--skip-erase`. A NOR flash chip (protocol `0x06`) also gets the check
  when the write starts at an address that is not 0, because the chip then erases one sector only.
- **Never**: 28C EEPROMs (protocol `0x0D`) and page-write flash (protocol `0x05`), which erase
  each page when they write it, and SRAM and FRAM, which have no blank state.

### Write options

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address, in decimal or in hexadecimal with `0x`. |
| `-b`, `--no-blank-check` | Skip the blank check. The erase still occurs. |
| `--skip-erase` | Skip the erase too. |
| `-f`, `--force` | Write also when the VPP or the chip ID does not agree with the database. |
| `--vpe-as-vpp` | Put the VPE rail on the VPP pin, and not the dropped VPP. |
| `--pulse-us N` | Use a program pulse of N microseconds for this write, 1 to 65535. |
| `--skip-sdp-unlock` | Do not unlock the software data protection of a 28C EEPROM. |
| `--verify` | Read the region again after the write, and compare it with the file. |
| `--full` | With `--verify`, show each range that is different. |

**CAUTION: `--skip-erase` on an electrically erasable chip that is not blank leaves bits that the
write cannot change.**

`--skip-sdp-unlock` has an effect only on protocol `0x0D`. There, the firmware unlocks the
software data protection at the start of each write. If the protection is on and you give this
option, the write fails.

`--pulse-us` always shows the database pulse and your value. On protocol `0x0B`, the firmware
refuses a value above 50000 before it switches on the high voltage.

### Page-write flash

A protocol `0x05` chip writes a full page at a time. The database gives the page size. The start
address and the file length must both be a multiple of the page size. If they are not, the CLI
refuses the write.

### A19 on socket pin 1

On some 8 Mbit UV-EPROMs, pin 1 is address line A19. Solder jumper JP5 on a Rev 2.x shield
connects socket pin 1 to the programming rail. `write` and `erase` show a warning and ask you to
confirm that JP5 is cut. Answer yes only when JP5 is cut. Without a terminal, the CLI refuses the
operation. Refer to [Shield Revisions](Shield-Revisions).

## Check the write with --verify

`write --verify` reads the written region again and compares it with the file. At the end, it
prints one line. These are the usual lines:

| Line | Exit code |
|---|---|
| `Write to <chip>: verified -- the read-back matches.` | 0 |
| `Write to <chip>: landed, but the read-back did not verify.` | 1 |
| `Write to <chip>: landed, but could not be verified -- the read-back failed.` | 2 |
| `Write to <chip>: did not complete -- nothing was verified.` | 1 or 2 |

With `--verify`, exit code 1 means that the CLI or the firmware stopped the command, for example
because of a blank check or a compare that did not agree. Exit code 2 means that the connection
or the hardware failed.

## verify

```bash
firestarter verify <chip> <file>
```

`verify` reads the chip and compares it with the file. Without `--size`, it compares as many bytes
as the file holds.

## blank

```bash
firestarter blank <chip>
```

`blank` reads the chip and makes sure that each byte is blank. Without `--size`, it checks the full
chip.

## Options of verify and blank

| Option | What it does |
|---|---|
| `-a`, `--address` | The start address. |
| `-s`, `--size` | The number of bytes to compare or to check. |
| `-f`, `--force` | Continue also when the VPP or the chip ID does not agree with the database. |
| `--full` | Show each range that is different, not only the first. |

The CLI refuses a region that goes past the end of the chip before it opens the port. `verify`
also refuses a `--size` that is larger than the file.

With `--full`, the output shows up to 64 ranges, then a line `… and N more ranges, M bytes`. A
last line gives one of these results: `blank/contact`, `address-line`, `match` or
`indeterminate`. `blank/contact` means that almost all bytes read as `0xFF`. Then the chip is
blank, or it does not touch the socket contacts.

## erase

```bash
firestarter erase <chip>
```

`erase` erases an electrically erasable chip. It does not erase a UV-EPROM or an SRAM. It refuses
a protocol `0x05` chip with `Erase not supported for <chip>`, because that chip erases each page
when it writes it.

| Option | What it does |
|---|---|
| `-b`, `--blank-check` | Do a blank check after the erase. |
| `-s`, `--sector-address` | Erase one sector, for example `-s 0x10000`, on a protocol with sector erase. |
| `-f`, `--force` | Erase also when the VPP or the chip ID does not agree with the database. |
| `--ignore-unsupported` | Exit with 0, not 1, when the chip has no erase. |

`erase -b` does the check after the erase. `write -b` skips the check before the write. You cannot
use `-s` and `-b` together. For all ranges that are not blank, run
`firestarter blank <chip> --full` after the erase.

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
