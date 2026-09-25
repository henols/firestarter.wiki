<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter_app/refs/heads/main/images/firestarter_logo.png" alt="Firestarter EPROM Programmer" width="200"></p>

---

# Install

This is the stable release. It changes slowly and is the one to use unless you
need a chip or a command that only the beta has.

You need an Arduino Uno, Arduino Leonardo, or a 328PB-Uno, an RURP shield, and
avrdude installed — see [Home](Home) for how to get avrdude.

---

## 1. Which board do you have?

Firestarter builds one firmware image per board, so it needs to know which one
you have. Look at the board itself:

| Your board | Board flag | How to tell |
|---|---|---|
| Arduino Uno | `-b uno` | Says "UNO" on the board. The large chip is marked `ATMEGA328P`. |
| Arduino Leonardo | `-b leonardo` | Says "Leonardo" on the board. The MCU is a flat square chip marked `ATMEGA32U4`, soldered down rather than socketed. |
| 328PB-Uno | `-b uno328pb` | An Uno-shaped board whose chip is marked `ATMEGA328PB` — note the trailing **B**. |

A 328PB-Uno looks exactly like a plain Uno from the outside; the chip marking
is the only reliable difference. If you cannot read it, try `-b uno328pb`
first — if the flash is rejected, you have a plain Uno, so use `-b uno`. Don't
force it past a rejection: that check is what stops you flashing the wrong
image.

---

## 2. Install the command

```bash
pip install firestarter
firestarter --version
```

`--version` must print a plain version such as `3.1.1`. If it prints one ending
in `b` and a number, such as `3.1.0b2`, you are on the pre-release channel —
see [Install Beta](Install-Beta).

A virtual environment keeps this out of your system Python, and `pipx install
firestarter` does the same thing in one step.

---

## 3. Flash the firmware

Plug the board in over USB and run, with your flag from step 1:

```bash
firestarter fw -i -b uno          # or -b leonardo / -b uno328pb
```

There is no `--pre` here, so this fetches the stable firmware for your board
and flashes it.

**The CLI and the firmware must match on their first two version numbers.** A
3.1 CLI drives 3.1 firmware. It does not drive 3.2 firmware, and the CLI
refuses that install rather than leaving you with a board it cannot talk to.
[Breaking Changes](Breaking-Changes) lists which mixed pairings work.

---

## 4. Check that it worked

```bash
firestarter fw     # the firmware version, and which board answered
firestarter hw     # the shield's hardware revision
```

`fw` should report the version you just flashed. Neither command touches a chip
in the socket — they only prove the app and the firmware are talking to each
other.

---

## 5. Upgrading from 2.0.x

**Upgrade the CLI first. Then the firmware.** In that order.

```bash
pip install --upgrade firestarter
firestarter --version                 # must print 3.x.y before you continue
firestarter fw -i -b uno              # or -b leonardo / -b uno328pb
```

A 2.0.x CLI asks GitHub for the newest stable firmware and offers to install
it. It cannot tell that the firmware it is offering is newer than itself. If
you flash 3.x firmware while the 2.0.x CLI is still installed, the pair does
not work: `verify` and `blank` stop with an unknown-command error, and a write
gets no blank check from the CLI or from the firmware.

Nothing is damaged, and upgrading the CLI repairs it. But the error you see
first will not say "upgrade the CLI", so do it in this order.

---

## Next

- Write and read a chip: [Writing and Verifying](Writing-and-Verifying)
- Chips with a known problem: [Known Issues](Known-Issues)
- Newer chip support lands in the beta first, together with the `dev test`
  command for checking chips against real hardware:
  [Install Beta](Install-Beta)

---

## If something went wrong

Open an issue and include:

- the output of `firestarter --version`
- your board: `uno`, `leonardo`, or `uno328pb`
- the exact command that failed, and everything it printed
- your operating system and version
- the output of `avrdude -v`

Report it at https://github.com/henols/firestarter/issues — that is the
tracker for all three repositories, whichever part the problem is in.
