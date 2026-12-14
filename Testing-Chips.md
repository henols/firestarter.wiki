<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Testing Chips

`firestarter dev test` tests one chip and makes a report. The report shows if the database entry
for that chip works.

The chips that passed are in
[VALIDATED-EPROMS.md](https://github.com/henols/firestarter/blob/main/VALIDATED-EPROMS.md). Before
you test, look at the
[open chip test reports](https://github.com/henols/firestarter/issues?q=is%3Aissue+is%3Aopen+label%3Adev-test).
If your chip has an open report, add a comment to it.

```bash
firestarter dev test <chip>
```

## WARNING: the test writes to the chip

**`dev test` writes to the chip each time that it runs, with no confirmation. Use a blank chip,
or a chip with data that you do not need.**

- A **UV-EPROM** gets one small slot for each run, from the top of the chip down. The rest of the
  chip does not change. The report shows the number of slots that are left.
- **All other chips** get a full write. All data on the chip is lost.

Before the test, do the steps in
[Prepare the programmer](Reading-Chips#prepare-the-programmer).

## What the test does

The test runs each operation that the chip supports: write, read back, compare, erase and blank
check. It gives a result for each step.

It does the write and compare three times, reads the chip three times, and compares the runs. A
difference between runs shows a setup problem, for example a low supply voltage or a bad contact.

`--fast` does one write and compare only. A `--fast` report is not accepted as evidence that a
chip works.

The exit code is 0 when all steps pass, 2 for a marginal result, and 1 for a failure. A chip ID
that does not agree with the database is a failure.

## The report

The test writes the report to `~/.firestarter/reports/`, as `dev-test-<chip>.json` and
`dev-test-<chip>.md`.

At the end, the test offers to file the report as a public GitHub issue. With the `gh` CLI
logged in, it files the issue, or comments on an existing issue for the same result. Without `gh`,
it prints a link to a filled-in issue form. `--submit` files the report with no question.

## Report by hand

If the submit step fails, open an issue at
[henols/firestarter](https://github.com/henols/firestarter/issues). Include the data that
[Contributing](Contributing#report-a-problem) lists, and also:

- The part number and the manufacturer marking on the chip.
- All output of the test.
- Special conditions, for example a chip from a used board, bent pins, or a socket adapter.

## What happens to a report

A maintainer compares each report with the datasheet of the chip. A chip that passes goes into
the validated list. A failure report can get a database entry corrected.
