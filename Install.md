<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Install

Start here, whatever board you have. This page installs the `firestarter` CLI on your computer
and the firmware on your board, and checks that they work together.

## What you need

- One of these boards:

  | Board | Board flag |
  |---|---|
  | Arduino Uno | `uno` |
  | Arduino Leonardo | `leonardo` |
  | Arduino Uno - 328PB | `uno328pb` |
  | MicroPetal Uno\* | `micropetal` |

  \* Beta.

- An RURP shield, any revision.
- Python 3. `pip` tells you if your Python is too old for the CLI.

## 1. Install the CLI

```bash
pip install firestarter
```

For the MicroPetal Uno, add `--pre`. Only a pre-release CLI knows the `micropetal` board.

`pipx install firestarter` also works. It puts the CLI in its own environment. For a pre-release
with pipx, use `pipx install --force --pip-args=--pre firestarter`.

Make sure that the CLI answers:

```bash
firestarter --version
```

A stable version has no `b` and no `rc` in it. To try a pre-release, refer to
[Beta Channel](Beta-Channel).

## 2. Install the firmware

1. Remove the chip from the socket. Keep the socket empty during the install.
2. Connect the board to the computer with a USB cable.
3. Install the firmware. Use your board flag, for example:

   ```bash
   firestarter fw -i -b uno
   ```

The newest CLI finds the board itself, so `-b` is optional: it then only checks your flag
against the board that it finds. With more than one board attached, it asks which one.

Read the board notes for your board before the first install.

### Board notes

#### Arduino boards

The CLI installs the firmware with avrdude. If avrdude stops with a signature error, you used the
wrong board flag.

To get avrdude, use the package manager of your system:

```bash
sudo apt install avrdude    # Debian and Ubuntu
brew install avrdude        # macOS
```

The newest CLI looks for avrdude on your `PATH`, in the Arduino IDE and in PlatformIO. If it finds
none, it asks, then downloads avrdude for your computer to `~/.firestarter/tools/`. An older CLI
looks only on your `PATH`.

You can also install a firmware file by hand. Download `firestarter_<board>.hex` from the
[firmware releases](https://github.com/henols/firestarter_fw/releases) and write it with avrdude.
Use a release with the same first two version numbers as your CLI.

#### MicroPetal Uno

For the first install, put the board in boot mode:

1. Disconnect USB.
2. Put the BOOT jumper on J3 pins 1 and 3.
3. Connect USB.
4. Install the firmware as above.
5. Disconnect USB, remove the jumper, and connect USB again.

Later installs do not need the jumper. If the CLI tells you to fit the BOOT jumper, do these
steps again.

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
[DEVELOPMENT.md](https://github.com/henols/firestarter_fw/blob/main/DEVELOPMENT.md) in the
firmware repository.
