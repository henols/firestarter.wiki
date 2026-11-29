<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Contributing

## Report a problem

Report each problem and each feature request in the issue tracker of
[henols/firestarter](https://github.com/henols/firestarter/issues). This tracker is for all parts
of Firestarter. The `firestarter_app`, `firestarter_fw` and `firestarter_ui` repositories do not
accept issues.

Before you report, look at [Known Issues](Known-Issues). If your problem has an open issue, add
a comment to that issue.

Include this data in the report:

- The output of `firestarter --version` and `firestarter fw`.
- Your board: `uno`, `leonardo` or `uno328pb`, and the shield revision from `firestarter hw`.
- The command that failed, and all its output. Run the command with `-v` for more output.
- Your operating system and its version.
- For a firmware install problem, the output of `avrdude -v`.

Firestarter has no private channel for security reports. Report them in the same tracker.

## Report a chip test

To test a chip and send the result, use `firestarter dev test`. Refer to
[Testing Chips](Testing-Chips).

## Send a pull request

Send a pull request to the repository that has the code that you change:

| Change | Repository |
|---|---|
| The CLI and the chip database | [firestarter_app](https://github.com/henols/firestarter_app) |
| The firmware | [firestarter_fw](https://github.com/henols/firestarter_fw) |
| The desktop UI | [firestarter_ui](https://github.com/henols/firestarter_ui) |
| The change log, the validated-chip list and the project page | [firestarter](https://github.com/henols/firestarter) |

For a change in more than one repository, open one issue in `firestarter`. Refer to that issue
in each pull request.

## Set up a development install

- CLI: refer to
  [DEVELOPMENT.md](https://github.com/henols/firestarter_app/blob/main/DEVELOPMENT.md) in
  firestarter_app.
- Firmware: refer to
  [DEVELOPMENT.md](https://github.com/henols/firestarter_fw/blob/main/DEVELOPMENT.md) in
  firestarter_fw. The other technical documents are listed in the
  [firestarter_fw README](https://github.com/henols/firestarter_fw#readme).
- Desktop UI: refer to the
  [firestarter_ui README](https://github.com/henols/firestarter_ui#readme). The UI runs the
  `firestarter` CLI for each operation.
