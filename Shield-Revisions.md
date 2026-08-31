<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Shield Revisions

The RURP shield has gone through several revisions. They all program the same
chips — the differences are in how the board identifies itself and where the
VPP jumper sits.

If the firmware cannot identify your board it reports an unknown revision. You
can set it by hand with `firestarter rev <N>`.

---

## The revisions

| Revision | How to tell it apart | Detected automatically |
|---|---|---|
| Rev 0 | The first public RURP. No detect resistor fitted. | No — reports unknown |
| Rev 1 | Divider on A2 rather than A3; still no detect resistor at A3. | No — reports unknown |
| Rev 2.0 | First board with the detect resistor R41 at A3, fitted at 4.7 kΩ. VPP jumper JP4 is a 1×2 header. | Yes |
| Rev 2.1 | First formally released Rev 2 board. R41 = 4.7 kΩ, JP4 a 1×2 header. | Yes |
| Rev 2.2 | R41 = 10 kΩ. Otherwise as Rev 2.1. | Yes |
| Rev 2.3 | Current board. R41 = 10 kΩ, JP4 footprint widened to 2×2. | Yes |

**Rev 2.1 and Rev 2.2 look identical.** The only difference is the value of
R41, and that is what the board is identified by — so a board reporting the
wrong revision is usually a detect-divider question, not a firmware one.

**Rev 0 and Rev 1 cannot be detected at all**, because the detect resistor did
not exist yet. Those boards always need `firestarter rev <N>` set by hand.

---

## What each revision can program

Every revision drives the same chip families — the socket and bus are unchanged
across all of them. The differences below are in detection and jumpers only.

| Revision | Chip families | Max VPP | Address lines | Detection and jumpers |
|---|---|---|---|---|
| Rev 0 | UV-EPROM 24/28/32-pin, 28-pin EEPROM, AMD-style flash, Intel 28F flash, SRAM and NVRAM | 13 V | 20 | No detect resistor fitted — always reports unknown, set the revision by hand |
| Rev 1 | as Rev 0 | 13 V | 20 | Divider sits on A2 for an unrelated purpose; A3 floats, so detection still fails |
| Rev 2.0 | as Rev 0 | 13 V | 20 | R41 = 4.7 kΩ at A3, detection works. VPP jumper JP4 is a 1×2 header |
| Rev 2.1 | as Rev 0 | 13 V | 20 | R41 = 4.7 kΩ at A3. JP4 a 1×2 header |
| Rev 2.2 | as Rev 0 | 13 V | 20 | R41 = 10 kΩ at A3. JP4 a 1×2 header |
| Rev 2.3 | as Rev 0 | 13 V | 20 | R41 = 10 kΩ at A3. JP4 footprint widened to 2×2 |

The control-register bits differ between the Rev 1 and Rev 2 generations — see
[Pin Maps](Pin-Maps) for which bit carries which signal on each.

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
