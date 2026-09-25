<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Breaking Changes

Changes that require action when upgrading. Newest first.

**Each entry says which mixed CLI and firmware pairings work.** When in doubt,
upgrade the CLI first, then the firmware.

Every entry below is on the 3.x pre-release line. The stable channel is still
`firestarter` 2.0.9 with firmware 2.0.6, and `pip install firestarter` without
`--pre` keeps you there. To follow these entries you need the pre-release
channel:

```bash
pip install --pre --upgrade firestarter && firestarter fw -i --pre
```

Nothing on this page has reached the stable channel yet. Chips with a known
problem on the current release are on [Known Issues](Known-Issues).

---

## Unreleased — the CLI refuses firmware newer than itself

`firestarter fw` now checks the firmware release against its own version before
it installs anything. If the release's first two version numbers are higher
than the CLI's, the install is refused and the message tells you to upgrade the
CLI first.

This is not a new restriction on which pairings work — it is the existing rule
in the entry below, enforced instead of described. Nothing that used to work
stops working.

| You run | What happens |
|---|---|
| A 3.1 CLI, 3.1 firmware offered | Installs. Patch numbers and the `bN` suffix are ignored, so 3.1.0b2 and 3.1.0b5 are the same version here. |
| A 3.1 CLI, 3.2 firmware offered | Refused before anything is downloaded. Upgrade the CLI, then run it again. |
| A 3.2 CLI, 3.1 firmware offered | Installs. This direction is not checked. |
| Either version unreadable | Refused. |

`firestarter fw --list` still shows every release, including the ones too new
to install, so you can always find a version to pin with `--firmware-version`.
`--allow-newer-firmware` installs a newer release anyway; that pairing is not
tested. `--force` does **not** waive this — it still means "reinstall the same
version".

**A CLI older than 3.1 does not have this check.** It will still offer to
install firmware it cannot drive. Upgrade the CLI first.

---

## 3.1.0b1 — verify and blank check run on the host

From CLI and firmware `3.1.0b1`, `verify` and `blank` read the chip with an
ordinary read and compare on your computer. The firmware's own verify command
(command 6) and blank-check command (command 4) are removed, and those two
numbers will never be reused for another command. The CLI now also runs the
check that a chip is blank before a write, which the firmware used to run;
`write -b` still means "skip that check", and the erase still runs. See
[Writing-and-Verifying](Writing-and-Verifying) for the full description of
`write -b`, `--verify`, `--full`, `verify`, `blank` and `erase -b`.

### An older CLI on 3.1.0b1 firmware

**An older CLI's `write` no longer refuses a non-blank UV EPROM.** Before
`3.1.0b1` the firmware refused that write; from `3.1.0b1` the CLI refuses it,
and an older CLI has no such check, so the write starts on a chip that is not
blank and fails partway, leaving it partly programmed.

| Command | What happens |
|---|---|
| `verify` | Refused before the chip is touched, printing `ERROR: Unknown command: 6`, exit 1. |
| `blank` | Refused the same way, printing `ERROR: Unknown command: 4`, exit 1. |
| `erase -b` | Erases, then does not check, and reports success on the erase alone (from the code; not yet observed on hardware). |
| `dev test` | Its verify and blank-check steps are refused, so the report describes the version mismatch rather than the chip, and must not be submitted. |
| `fw` and `fw -i` | Offer to install `3.1.0b1` firmware, which must not be accepted before the CLI is upgraded. |

### A 3.1.0b1 CLI on older firmware

`verify` and `blank` work. `write -b` onto a non-blank UV EPROM is refused by
the older firmware, quoting `ERROR: Not blank, at 0x000000, v: 0x11` (the
address and value vary); `dev test`'s UV slot writes are refused the same way.
Plain `erase`, without `-b`, on electrically erasable parts that use the
UV-EPROM programming path (the W27C512, for example) now also runs the older
firmware's blank check after erasing, so an erase that leaves stray bits fails
where it used to report success (from the code; not yet observed on hardware).
The fix for every row: `firestarter fw -i`.

### What to do (from 3.1.0b1)

**Upgrade:** upgrade the CLI first:

```bash
pip install --pre --upgrade firestarter
```

Confirm `firestarter --version` prints `3.1.0b1` or later, then flash the
firmware:

```bash
firestarter fw -i
```

`firestarter fw` then shows the firmware version. To stay on an older CLI, pin
the firmware instead:

```bash
firestarter fw -i --firmware-version 3.0.0b35
```

---

## v1.32 — chip database

### The database stores numbers, not unit-suffixed strings

`vcc` / `vdd` / `vpp` (`"5V"`) and `pulse_duration` (`"100 us"`) are replaced by
`vcc_mv`, `vdd_mv`, `vpp_mv` and `pulse_duration_us`, holding integers (`5000`,
`100`). There is **no tolerant reader** for the old schema — this is a clean
break by design.

**If you have a `~/.firestarter/database.json` override written against the old
schema, it will no longer load.** The failure is loud — a missing key raises
rather than silently resolving to a valid-looking `0`.

**Upgrade:** rewrite your override with the new key names and integer
millivolt / microsecond values.

### AT28C-family VCC now reports 5.0 V

`firestarter info` on an AT28C-family part — and 55 other EEPROMs sharing the
same decode condition — previously reported `VCC: 4.0v` and now reports
`VCC: 5.0v`.

This is a **data correction, not new decoding**. Upstream's `vcc` field for
these chips was the programmer's low-margin *verify* rail, not the chip's
operating supply, and Firestarter was surfacing it as if it were VCC. The
corrected value is the chip's own already-decoded operating-supply field. The
decode table itself is unchanged.

**This does not fix, and does not claim to fix, any write-path failure.** `vcc`
never crosses the wire to the firmware — it is display-and-data only.

### AT28C010-class parts write with a 128-byte page

The database now delivers a per-chip page size for the 18 chips whose upstream
record is natively protocol `0x0D`. 15 move from the firmware's 64-byte floor to
their datasheet 128-byte page; 3 are corroborated at 64 and unchanged. Firmware
receiving no page-size field keeps the conservative 64-byte floor, so an older
host still issues legal write cycles.

**This does alter write behaviour for those 15 parts**, and it is
**software-proven and unvalidated on silicon** — no physical AT28C part was
tested. Those parts issue half as many page-write cycles, so writes may complete
faster; nothing else about the command surface changes.

**AT28C256 is unaffected** — its upstream record is not natively `0x0D` and its
page size was already 64. Nothing here explains any failure reported against it.
Protocol `0x0D` remains unverified and no chip's support status changed.

---

## v1.20 — `algorithm` is the only dispatch key

The host-to-firmware JSON command no longer carries a `type` field (the old
`mem_type` integer). `algorithm` is now the **only** value the firmware uses to
decide how to program a chip; the `mem_type` fallback dispatch chain is gone
from both sides.

Every chip database entry — built-in or override — must now carry a usable,
non-zero `algorithm`. A chip lacking one is refused by the CLI before any serial
byte is sent. There is no silent fallback.

**A stale host is not harmful to new firmware.** The firmware skips unknown JSON
fields, so a `type` field simply does nothing. The only loss is the fallback
path, which was already dead code for every real chip in the database.

---

## v1.10 — COBS framing and CRC8 on the command channel

The host-to-firmware JSON command channel uses COBS framing with a CRC8-CCITT
integrity byte. Every command — including the firmware version probe — is
wrapped as `[COBS(JSON + CRC8)][0x00]` and written in a single atomic call. The
firmware verifies CRC8 **before** the JSON parser sees any byte; the previous
channel had no checksum.

The legacy plaintext command path is removed from the firmware entirely. There
is no plaintext fallback, and **no mixed-version interop** — a new host cannot
drive unframed firmware, and an old host cannot drive new firmware.

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
