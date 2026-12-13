<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# MicroPetal Uno (beta)

The MicroPetal Uno is an Uno-shaped board with a PY32F071 microcontroller. Its board flag is
`micropetal`. Only a pre-release supports it.

**WARNING: Nobody has checked the socket commands of the MicroPetal on real hardware.** Read,
write, erase, chip ID and lock status all drive the socket. Before you put a chip in the socket,
do sections 1 to 3 of the
[board-arrival checklist](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/BRING-UP.md).

## What you need

- A pre-release CLI, 3.3.1b8 or later. It knows the `micropetal` board, installs `hidapi` and
  sends the ROM touch (see [Update the firmware](#update-the-firmware)). CLI 3.3.1b7 knows the
  board, but it always needs the BOOT shunt.
- A pre-release firmware, 3.3.2b6 or later. It has the `firestarter_micropetal.hex` image and the
  ROM touch. A stable CLI does not show the `micropetal` board.

Install the pre-release CLI:

```sh
pip install --pre firestarter
# or, with pipx:
pipx install --force --pip-args=--pre firestarter
```

> [!WARNING]
> **The PROM socket must be empty during each firmware install.** The factory ROM loader controls
> the pins during the install, not Firestarter. Disconnect the shield and remove the chip from the
> socket before you run `firestarter fw -i`.

## Install the firmware for the first time

Use these steps when the board has no Firestarter firmware, or firmware 3.3.2b5 or earlier. That
firmware cannot start the ROM loader, so you must set the BOOT shunt one time.

1. Disconnect the shield and remove the chip from the socket.
2. With the power off, put a shunt on J3 pins **3–4** (PF8/BOOT0 to VCC). Then connect USB or
   reset the board. BTN is not BOOT.

   **WARNING: Never put a shunt on J3 pins 5–6. It connects +5 V to GND.**

3. The PY32F071 ROM loader starts as a USB HID device (`ffff:0448`). Run:

   ```sh
   firestarter fw -i -b micropetal
   ```

4. Remove the power, remove the BOOT shunt, then connect the board again.
5. Make sure that the board answers: `firestarter fw` shows the board `micropetal`.

After this install, the board has firmware with the ROM touch. You do not need the BOOT shunt
again.

## Update the firmware

Firmware 3.3.2b6 and later can restart the board in its ROM loader when the CLI asks. This is the
ROM touch: the CLI opens the serial port at 1200 baud and drops DTR. You do not need the BOOT
shunt.

1. Disconnect the shield and remove the chip from the socket. Keep USB connected.
2. Run:

   ```sh
   firestarter fw -i -b micropetal
   ```

   The CLI reads the firmware version on the board. If a newer release is available, it restarts
   the board in its ROM loader and installs the release. `firestarter fw` without `-i` asks
   before it installs. Add `--force` to install the same version again.
3. The CLI shows one of these messages at the end:
   - `The programmer restarted with the new firmware.` The board is ready.
   - `Disconnect and reconnect USB to start the new firmware.` The new firmware has no ROM touch
     (3.3.2b5 or earlier). Disconnect and connect USB. The next update needs the BOOT shunt.

The CLI sends the ROM touch only to a port where the firmware identified itself as `micropetal`.
The same touch resets an Arduino Leonardo into its bootloader, so `--port` alone never starts it.

If the CLI shows `did not restart in its ROM loader`, the board has firmware without the ROM touch.
Do the steps in [Install the firmware for the first time](#install-the-firmware-for-the-first-time).
If the board now shows no serial port, it can be in its ROM loader: disconnect and connect USB.

If a second board is in its ROM loader, the CLI stops and installs nothing. Disconnect the other
board first.

## About the install

The CLI talks to the ROM loader itself. You do not need a vendor tool. The CLI keeps the
configuration region and the option bytes. It saves the whole flash to
`~/.firestarter/backups/` before it erases the flash.

### Linux: access to the ROM loader

If the CLI cannot open `ffff:0448`, give your user access to the device. Put these lines in
`/etc/udev/rules.d/70-micropetal.rules`:

```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="0448", TAG+="uaccess"
SUBSYSTEM=="usb", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="0448", TAG+="uaccess"
```

Then run `sudo udevadm control --reload-rules && sudo udevadm trigger`, and connect the board
again.

### SWD

SWD is on J1: 1 GND, 2 PA14/SWCLK, 3 PA13/SWDIO, 4 VCC/reference. Use a PY32F071-aware tool. Do
not supply debugger power to a board that has USB power.

## A board with an older image

Older images report the board name `micropetal_uno`. The CLI does not know that name now, so
`firestarter fw` cannot update the board. Install the firmware again with the BOOT shunt, as in
[Install the firmware for the first time](#install-the-firmware-for-the-first-time).

## Build the firmware yourself

The build steps are in
[platform/py32f071/README.md](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/README.md)
in the firmware repository.
