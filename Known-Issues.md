<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Known Issues

Problems that are open, reproducible, and worth knowing about before you start.
This page is not the tracker — it is the short list of things people hit. The
full list is at
[github.com/henols/firestarter/issues](https://github.com/henols/firestarter/issues).

If your chip is not here and it does not work, please report it. See
[Contributing](Contributing).

---

## Summary

| Chip | What happens | Issue |
|---|---|---|
| AT28C256 | Writes fail | [#21](https://github.com/henols/firestarter/issues/21), [#11](https://github.com/henols/firestarter/issues/11) |
| AT28C family | No write-protect enable or disable | [#12](https://github.com/henols/firestarter/issues/12) |
| SST39SF040 | Validation sweep fails, two separate reports | [#86](https://github.com/henols/firestarter/issues/86), [#90](https://github.com/henols/firestarter/issues/90) |
| AE29F2008 | `erase` fails, `blank` works | [#62](https://github.com/henols/firestarter/issues/62) |
| TMS27C010A | Write fails | [#14](https://github.com/henols/firestarter/issues/14) |

---

## AT28C256 and the AT28C family

Writing to an AT28C256 does not work. The validation sweep fails
([#21](https://github.com/henols/firestarter/issues/21)), and there is a
longer-standing report of read and write problems on the same part
([#11](https://github.com/henols/firestarter/issues/11)). The cause is not yet
identified.

Enabling and disabling the software write protection on AT28C parts is not
implemented at all
([#12](https://github.com/henols/firestarter/issues/12)).

These parts sit on the parallel EEPROM programming path, which is unverified —
see the section below.

---

## SST39SF040

Two people have reported the validation sweep failing on this part
([#86](https://github.com/henols/firestarter/issues/86),
[#90](https://github.com/henols/firestarter/issues/90)). One is attributed to
the firmware. The part is not in the validated list.

Its close relative SST39SF020 **is** validated. That is a reason to think the
family is close to working, not evidence that this member does. A validated
part is evidence about that part.

---

## AE29F2008 — erase fails

`firestarter erase AE29F2008` fails, while `firestarter blank AE29F2008`
succeeds ([#62](https://github.com/henols/firestarter/issues/62)). The cause is
in the firmware.

**AE29F2008 also appears in the validated chip list, and both facts are true.**
The list records that one chip passed one sweep on one day. It does not record
that every command works on that chip. `erase` is a separate command from the
ones the sweep runs, and it is broken.

AE29F2008 and W29C020 are the same silicon under two names, so a finding on one
applies to the other.

---

## Parallel EEPROM support is unverified by design

The programming path used by the 28C-series parallel EEPROMs has never been
confirmed against a real chip on a bench. Its chip-erase behaviour is derived
from datasheets and reasoning, not from an observed write.

This is a standing statement about the current release, not a bug report. These
parts may work. They are simply not proven to, and a part on this path that
fails is expected rather than surprising. If you have one and can test it, a
report is genuinely useful — see [Testing Chips](Testing-Chips).

---

## Other open validation failures

Several other parts have open failure reports, some attributed to the test rig
rather than to Firestarter itself: 62256, TMM27128AD, MBM27128, MBM27C1000,
MBM27C4001, m27c512, m27c1001 and w27e257. Search the
[tracker](https://github.com/henols/firestarter/issues?q=is%3Aissue+is%3Aopen+label%3Adev-test)
for the current state of any of them.

---

## Adding to this page

Report what you find and it gets triaged against the chip's datasheet. See
[Testing Chips](Testing-Chips) for how to run a check, and
[Contributing](Contributing) for where to send it.
