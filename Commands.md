<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Commands

This page lists the commands of the `firestarter` CLI. Each command accepts `--help`.

```bash
firestarter [OPTIONS] COMMAND [ARGS]
```

## Global options

Put these options before the command, for example `firestarter -p /dev/ttyACM0 read AM27C256`.

| Option | What it does |
|---|---|
| `-p`, `--port` | Use this serial port for this command. |
| `-v`, `--verbose` | Show more output. |
| `--version` | Show the CLI version. |

## Chip commands

| Command | What it does | Page |
|---|---|---|
| `search` | Finds chips in the database by part number. | [Reading Chips](Reading-Chips) |
| `list` | Lists all chips in the database. | [Reading Chips](Reading-Chips) |
| `info` | Shows the database data, the pin layout and the jumper settings of a chip. | [Reading Chips](Reading-Chips) |
| `id` | Reads the manufacturer and device ID of the chip. | [Reading Chips](Reading-Chips) |
| `read` | Reads a chip to a file. | [Reading Chips](Reading-Chips) |
| `blank` | Tells you if a chip is blank. | [Writing and Verifying](Writing-and-Verifying) |
| `write` | Writes a binary file to a chip. | [Writing and Verifying](Writing-and-Verifying) |
| `verify` | Compares a chip with a file. | [Writing and Verifying](Writing-and-Verifying) |
| `erase` | Erases a chip, if the chip family has an erase command. | [Writing and Verifying](Writing-and-Verifying) |

## Naming a chip

The chip commands find a chip by its name in the database. Case is not important. You can give:

- The full database name, for example `W27C512,W27E512`.
- One of its part numbers, for example `W27C512`.
- A part number without its mode in brackets, for example `DS1220` for `DS1220(RW)`.

Some part numbers are in the database for more than one manufacturer, for example `M2732A` (INTEL,
SGS-THOMSON and ST). These rows can use different VPP, timing or chip ID. To select one
manufacturer, add `@` and the manufacturer to the part number:

```bash
firestarter read M2732A@ST
```

The manufacturer is not case sensitive. You can give the start of the manufacturer name if no other
manufacturer starts the same way, for example `27C128@MICROCHIP` for `MICROCHIP memory`.

If a name selects chips that program differently, `read`, `write`, `verify`, `blank`, `erase`, `id`
and `dev test` stop before they use the programmer. The error message gives the name for each chip:

```
Error: 'M2732A' names chips that program differently. Name one: 'M2732A@INTEL', 'M2732A@SGS-THOMSON', 'M2732A@ST'.
```

`info` shows the first chip and gives the names of the other chips. In the tables of `list`, `search`
and `id`, a `*` after a name shows that the name needs `@MANUFACTURER`.

## Board commands

| Command | What it does | Page |
|---|---|---|
| `fw` | Shows the firmware version. `-i` installs the firmware. | [Install](Install) |
| `hw` | Shows the hardware revision of the shield. | [Shield Revisions](Shield-Revisions) |
| `vpp`, `vpe` | Show the voltage of the VPP and VPE rails while you set the potentiometer. | [Shield Revisions](Shield-Revisions) |
| `config` | Shows or sets the revision override and the resistor values on the board. | [Shield Revisions](Shield-Revisions) |
| `cal` | Calibrates the voltage readings of the board against a multimeter. | [Shield Revisions](Shield-Revisions#calibrate-the-voltage-readings) |

## Diagnostic commands

| Command | What it does | Page |
|---|---|---|
| `dev test` | Tests a chip on your hardware and makes a report. | [Testing Chips](Testing-Chips) |
| `dev read` | Reads a chip and shows the data on the screen. | [Reading Chips](Reading-Chips) |

A pre-release has more commands, for example `ram-test` for SRAM and more `dev` commands. Refer
to [Beta Channel](Beta-Channel).

## Files

The CLI keeps its files in `~/.firestarter`. If you set the environment variable
`FIRESTARTER_CONFIG_DIR`, it uses that directory.

| File | Contents |
|---|---|
| `config.json` | The serial port and the avrdude path that the CLI found last. The CLI writes it. You do not edit it. |
| `database.json` | Your own chip entries. They have priority over the shipped database. Refer to [Chip Database](Chip-Database#your-override-file). |
| `pin-maps.json` | Your own pin maps. They have priority over the shipped pin maps. |

## Shell completion

Tab completion completes the commands, the options and the chip names. Turn it on one time for
your shell:

| Shell | What to do |
|---|---|
| Bash | Add `eval "$(_FIRESTARTER_COMPLETE=bash_source firestarter)"` to `~/.bashrc`. |
| Zsh | Add `eval "$(_FIRESTARTER_COMPLETE=zsh_source firestarter)"` to `~/.zshrc`. |
| Fish | Run `mkdir -p ~/.config/fish/completions`, then `_FIRESTARTER_COMPLETE=fish_source firestarter > ~/.config/fish/completions/firestarter.fish`. |

Then open a new terminal. The steps are the same for an install with pipx. For a part number that more than one
manufacturer uses, completion gives the name with `@`, for example `M2732A@ST`.

For PowerShell, add these three lines to your profile (`$PROFILE`). The third
line is necessary: while the variable is set, `firestarter` prints the script and does not run.

```powershell
$env:_FIRESTARTER_COMPLETE = "powershell_source"
firestarter | Out-String | Invoke-Expression
Remove-Item Env:\_FIRESTARTER_COMPLETE
```

If PowerShell completion does not work, upgrade Click: `pip install --upgrade click`.
