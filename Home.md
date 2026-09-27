<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Firestarter

Firestarter is an EPROM programmer made from an Arduino and the RURP shield. It reads, writes,
erases and verifies 24, 28 and 32-pin EPROM, EEPROM, Flash and SRAM chips. You control it with
the `firestarter` command on your computer, and the firmware on the Arduino operates the chip.

## Quick start

1. Install the CLI: `pip install firestarter`.
2. Connect the Arduino with the shield, and install the firmware: `firestarter fw -i -b <board>`.
3. Find your chip and read it: `firestarter search 27C256`, then `firestarter read <chip>`.

The [Install](Install) page gives each step in full.

## Pages

**Getting started**

- [Install](Install): install the stable release, and upgrade from 2.0.x.
- [Beta Channel](Beta-Channel): install a pre-release, and go back to stable.

**Using Firestarter**

- [Commands](Commands): all commands, the global options and the files of the CLI.
- [Reading Chips](Reading-Chips): find a chip, put it in the socket, and read it to a file.
- [Writing and Verifying](Writing-and-Verifying): write, verify, blank check and erase a chip.
- [Testing Chips](Testing-Chips): test a chip on your hardware with `dev test`, and report it.
- [Known Issues](Known-Issues): chips and commands with an open problem.

**Reference**

- [Shield Revisions](Shield-Revisions): the RURP revisions, the jumpers, and the VPP adjustment.
- [Pin Maps](Pin-Maps): the socket pin maps, and the DIP24 adapter.
- [Programming Protocols](Programming-Protocols): the chip families and how Firestarter
  programs them.
- [Chip Database Fields](Chip-Database-Fields): the fields of the chip database, and your own
  override file.
- [Shell Completion](Shell-Completion): tab completion for `firestarter` in your shell.

**Project**

- [Contributing](Contributing): where to report a problem and where to send a pull request.
- [Project page](https://github.com/henols/firestarter#readme): the hub of the three repositories.
- [CHANGELOG](https://github.com/henols/firestarter/blob/main/CHANGELOG.md): the changes in each
  release.
- [Validated EPROMs](https://github.com/henols/firestarter/blob/main/VALIDATED-EPROMS.md): the
  chips that passed a test on real hardware.

## Hardware, videos and community

- The shield: [Relatively-Universal-ROM-Programmer](https://github.com/AndersBNielsen/Relatively-Universal-ROM-Programmer)
  (RURP) by Anders S Nielsen. [Get one here](https://www.imania.dk/samlesaet-hobbyelektronik-og-ic-er-relatively-universal-rom-programmer.htm).
- Firestarter in action: [watch the video](https://youtu.be/JDHOKbyNnrE?si=0_iXKPZZwyyNGUTZ).
- Anders S Nielsen talks about Firestarter: [watch the video](https://youtu.be/SZQ50XZlk5o?si=IKOqQUeG4Rms1cUs).
- Support and discussion: [Discord](https://discord.com/invite/kmhbxAjQc3).

## Support

Firestarter is free. If it helps you, you can buy me a coffee.

[![Buy me a coffee](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/E1E21I2WWW)
