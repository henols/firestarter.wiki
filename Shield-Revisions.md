<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Shield Revisions

Maximum VPP is 13 V on every revision.

| Revision | Address lines | Protocols | Jumper | Detection |
|---|---:|---|---|---|
| Rev 0 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | — | No version resistor. A3 floats; A2 has no divider. |
| Rev 1 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | — | No version resistor. A3 floats; A2 divider reads below 1000. |
| Rev 2.0 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | JP4, 1×2 | R41 = 4.7 kΩ on A3. |
| Rev 2.1 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | JP4, 1×2 | R41 = 4.7 kΩ on A3. |
| Rev 2.2 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | JP4, 1×2 | R41 = 10 kΩ on A3. |
| Rev 2.3 | 20 | `0x05` `0x06` `0x07` `0x08` `0x0B` `0x0D` `0x0E` `0x10` `0x27` `0x28` `0x29` | JP4, 2×2 | R41 = 10 kΩ on A3. |

JP4 is the VPP bypass jumper.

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
