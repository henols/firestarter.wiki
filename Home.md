# Firestarter Wiki

Firestarter is an Arduino-based programmer for EPROM, Flash, and SRAM devices built around the RURP shield, made up of two companion repositories: the AVR firmware and the Python host CLI. This wiki collects the reference documentation for both.

See [How To Edit This Wiki](How-To-Edit-This-Wiki) for the editing conventions this wiki uses.

## Getting started

- [Beta-Testing-Install](Beta-Testing-Install) — installing the beta host CLI and flashing beta firmware to help test PROMs
- [Community-Validation](Community-Validation) — the community chip-validation graduation ladder

## Hardware

- [Shield-Revisions](Shield-Revisions) — per-revision reference for RURP shield hardware, its silkscreen-to-code alias table, and per-revision ADC bands
- [AT28C04-Adapter](AT28C04-Adapter) — pin-map reference for the DIP24-to-DIP32 adapter used to program AT28C04/AT28C16 family EEPROMs
- [Pinout-Safety-Review](Pinout-Safety-Review) — safety guarantees for the pinout re-derivation, including the DIP24_2816 5V-only, no-VPP-path guarantee

## Protocols

- [Programming-Protocols](Programming-Protocols) — the canonical protocol vocabulary mapping every `protocol_id` to its datasheet folder, canonical name, and behavioral facets
- [Protocol-ID](Protocol-ID) — the protocol ID field reference
- [Protocol-Flags](Protocol-Flags) — the protocol flags field reference
- [SRAM-and-NVRAM-Behavior](SRAM-and-NVRAM-Behavior) — behavioral characteristics of NVRAM and FRAM devices programmed via the SRAM protocol set

## Chip reference

- [Infoic-Field-Dictionary](Infoic-Field-Dictionary) — the infoic.xml field dictionary
- [Lockable-PROMs](Lockable-PROMs) — a family-level master list of JEDEC-compatible parallel NOR flash and EEPROM-style flash with readable lock/protection state
- [Package-Details](Package-Details) — the package_details field reference
