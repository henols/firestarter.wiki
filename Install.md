<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Install

This page installs the stable release of the `firestarter` CLI and its firmware. For a
pre-release, refer to [Beta Channel](Beta-Channel).

## What you need

- An Arduino Uno, an Arduino Leonardo, or an Uno-shaped board with an ATmega328PB.
- An RURP shield, any revision.
- Python 3. `pip` tells you if your Python is too old for the CLI.
- avrdude. The CLI uses avrdude to write the firmware to the Arduino.

## Get avrdude

Install avrdude with the package manager of your system:

```bash
sudo apt install avrdude    # Debian and Ubuntu
brew install avrdude        # macOS
```

The Arduino IDE and PlatformIO also include avrdude. The CLI looks for `avrdude` on your `PATH`.
If avrdude is in a different directory, give it with `--avrdude-path`. With an old avrdude, the
CLI also needs `avrdude.conf`. By default it looks in the avrdude directory. Give a
different location with `-c` (`--avrdude-config-path`).

## Find your board flag

The CLI installs one firmware image for each type of board. Look at the main chip of your board:

| Your board | Board flag | Chip marking |
|---|---|---|
| Arduino Uno | `-b uno` | `ATMEGA328P` |
| Arduino Leonardo | `-b leonardo` | `ATMEGA32U4` |
| Uno-shaped board with a 328PB | `-b uno328pb` | `ATMEGA328PB`, with a **B** at the end |
| MicroPetal Uno | `-b micropetal` | `PY32F071`. Beta only. Refer to [MicroPetal Uno](MicroPetal-Uno). |

A 328PB board looks the same as an Uno. Only the chip marking is different. If avrdude stops with
a signature error, you used the wrong board flag.

## Install the CLI and the firmware

1. Install the CLI:

   ```bash
   pip install firestarter
   ```

   `pipx install firestarter` also works. It puts the CLI in its own environment.

2. Make sure that the CLI version is correct:

   ```bash
   firestarter --version
   ```

   A stable version has no `b` and no `rc` in it.

3. Connect the Arduino to the computer with a USB cable.

4. Install the firmware. Use your board flag:

   ```bash
   firestarter fw -i -b uno
   ```

5. Make sure that the board answers:

   ```bash
   firestarter fw
   firestarter hw
   ```

   `fw` shows the firmware version, the board and the port. `hw` shows the shield revision.
   These commands do not operate the chip socket.

   A Rev 2.0, 2.1, 2.2 or 2.3 shield shows `Rev 2.0-class`. This is correct.

When both commands answer, you can read a chip. Refer to [Reading Chips](Reading-Chips).

## Upgrade

Upgrade the CLI first, then the firmware. The CLI installs the firmware that agrees with it.

```bash
pip install --upgrade firestarter
firestarter fw -i -b <board>
```

`firestarter --version` and `firestarter fw` must show the same first two version numbers.

### From 2.0.x

- A chip database override from 2.0.x does not load. Write it again with the 3.x field names.
  Refer to [Your override file](Chip-Database#your-override-file).
- Shell completion changed from argcomplete to Click. Remove the line
  `eval "$(register-python-argcomplete firestarter)"`, and add the line from
  [Shell completion](Commands#shell-completion).

## Install a firmware file by hand

The CLI installs the firmware for you. To install a file by hand, download
`firestarter_<board>.hex` from the
[firmware releases](https://github.com/henols/firestarter_fw/releases) and write it to the
Arduino with avrdude. Use a release with the same first two version numbers as your CLI.

## If something goes wrong

Do these checks first:

1. Make sure that `firestarter --version` and `firestarter fw` show the same first two numbers.
2. Connect only one programmer to the computer. Or give the port with `-p`, for example
   `firestarter -p /dev/ttyACM0 fw`.
3. If the firmware install fails, make sure that you used the correct board flag.
4. Run the failed command again with `-v` for more output, for example `firestarter -v fw -i -b uno`.

If the problem continues, open an issue. Refer to [Contributing](Contributing) for what to include.
