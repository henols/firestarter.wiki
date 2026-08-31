# Pin Maps

Almost every chip Firestarter supports drops straight into the socket. Line pin
1 up with the notch at the socket's lever end and you are done.

Two things are worth knowing before you power anything.

---

## Some 24-pin chips need an adapter

The socket has 32 pins. A 24-pin chip fits physically, but on the AT28C04 and
AT28C16 families one signal lands in the wrong place — so those parts are
marked `adapter-required` and will not program without a small adapter.

The signal is **write enable**. On the chip it is pin 21; the socket carries it
on pin 30. Dropped straight in, chip pin 21 meets the socket's D7 line. That is
harmless — it is a 5 V logic signal, not a high voltage — but write enable can
never be asserted, so the chip reads fine and never writes.

To build the adapter: wire every chip pin straight through to the same-numbered
socket pin, except these five.

| Chip pin | Signal | Goes to socket pin |
|---:|---|---:|
| 19 | A10 | 23 |
| 21 | /WE | **30** |
| 22 | A9 | 26 |
| 23 | A8 | 27 |
| 24 | VCC | 32 |

Leave socket pins 1, 3, 4, 25, 28, 29 and 31 unconnected.

**You cannot damage a chip by wiring this wrong.** Neither layout has a
programming-voltage pin, so the worst case is a chip that will not read or will
not write.

---

## Pin 21 is not the same on every 24-pin chip

On the 24-pin **UV-EPROM** families — 2716, 2732 and relatives — pin 21 is the
programming voltage pin, and it carries **up to 25 V**.

On the 24-pin **5 V EEPROM** families it is write enable, and no high voltage
reaches the socket at all.

The two layouts are otherwise identical. Putting a 5 V EEPROM into a socket
configured for a UV-EPROM is the one case worth being careful about — which is
why Firestarter picks the layout from the part number rather than the pin count.

**The 5 V EEPROM families never receive a programming voltage**, whatever the
chip's flags say. Parts that arrive mislabelled are corrected before they reach
the firmware, and the handler that drives them never switches the regulator on.

---

## Full pin maps

The complete socket pin map for all 15 chip families, and the shield's own pin
and register wiring, are in
[PINOUTS.md](https://github.com/henols/firestarter/blob/main/PINOUTS.md)
in the firmware repository.

<!-- firestarter-claim-stamp: db-sha256-16=ccbc8d2c4866a5af verified=2026-08-31 -->
