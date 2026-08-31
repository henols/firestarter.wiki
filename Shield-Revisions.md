<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Shield Revisions

Maximum VPP is 13 V on every revision. All revisions carry 20 address lines.

| Revision | Jumper | Detection | Notes |
|---|---|---|---|
| Rev 0 | — | No version resistor. A3 floats; A2 has no divider. | Cannot give 32-pin chips the dropped 13 V rail — A16 and the VPP drop share one control bit. Cannot read VPP back at all, so VPP is never verified. |
| Rev 1 | — | No version resistor. A3 floats; A2 divider reads below 1000. | Cannot give 32-pin chips the dropped 13 V rail — A16 and the VPP drop share one control bit. |
| Rev 2.0 | JP4, 1×2 | R41 = 4.7 kΩ on A3. | |
| Rev 2.1 | JP4, 1×2 | R41 = 4.7 kΩ on A3. | |
| Rev 2.2 | JP4, 1×3 | R41 = 10 kΩ on A3. | VPP can be rerouted on JP4 to reach the TI 2516 and 2532, which take 25 V on a different pin than the JEDEC parts. |
| Rev 2.3 | JP4, 1×3 | R41 = 10 kΩ on A3. | VPP can be rerouted on JP4 to reach the TI 2516 and 2532, which take 25 V on a different pin than the JEDEC parts. |

JP4 is the VPP bypass jumper.

The 32-pin limitation on Rev 0 and Rev 1 reaches parts of 128 KB and larger,
which are the ones that use A16 — 145 chips in the database. On Rev 2 boards
the two are separate control bits and do not interact.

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
