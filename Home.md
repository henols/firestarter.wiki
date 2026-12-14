<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Firestarter

Firestarter is an EPROM programmer: an Arduino or a MicroPetal Uno with the RURP shield. It
reads, writes, erases and verifies 24, 28 and 32-pin EPROM, EEPROM, Flash and SRAM chips with the
`firestarter` CLI.

## Quick start

1. Install the CLI: `pip install firestarter`.
2. Connect the board with the shield, and install the firmware: `firestarter fw -i -b <board>`.
3. Find your chip: `firestarter search 27C256`.
4. Set the jumpers and the voltage, then read the chip: `firestarter read <chip>`.

Details: [Install](Install), [Reading Chips](Reading-Chips).

## Hardware, videos and community

- The shield: [Relatively-Universal-ROM-Programmer](https://github.com/AndersBNielsen/Relatively-Universal-ROM-Programmer)
  (RURP) by Anders S Nielsen. [Get one here](https://www.imania.dk/samlesaet-hobbyelektronik-og-ic-er-relatively-universal-rom-programmer.htm).
- Firestarter in action: [watch the video](https://youtu.be/JDHOKbyNnrE?si=0_iXKPZZwyyNGUTZ).
- Anders S Nielsen talks about Firestarter: [watch the video](https://youtu.be/SZQ50XZlk5o?si=IKOqQUeG4Rms1cUs).
- Support and discussion: [Discord](https://discord.com/invite/kmhbxAjQc3).

## Support

Firestarter is free. If it helps you, you can buy me a coffee.

[![Buy me a coffee](https://img.shields.io/badge/Ko--fi-Buy%20me%20a%20coffee-FF5E5B?logo=ko-fi&logoColor=white)](https://ko-fi.com/E1E21I2WWW)
