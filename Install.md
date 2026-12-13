<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Install

Start here, whatever board you have. This page installs the `firestarter` CLI on your computer
and the firmware on your board, and checks that they work together.

## What you need

- One of these boards. Look at the main chip of your board to find its board flag:

  | Your board | Board flag | Chip marking | Notes |
  |---|---|---|---|
  | Arduino Uno | `uno` | `ATMEGA328P` | |
  | Arduino Leonardo | `leonardo` | `ATMEGA32U4` | |
  | Uno-shaped board with a 328PB | `uno328pb` | `ATMEGA328PB`, with a **B** at the end | It looks the same as an Uno. Only the chip marking is different. |
  | MicroPetal Uno | `micropetal` | `PY32F071` | Beta only. It needs a pre-release CLI. |

- An RURP shield, any revision.
- Python 3. `pip` tells you if your Python is too old for the CLI.
- For an Arduino board only: avrdude. The newest CLI can download it for you. Refer to
  [Get avrdude](#get-avrdude).

## 1. Install the CLI

For an Arduino board, install the stable release:

```bash
pip install firestarter
```

For the MicroPetal Uno, install the newest pre-release. A stable CLI does not know the
`micropetal` board.

```bash
pip install --pre firestarter
```

`pipx install firestarter` also works. It puts the CLI in its own environment. For a pre-release
with pipx, use `pipx install --force --pip-args=--pre firestarter`.

Make sure that the CLI answers:

```bash
firestarter --version
```

A stable version has no `b` and no `rc` in it. To try a pre-release on an Arduino board, refer to
[Beta Channel](Beta-Channel).

## 2. Install the firmware

Do the steps for your board.

### Arduino Uno, Leonardo and 328PB boards

1. Connect the Arduino to the computer with a USB cable.
2. Install the firmware. Use your board flag, for example:

   ```bash
   firestarter fw -i -b uno
   ```

The newest CLI finds the board itself, so `-b` is optional: it then only checks your flag
against the board that it finds. With more than one board attached, it asks which one.

If avrdude stops with a signature error, you used the wrong board flag.

#### Get avrdude

Install avrdude with the package manager of your system:

```bash
sudo apt install avrdude    # Debian and Ubuntu
brew install avrdude        # macOS
```

The newest CLI looks for avrdude on your `PATH`, in the Arduino IDE and in PlatformIO. If it finds
none, it asks, then downloads avrdude for your computer to `~/.firestarter/tools/`. An older CLI
looks only on your `PATH`: install avrdude with the commands above first.

### MicroPetal Uno (beta)

**WARNING: Nobody has checked the socket commands of the MicroPetal on real hardware.** Read,
write, erase, chip ID and lock status all drive the socket. Before you put a chip in the socket,
do sections 1 to 3 of the
[board-arrival checklist](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/BRING-UP.md).

**WARNING: The PROM socket must be empty during each firmware install.** The factory ROM loader
controls the pins during the install, not Firestarter. Disconnect the shield and remove the chip
from the socket before you run `firestarter fw -i`.

The MicroPetal does not use avrdude. The CLI talks to the ROM loader of the board itself, so you
do not need a vendor tool. The CLI keeps the configuration region and the option bytes. It saves
the whole flash to `~/.firestarter/backups/` before it erases the flash.

#### MicroPetal: first install

Do these steps when the board has no Firestarter firmware, or an early pre-release without the
ROM touch. That firmware cannot start the ROM loader, so you must set the BOOT shunt one time.

1. Disconnect the shield and remove the chip from the socket.
2. With the power off, put a shunt on J3 pins **3–4** (PF8/BOOT0 to VCC). Then connect USB or
   reset the board. BTN is not BOOT.

   **WARNING: Never put a shunt on J3 pins 5–6. It connects +5 V to GND.**

3. The PY32F071 ROM loader starts as a USB HID device (`ffff:0448`). Run:

   ```bash
   firestarter fw -i -b micropetal
   ```

   The newest CLI finds the board in its ROM loader without `-b`.

4. Remove the power, remove the BOOT shunt, then connect the board again.

After this install, the board has firmware with the ROM touch. You do not need the BOOT shunt
again.

#### MicroPetal: update the firmware

Firestarter firmware with the ROM touch can restart the board in its ROM loader when the CLI
asks. The CLI opens the serial port at 1200 baud and drops DTR. You do not need the BOOT shunt.

1. Disconnect the shield and remove the chip from the socket. Keep USB connected.
2. Run:

   ```bash
   firestarter fw -i -b micropetal
   ```

   The CLI reads the firmware version on the board. If a newer release is available, it restarts
   the board in its ROM loader and installs the release. `firestarter fw` without `-i` asks
   before it installs. Add `--force` to install the same version again.
3. The CLI shows one of these messages at the end:
   - `The programmer restarted with the new firmware.` The board is ready.
   - `Disconnect and reconnect USB to start the new firmware.` The new firmware has no ROM touch
     (an early pre-release). Disconnect and connect USB. The next update needs the BOOT shunt.

The CLI sends the ROM touch only to a port where the firmware identified itself as `micropetal`.
The same touch resets an Arduino Leonardo into its bootloader, so `--port` alone never starts it.

If the CLI shows `did not restart in its ROM loader`, the board has firmware without the ROM
touch. Do the steps in [MicroPetal: first install](#micropetal-first-install). If the board now
shows no serial port, it can be in its ROM loader: disconnect and connect USB.

If a second board is in its ROM loader, the CLI stops and installs nothing. Disconnect the other
board first.

#### MicroPetal: Linux access to the ROM loader

If the CLI cannot open `ffff:0448`, give your user access to the device. Put these lines in
`/etc/udev/rules.d/70-micropetal.rules`:

```
SUBSYSTEM=="hidraw", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="0448", TAG+="uaccess"
SUBSYSTEM=="usb", ATTRS{idVendor}=="ffff", ATTRS{idProduct}=="0448", TAG+="uaccess"
```

Then run `sudo udevadm control --reload-rules && sudo udevadm trigger`, and connect the board
again.

#### MicroPetal: a board with an older image

Older images report the board name `micropetal_uno`. The CLI does not know that name now, so
`firestarter fw` cannot update the board. Do the steps in
[MicroPetal: first install](#micropetal-first-install).

#### MicroPetal: SWD

SWD is on J1: 1 GND, 2 PA14/SWCLK, 3 PA13/SWDIO, 4 VCC/reference. Use a PY32F071-aware tool. Do
not supply debugger power to a board that has USB power.

## 3. Check the board

```bash
firestarter fw
firestarter hw
```

`fw` shows the firmware version, the board and the port. `hw` shows the shield revision. These
commands do not operate the chip socket.

A Rev 2.0, 2.1, 2.2 or 2.3 shield shows `Rev 2.0-class`. This is correct.

When both commands answer, you can read a chip. Refer to [Reading Chips](Reading-Chips).

## Upgrade

Upgrade the CLI first, then the firmware. The CLI installs the firmware that agrees with it.

```bash
pip install --upgrade firestarter        # add --pre for the MicroPetal
firestarter fw -i -b <board>
```

`firestarter --version` and `firestarter fw` must show the same first two version numbers.

### From an old CLI

An old CLI used other field names in the chip database override and argcomplete for shell
completion.

- If your override file does not load, write it again with the current field names. Refer to
  [Your override file](Chip-Database#your-override-file).
- Remove the line `eval "$(register-python-argcomplete firestarter)"` from your shell startup
  file, and add the line from [Shell completion](Commands#shell-completion).

## Install a firmware file by hand

The CLI installs the firmware for you. For an Arduino board, you can also download
`firestarter_<board>.hex` from the
[firmware releases](https://github.com/henols/firestarter_fw/releases) and write it with avrdude.
Use a release with the same first two version numbers as your CLI.

## If something goes wrong

Do these checks first:

1. Make sure that `firestarter --version` and `firestarter fw` show the same first two numbers.
2. With more than one board attached, the newest CLI asks which one. Without a terminal, or
   with an older CLI, connect only one board, or give the port with `-p`, for example
   `firestarter -p /dev/ttyACM0 fw`.
3. If the firmware install fails, make sure that you used the correct board flag.
4. Run the failed command again with `-v` for more output, for example `firestarter -v fw -i -b uno`.

If the problem continues, open an issue. Refer to [Contributing](Contributing) for what to include.

## Build the firmware yourself

The build steps are in
[DEVELOPMENT.md](https://github.com/henols/firestarter_fw/blob/main/DEVELOPMENT.md) and, for the
MicroPetal, in
[platform/py32f071/README.md](https://github.com/henols/firestarter_fw/blob/main/platform/py32f071/README.md)
in the firmware repository.
