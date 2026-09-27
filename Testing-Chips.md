<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Testing Chips

The database has 746 chips, but only a small number of them passed a test on real hardware.
`firestarter dev test` tests one chip on your programmer and makes a report. Your report tells the
project if the database entry for that chip works.

The chips that passed are in
[VALIDATED-EPROMS.md](https://github.com/henols/firestarter/blob/main/VALIDATED-EPROMS.md). Before
you test, look at [Known Issues](Known-Issues). Your chip can already have an open report. A
comment on that report helps more than a new report.

```bash
firestarter dev test <chip>
```

`dev test` is in the stable release. It is in the `dev` group, but it is a normal user command.

## WARNING: the test writes to the chip

**`dev test` writes to the chip each time that it runs. It does not ask you first, and it has no
read-only mode. Use a blank chip, or a chip with data that you do not need.**

- A **UV-EPROM** gets one 256-byte slot for each run. The slots start at the top of the chip and
  go down. The rest of the chip does not change. A 64 KiB chip has 256 slots. The report shows the
  number of slots that are left. You can test a UV-EPROM that has data, if it has free slots.
- **All other chips** get a full write. All data on the chip is lost.

Before the test, set the jumpers and the voltage for the chip. Refer to
[Shield Revisions](Shield-Revisions).

## What the test does

The test runs each operation that the chip supports: write, read back, compare, erase and blank
check. It gives a result for each step.

It does the write and compare three times, and it reads the chip three times. Then it compares the
runs. A difference between runs can show a problem in the setup, for example a low supply voltage or
a bad socket contact. Such a problem is not a fault of the chip.

`--fast` does one write and compare only. It is a weaker test: with one run, there is nothing to
compare. The project does not use a `--fast` report as evidence that a chip works. Use `--fast` only to
try something quickly.

The exit code is 0 when all steps pass, 2 for a marginal result, and 1 for a failure. A chip ID
that does not agree with the database is a failure.

## The report

The test writes the report to `~/.firestarter/reports/`, as `dev-test-<chip>.json` and
`dev-test-<chip>.md`.

At the end, the test asks you if it can file the report as a GitHub issue:

- If the `gh` CLI is installed and logged in, it files the issue for you. If an issue for the same
  result exists, it adds a comment to that issue.
- If `gh` is not available, it prints a link that opens a filled-in issue form.

`--submit` files the report with no question. This makes a public issue.

## Report by hand

If the submit step fails, open an issue at
[henols/firestarter](https://github.com/henols/firestarter/issues). Include:

- The part number and the manufacturer marking on the chip.
- All output of the test.
- Your board, and the shield revision from `firestarter hw`.
- The output of `firestarter --version` and `firestarter fw`.
- Special conditions, for example a chip from a used board, bent pins, or a socket adapter.

Use a CLI and firmware with the same first two version numbers. A mixed pair can fail steps for a
reason that is not the chip.

## What happens to a report

A report does not change the database automatically. A maintainer compares each report with the
datasheet of the chip. A chip that passes goes into the validated list. A failure report is as
useful as a pass, because it can get a database entry corrected.
