# MicroPetal Uno — experimental installation

**Beta only. The socket commands are enabled in the released image, but nobody has checked them
on real hardware.** Read, write, erase, chip ID, the SDP commands and lock status all drive the
socket. Do the [board-arrival checklist](MicroPetal-Bring-up) before you put a chip in the socket.

The board name is `micropetal`. The pin map, the assembly assumptions and the design decisions are
in the [firmware design record](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/DESIGN.md).

## What you need

- A pre-release CLI, 3.3.1b7 or later. It knows the `micropetal` board and installs `hidapi`.
- A pre-release firmware, 3.3.2b4 or later. It has the `firestarter_micropetal.hex` image.
  A stable CLI does not show the `micropetal` board.

Install the pre-release CLI:

```sh
pip install --pre firestarter
# or, with pipx:
pipx install --force --pip-args=--pre firestarter
```

## Install the firmware

> [!WARNING]
> **The PROM socket must be empty during the install.** The factory ROM loader controls the pins
> during the install, not Firestarter.

1. Disconnect the shield and remove the chip from the socket.
2. With the power off, put a shunt on J3 pins **3–4** (PF8/BOOT0 to VCC). Then connect USB or
   reset the board. BTN is not BOOT. **Never put a shunt on J3 5–6: it connects +5 V to GND.**
3. The PY32F071 ROM loader starts as a USB HID device (`ffff:0448`). Run:

   ```sh
   firestarter fw -i -b micropetal
   ```

   A pre-release CLI installs pre-release firmware by default.
4. Remove the power, remove the BOOT shunt, then connect the board again.

The CLI talks to the ROM loader itself. You do not need a vendor tool. The CLI keeps the
configuration region and the option bytes. It saves the whole flash to
`~/.firestarter/backups/` before the mass erase.

On Linux, your user must have access to the HID device. If the CLI cannot open `ffff:0448`, add a
udev rule for that USB ID.

SWD is available on J1: 1 GND, 2 PA14/SWCLK, 3 PA13/SWDIO, 4 VCC/reference. Use a
PY32F071-aware tool. Do not supply debugger power to a board that has USB power.

## A board with an older image

Older images report the board name `micropetal_uno`. The CLI does not know that name now, so
`firestarter fw` cannot update the board. Install the firmware again with BOOT0, as in
[Install the firmware](#install-the-firmware).

## Build from source

From the firmware repository root:

```sh
cmake -S platform/py32f071 -B build/micropetal -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build/micropetal
```

`micropetal` is the default `RURP_BOARD`. Add `-DRURP_DEV_TOOLS=ON` to include the development
commands, as in a pre-release image. The build writes `firestarter_micropetal.elf`, `.bin`,
`.hex` and `.map` to `build/micropetal/`. Use a complete GNU Arm toolchain with newlib.
