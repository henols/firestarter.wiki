# MicroPetal Uno — experimental installation

**Beta only. The socket commands are enabled in the released image, but nobody has checked them
on real hardware.** Read, write, erase, chip ID, the SDP commands and lock status all drive the
socket. Do the [board-arrival checklist](MicroPetal-Bring-up) before you put a chip in the socket.

The board name is `micropetal`. The pin map, the assembly assumptions and the design decisions are
in the [firmware design record](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/DESIGN.md).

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
   reset the board. BTN is not BOOT. **Never put a shunt on J3 5–6: it connects +5 V to GND.**
3. The PY32F071 ROM loader starts as a USB HID device (`ffff:0448`). Run:

   ```sh
   firestarter fw -i -b micropetal
   ```

   A pre-release CLI installs pre-release firmware by default.
4. Remove the power, remove the BOOT shunt, then connect the board again.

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
`~/.firestarter/backups/` before the mass erase.

On Linux, your user must have access to the HID device. If the CLI cannot open `ffff:0448`, add a
udev rule for that USB ID.

SWD is available on J1: 1 GND, 2 PA14/SWCLK, 3 PA13/SWDIO, 4 VCC/reference. Use a
PY32F071-aware tool. Do not supply debugger power to a board that has USB power.

## A board with an older image

Older images report the board name `micropetal_uno`. The CLI does not know that name now, so
`firestarter fw` cannot update the board. Install the firmware again with the BOOT shunt, as in
[Install the firmware for the first time](#install-the-firmware-for-the-first-time).

## Build from source

From the firmware repository root:

```sh
pio run -e micropetal
PLATFORMIO_BUILD_FLAGS="-D DEV_TOOLS=1" pio run -e micropetal   # with the development commands, as in a pre-release image
```

The build writes `firestarter_micropetal.hex`, `.bin`, `.elf` and `.map` to
`.pio/build/micropetal/`. It needs cmake, ninja and a complete GNU Arm toolchain with newlib on
`PATH`. The `micropetal` env runs the CMake project in `platform/py32f071`, so CI, the releases and
a local build make the image the same way. A plain `pio run` builds only the AVR boards.

The `micropetal` env builds the image with the ROM touch. Its USB identity is set in
`[micropetal_base]` of `platformio.ini`:

| Key | Default | Value |
|---|---|---|
| `custom_usb_vid` | `0x1209` | USB vendor ID, hexadecimal, at most 4 digits |
| `custom_usb_pid` | `0x0001` | USB product ID, hexadecimal, at most 4 digits |
| `custom_usb_manufacturer` | `Firestarter` | Manufacturer string, printable ASCII, 1 to 126 characters |
| `custom_usb_product` | `Firestarter PY32F071` | Product string, printable ASCII, 1 to 126 characters |

The CLI finds the board by the manufacturer string `Firestarter`. If you change
`custom_usb_manufacturer`, give the port with `--port`. After a ROM-touch install, the CLI then
cannot see that the board restarted, and it tells you to disconnect and connect USB.

`pio run -e micropetal -t upload` does not work. To install, use a release image with
`firestarter fw -i -b micropetal`. A locally built image needs SWD or a vendor tool.

Without PlatformIO, run CMake directly:

```sh
cmake -S platform/py32f071 -B build/micropetal -G Ninja -DCMAKE_BUILD_TYPE=Release \
      -DRURP_MICROPETAL_ROM_TOUCH=ON
cmake --build build/micropetal
```

Without `-DRURP_MICROPETAL_ROM_TOUCH=ON`, the image has no ROM touch, and each install needs the
BOOT shunt. Add `-DRURP_DEV_TOOLS=ON` to include the development commands. The CMake variables
`RURP_USB_VID`, `RURP_USB_PID`, `RURP_USB_MANUFACTURER` and `RURP_USB_PRODUCT` set the USB
identity.
