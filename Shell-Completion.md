<p align="left"><img src="https://raw.githubusercontent.com/henols/firestarter/main/images/branding/firestarter_logo_horizontal.png" alt="Firestarter EPROM Programmer" width="400"></p>

# Shell Completion

The `firestarter` CLI uses [Click](https://click.palletsprojects.com/en/stable/shell-completion/),
and Click supplies the tab completion. Tab completion completes the commands, the options and the
chip names. You do not have to install more software. You must turn on the completion one time
for your shell.

For a part number that more than one manufacturer uses, completion gives the name with `@` and the
manufacturer, for example `M2732A@ST`. Refer to [Naming a chip](Commands#naming-a-chip).

Each shell gets its completion script from this command, with the name of the shell:

```bash
_FIRESTARTER_COMPLETE=<shell>_source firestarter
```

## Bash

Click needs Bash 4.4 or later.

1. Add this line to `~/.bashrc`:

   ```bash
   eval "$(_FIRESTARTER_COMPLETE=bash_source firestarter)"
   ```

2. Open a new terminal, or run `source ~/.bashrc`.

## Zsh

1. Add this line to `~/.zshrc`:

   ```zsh
   eval "$(_FIRESTARTER_COMPLETE=zsh_source firestarter)"
   ```

2. Open a new terminal.

## Fish

1. Save the completion script in the completions directory of fish:

   ```fish
   mkdir -p ~/.config/fish/completions
   _FIRESTARTER_COMPLETE=fish_source firestarter > ~/.config/fish/completions/firestarter.fish
   ```

2. Open a new terminal. Fish loads the file automatically.

To try the completion in the current terminal only, run
`_FIRESTARTER_COMPLETE=fish_source firestarter | source`.

## PowerShell

PowerShell completion needs Click 8.5 or later. `pip show click` shows the version of Click. To
upgrade it in the Python environment of the CLI, run `pip install --upgrade click`.

1. Add these lines to your PowerShell profile. The `$PROFILE` variable gives the path of the
   profile.

   ```powershell
   $env:_FIRESTARTER_COMPLETE = "powershell_source"
   firestarter | Out-String | Invoke-Expression
   Remove-Item Env:\_FIRESTARTER_COMPLETE
   ```

2. Open a new PowerShell window.

The third line is necessary. While `_FIRESTARTER_COMPLETE` is set, `firestarter` prints the
completion script and does not do the command.

## pipx

The steps are the same for an install with pipx. The command name in the lines above must be the
name of the command on your `PATH`, which is `firestarter`.

## Coming from 2.0.x

Firestarter 2.0.x used argcomplete, with the line
`eval "$(register-python-argcomplete firestarter)"`. That line does not work with 3.x. Remove it,
and add the line for your shell from this page.
