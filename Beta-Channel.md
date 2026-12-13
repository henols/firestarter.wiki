<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Beta Channel

The beta channel gets new features and fixes before the stable release. A beta build can have
bugs, and a beta feature can change or go away without notice. Use the stable release for work
that matters. Refer to [Install](Install).

A beta version has a `b` and a number at the end, in the form `X.Y.ZbN`. On GitHub, a beta release
has the label "Pre-release", never "Latest". `firestarter --version`
shows the CLI version. `firestarter fw` shows the firmware version.

## Install the beta

1. Make a separate virtual environment. This keeps your stable install as it is.

   ```bash
   python3 -m venv firestarter-beta
   source firestarter-beta/bin/activate   # Windows: firestarter-beta\Scripts\activate
   ```

2. Install the newest pre-release of the CLI.

   ```bash
   pip install --pre firestarter
   ```

3. Install the firmware. Replace `<board>` with your
   [board flag](Install#find-your-board-flag). The MicroPetal Uno installs in a different way.
   Refer to [MicroPetal Uno](MicroPetal-Uno).

   ```bash
   firestarter fw -i -b <board>
   ```

A beta CLI selects beta firmware automatically. `fw` has no `--pre` option. To install a
stable firmware from a beta CLI, add `--stable` or `--firmware-version X.Y.Z`.

## What is new

The [CHANGELOG](https://github.com/henols/firestarter/blob/main/CHANGELOG.md) lists the changes in
each pre-release. A pre-release also has more `dev` commands for bench work. `firestarter dev
--help` lists them.

## Go back to stable

1. Deactivate the beta environment, or remove it.
2. In your stable environment, run `pip install firestarter`.
3. Install the stable firmware. `-f` installs it also when the beta firmware has a higher
   version number.

   ```bash
   firestarter fw -i -f -b <board>
   ```

## Report what you find

Run `firestarter dev test <chip>` on a chip and send the report. Refer to
[Testing Chips](Testing-Chips). For other problems, refer to [Contributing](Contributing).
