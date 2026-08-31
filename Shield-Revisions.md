<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Shield Revisions

Maximum VPP is 13 V on every revision. All revisions carry 20 address lines.

| Revision | Chip variants | Jumper | Detection |
|---|---|---|---|
| Rev 0 | 24 and 28-pin UV-EPROM, 5 V EEPROM, flash, SRAM and NVRAM. 32-pin parts needing the dropped VPP rail are affected — see below. No VPP readback. | — | No version resistor. A3 floats; A2 has no divider. |
| Rev 1 | 24 and 28-pin UV-EPROM, 5 V EEPROM, flash, SRAM and NVRAM. 32-pin parts needing the dropped VPP rail are affected — see below. | — | No version resistor. A3 floats; A2 divider reads below 1000. |
| Rev 2.0 | All supported chips. | JP4, 1×2 | R41 = 4.7 kΩ on A3. |
| Rev 2.1 | All supported chips. | JP4, 1×2 | R41 = 4.7 kΩ on A3. |
| Rev 2.2 | All supported chips, plus TI 2516 and 2532. | JP4, 1×3 | R41 = 10 kΩ on A3. |
| Rev 2.3 | All supported chips, plus TI 2516 and 2532. | JP4, 1×3 | R41 = 10 kΩ on A3. |

JP4 is the VPP bypass jumper. Its 1×3 form on Rev 2.2 and Rev 2.3 routes VPP
to the pin the TI 2516 and 2532 use, which is not the JEDEC 2716/2732 position.
Both parts are protocol `0x0B` and take **25 V**.

## Rev 0 and Rev 1: 32-pin VPP limitation

On Rev 0 and Rev 1 the VPP drop control and address line A16 are **the same
physical bit** in the control register. Driving A16 would force the drop path
on, so for parts of 32 pins the firmware strips the drop bit instead. A 32-pin
part that needs the dropped ~13 V rail therefore cannot be given it on these
revisions.

This reaches 32-pin parts of 128 KB and larger, which are the parts that use
A16 — 145 chips in the database. On Rev 2 boards the two are separate bits and
do not interact.

Rev 0 additionally cannot read VPP back at all: there is no divider on A2, so
voltage readback returns an error and VPP verification is skipped.

## Detection bands

A3 is sampled at boot, 8-sample average:

| A3 reading | Result |
|---|---|
| below 200 | Rev 2.0 |
| 200 – 219 | unknown |
| 220 – 599 | Rev 2.3 |
| 600 and above | A2 below 1000 → Rev 1, otherwise Rev 0 |

Rev 2.0, Rev 2.1 and Rev 2.2 share the low band and all report as Rev 2.0. Set
the revision explicitly with `firestarter rev <N>` to distinguish them.

Control-register bit assignments differ between the Rev 1 and Rev 2
generations — see [Pin Maps](Pin-Maps).

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
