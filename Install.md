<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Install

## Requirements

- A board:

  | Board | Board flag |
  |---|---|
  | Arduino Uno | `uno` |
  | Arduino Leonardo | `leonardo` |
  | Arduino Uno - 328PB | `uno328pb` |
  | MicroPetal Uno\* | `micropetal` |

  \* Beta.

- An RURP shield, any revision.
- Python 3.

## 1. Install the CLI

```bash
pip install firestarter          # stable
pip install --pre firestarter    # pre-release, for the MicroPetal Uno
```

With pipx:

```bash
pipx install firestarter
pipx install --force --pip-args=--pre firestarter    # pre-release
```

For the pre-release channel, refer to [Beta Channel](Beta-Channel).

## 2. Install the firmware

Remove the chip from the socket. Keep the socket empty during the install.

```bash
firestarter fw -i -b <board>
```

`-b` is optional. With more than one board connected, the CLI asks which one.

### Arduino boards

The install uses avrdude. If the CLI does not find avrdude, it offers to download it. To install
avrdude yourself:

```bash
sudo apt install avrdude    # Debian, Ubuntu
brew install avrdude        # macOS
```

To install a firmware file by hand, download `firestarter_<board>.hex` from the
[firmware releases](https://github.com/henols/firestarter_fw/releases). Use the same major and
minor version as the CLI. Then run the command for your board:

| Board | Command |
|---|---|
| `uno` | `avrdude -p atmega328p -c arduino -b 115200 -P <port> -D -U flash:w:firestarter_uno.hex:i` |
| `uno328pb` | `avrdude -p atmega328pb -c urclock -b 115200 -P <port> -D -U flash:w:firestarter_uno328pb.hex:i` |
| `leonardo` | `avrdude -p atmega32u4 -c avr109 -b 57600 -P <port> -D -U flash:w:firestarter_leonardo.hex:i` |

On the Leonardo, push reset, then run the command within 8 seconds. The bootloader can use a
different port.

### MicroPetal Uno

The first install needs the BOOT jumper:

1. Disconnect USB.
2. Put the BOOT jumper on J3 pins 1 and 3.
3. Connect USB.
4. Run `firestarter fw -i -b micropetal`.
5. Disconnect USB, remove the jumper, and connect USB.

Later installs do not need the jumper.

## 3. Check the installation

```bash
firestarter --version
firestarter fw
firestarter hw
```

The CLI and the firmware must have the same major and minor version. A Rev 2.0 to 2.3 shield
shows `Rev 2.0-class`.

Next: [Reading Chips](Reading-Chips).

## Upgrade

Upgrade the CLI first, then the firmware:

```bash
pip install --upgrade firestarter    # add --pre for a pre-release
firestarter fw -i -b <board>
```

### From an old CLI

- Write your override file again with the current field names. Refer to
  [Your override file](Chip-Database#your-override-file).
- Replace `eval "$(register-python-argcomplete firestarter)"` in your shell startup file with the
  line from [Shell completion](Commands#shell-completion).

## Troubleshooting

- `firestarter --version` and `firestarter fw` must show the same major and minor version.
- To select a board, give its port: `firestarter -p /dev/ttyACM0 fw`.
- Add `-v` for more output: `firestarter -v fw -i -b <board>`.

To report a problem, refer to [Contributing](Contributing).

## Build the firmware

Refer to [DEVELOPMENT.md](https://github.com/henols/firestarter_fw/blob/main/DEVELOPMENT.md) in the
firmware repository.
