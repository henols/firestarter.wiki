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

## Protocols

- [Programming-Protocols](Programming-Protocols) — the canonical protocol vocabulary: every protocol ID, its canonical name, and how it behaves
- [Protocol-ID](Protocol-ID) — the protocol ID field reference
- [Protocol-Flags](Protocol-Flags) — the protocol flags field reference
- [SRAM-and-NVRAM-Behavior](SRAM-and-NVRAM-Behavior) — how NVRAM and FRAM devices behave when programmed through the SRAM protocols

## Chip reference

- [Infoic-Field-Dictionary](Infoic-Field-Dictionary) — the infoic.xml field dictionary
- [Lockable-PROMs](Lockable-PROMs) — parallel NOR flash and EEPROM-style flash with readable lock/protection state
- [Package-Details](Package-Details) — the package_details field reference
- [Shield-Revisions](Shield-Revisions) — per-revision reference for the RURP shield, its silkscreen-to-code alias table, and per-revision ADC bands

---

Newer chip support lands in the beta first. If you want to run it — and help
check chips against real hardware — see [Install Beta](Install-Beta).
