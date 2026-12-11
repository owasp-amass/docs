# :material-keyboard-tab: Shell Completion

Amass completes its command lines in bash, zsh, fish and PowerShell. Press Tab to see
what can come next: the subcommands, the commands of `amass lens`, `db`,
`review`, `ai` and `secrets`, and every flag, each shown with its help. A
flag's value is completed too when its help lists the choices (such as
`-format text|json`), and a file flag (`-config`, `-dir`, `-journal`)
completes file names.

## :material-download: Set it up once

```bash
amass completion install
```

This sets up the shell your `SHELL` names, or PowerShell on Windows. Name
the shell to choose another: `amass completion install zsh`.

| Shell | What `install` does |
| :--- | :--- |
| zsh | Adds a line to `~/.zshrc` that loads the completion (and `compinit`, if your `~/.zshrc` does not load it already) |
| bash | Adds a line to `~/.bashrc` that loads the completion |
| fish | Saves the script as `~/.config/fish/completions/amass.fish`, where fish loads it |
| powershell | Adds a line to the profile of each PowerShell installed (PowerShell 7 and Windows PowerShell), found by asking each one for `$PROFILE` |

Running it again changes nothing. The completion works in new shell
sessions; in the current one, `source ~/.zshrc` (or `~/.bashrc`, or
`. $PROFILE` in PowerShell) loads it.

To load it yourself instead, print the script:

```bash
eval "$(amass completion bash)"     # in ~/.bashrc
source <(amass completion zsh)      # in ~/.zshrc, after compinit
amass completion fish | source      # or save it in ~/.config/fish/completions/
```

```powershell
amass completion powershell | Out-String | Invoke-Expression   # in $PROFILE
```

## :material-laptop: Operating systems

Completion works in bash, zsh and fish on Linux and macOS, including the
bash 3.2 that macOS ships, and in PowerShell on Windows, macOS and Linux
(PowerShell 7 and Windows PowerShell 5.1). On Windows, bash under WSL or
Git Bash works too.

## :material-docker: With Docker Compose

The Compose directory has its own `amass` command, in `bin`, which runs the
command line in the Compose services from any directory: `amass lens
attack-paths -d example.com` runs `docker compose run --rm lens attack-paths
-d example.com` there. Set it up once from the Compose directory:

```bash
./bin/amass completion install       # Linux and macOS
bin\amass.cmd completion install     # Windows
```

This puts `bin` on your PATH and sets up completion in your shell, and it
works on Linux, macOS and Windows. Completion asks a running container (the
`mcp` or `engine` service) when there is one, which is quick, or starts a
short-lived one. Running `completion install` inside a container
(`docker compose run`) would only change that container, so use the
command in `bin`.

## :material-help-circle-outline: How it works

The script asks Amass for the choices each time you press Tab, so the
completion always matches the Amass you run. Amass reads each command's
flags from its own `-h` output the first time you complete it, and keeps
them in your user cache directory for that build of Amass. A new build
reads them afresh, so new commands and flags appear without anything to
update. Reading `-h` makes no network calls and never starts the engine.

zsh, fish and PowerShell show each choice's help beside it. bash has no place for help,
so Amass writes it into the list of choices and leaves it out once one
choice is left.
