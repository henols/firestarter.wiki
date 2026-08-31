<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Shield Revisions

The RURP shield has gone through several revisions. **They all program the same
chips**, at the same 13 V maximum VPP — the socket and bus have not changed.
What differs is how the board identifies itself and where the VPP jumper sits.

If the firmware cannot identify your board it reports an unknown revision. You
can set it by hand with `firestarter rev <N>`.

---

## The revisions

| Revision | Address lines | How to tell it apart |
|---|---:|---|
| Rev 0 | 20 | The first public RURP. No detect resistor fitted, so it is never identified automatically — set the revision by hand. |
| Rev 1 | 20 | Divider on A2 rather than A3, for an unrelated purpose. Still no detect resistor at A3, so A3 floats and it is never identified automatically — set the revision by hand. |
| Rev 2.0 | 20 | First board with the detect resistor R41 at A3, fitted at 4.7 kΩ. VPP jumper JP4 is a 1×2 header. |
| Rev 2.1 | 20 | First formally released Rev 2 board. R41 = 4.7 kΩ, JP4 a 1×2 header. |
| Rev 2.2 | 20 | R41 = 10 kΩ. Otherwise as Rev 2.1. |
| Rev 2.3 | 20 | Current board. R41 = 10 kΩ, JP4 footprint widened to 2×2. |

**Rev 2.1 and Rev 2.2 look identical.** The only difference is the value of
R41, and that is what the board is identified by — so a board reporting the
wrong revision is usually a detect-divider question, not a firmware one.

The control-register bits differ between the Rev 1 and Rev 2 generations — see
[Pin Maps](Pin-Maps) for which bit carries which signal on each.

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
