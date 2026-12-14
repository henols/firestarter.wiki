<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Beta Channel

The beta channel gets new features and fixes before the stable release. A beta feature can
change or go away without notice.

A beta version has the form `X.Y.ZbN`. On GitHub, a beta release has the label "Pre-release".

## Install the beta

1. Make a separate virtual environment:

   ```bash
   python3 -m venv firestarter-beta
   source firestarter-beta/bin/activate   # Windows: firestarter-beta\Scripts\activate
   ```

2. Install the pre-release CLI:

   ```bash
   pip install --pre firestarter
   ```

3. Install the firmware. Refer to [Install the firmware](Install#2-install-the-firmware).

   ```bash
   firestarter fw -i -b <board>
   ```

A beta CLI installs beta firmware. To install a stable firmware from a beta CLI, add
`--stable` or `--firmware-version X.Y.Z`.

## What is new

The [CHANGELOG](https://github.com/henols/firestarter/blob/main/CHANGELOG.md) lists the changes in
each pre-release. A pre-release has more `dev` commands: `firestarter dev --help`.

## Go back to stable

1. Deactivate the beta environment, or remove it.
2. In your stable environment, run `pip install firestarter`.
3. Install the stable firmware. `-f` replaces a beta firmware with a higher version number.

   ```bash
   firestarter fw -i -f -b <board>
   ```

## Report what you find

Run `firestarter dev test <chip>` on a chip and send the report. Refer to
[Testing Chips](Testing-Chips). For other problems, refer to [Contributing](Contributing).
