<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Firestarter

Firestarter is an **EPROM programmer**. It reads, writes, erases and verifies
EPROM, EEPROM, Flash and SRAM chips using an Arduino board and an RURP shield.

It has two halves: firmware that runs on the Arduino, and a `firestarter`
command you run on your own computer.

## Getting started

You need an Arduino (Uno, Leonardo, or a 328PB-Uno), an RURP shield, and
[avrdude](https://github.com/avrdudes/avrdude) — the tool that writes firmware
onto the Arduino. On Debian/Ubuntu `sudo apt install avrdude`, on macOS
`brew install avrdude`; it also ships inside the Arduino IDE and PlatformIO.

**1. Install the command**

```bash
pip install firestarter
```

Full instructions, including upgrading from 2.0.x, are on [Install](Install).

**2. Plug the board in over USB and flash the firmware**

```bash
firestarter fw -i
```

**3. Check that it worked**

```bash
firestarter fw     # the firmware version, and which board answered
firestarter hw     # the shield's hardware revision
```

Neither of those touches a chip in the socket. If both answer, you are ready to
read and write chips.

## Reference

- [Install](Install) — installing the stable release, and upgrading from 2.0.x
- [Writing-and-Verifying](Writing-and-Verifying) — writing a chip, checking it afterwards, and what each exit code means
- [Known-Issues](Known-Issues) — chips and commands with an open problem on the current release
- [Programming-Protocols](Programming-Protocols) — how each protocol works and which chips it is for
- [Chip-Database-Fields](Chip-Database-Fields) — what every field in the chip database means
- [Pin-Maps](Pin-Maps) — pin maps for every chip family, and the DIP24 adapter
- [Lockable-PROMs](Lockable-PROMs) — which flash families can report whether they are write-protected
- [Shield-Revisions](Shield-Revisions) — telling the RURP shield revisions apart
- [Breaking-Changes](Breaking-Changes) — what changed between versions, and what to do about it
- [Shell-Completion](Shell-Completion) — turning on tab completion for `firestarter` in your shell
- [Contributing](Contributing) — where to report a problem, where to open a pull request, and how cross-repository changes work

---

Newer chip support lands in the beta first. If you want to run it — and help
check chips against real hardware — see [Install Beta](Install-Beta).
