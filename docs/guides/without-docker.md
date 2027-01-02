# :material-laptop: Run Amass without Docker

Everything Amass does can run straight on your computer: the engine, the web
interface, the commands and the connection for AI assistants. There's no
database to install and nothing to configure.

| Program | What it does | When you need it |
| :--- | :--- | :--- |
| `amass` | Every command | Always |
| `amass engine` | Collects | To enumerate. `amass enum` starts it by itself; the web interface needs it running |
| `amass-mcp-http` | Serves the web interface, and AI assistants | For `amass viz`, or an assistant |

[Docker Compose](../docker/index.md) is the better choice for a team, or for a
database that grows for months: see
[what it adds](#what-docker-compose-adds).

## 1. Install the two programs

You need an up-to-date [Go](https://go.dev).

```bash
CGO_ENABLED=0 go install github.com/owasp-amass/amass/v6/cmd/amass@latest
CGO_ENABLED=0 go install github.com/owasp-amass/amass/v6/cmd/amass-mcp-http@latest
```

In PowerShell on Windows, run `$env:CGO_ENABLED = "0"` first, and the two
commands without `CGO_ENABLED=0`.

Go puts them in `~/go/bin` (`%USERPROFILE%\go\bin` on Windows), which must be
on your `PATH`. Check which version answers:

```bash
amass -version
```

If it isn't version 6, an older Amass comes first on your `PATH`. To list them
all, run `which -a amass`, or `where.exe amass` on Windows.

!!! tip "From a copy of the source"
    In your checkout of the
    [Amass repository](https://github.com/owasp-amass/amass), run
    `CGO_ENABLED=0 go install ./cmd/amass ./cmd/amass-mcp-http`.

## 2. Start the engine and the web server

Each keeps running, so give each a terminal. The engine first:

```bash
amass engine
```

Then, in a second terminal, the web server:

```bash
amass-mcp-http
```

It's ready when it says:

```text
mcp: amass viz prints a link that opens the web interface
```

Both answer only programs on your own computer.

## 3. Open the web interface

In a third terminal:

```bash
amass viz -operator
```

Open the link it prints. It works for eight hours; run the command again for
a new one. Anyone who has the link can do what you can, so don't share it.

To enumerate, press **New enumeration** on the **Enumerations** page. Amass
shows what it would do, and begins when you confirm. [Web interface](../usage/viz.md)
describes every page.

## 4. Or work from the terminal

The commands use the same engine and database, so what you collect here shows
up in the web interface too:

```bash
amass enum -d example.com
amass lens report -d example.com
```

Without an engine running, `amass enum` starts one, which stays running
afterwards.

!!! warning "Only test what you are allowed to"
    Enumerations are passive unless you ask for an active one. Use active
    collection only on systems you're authorized to test.

## 5. Stop

Press ++ctrl+c++ in each of the two terminals. What you collected is kept, and
is there the next time you start them.

An engine that `amass enum` started has no terminal. Stop it with
`pkill -f "amass engine"` on macOS and Linux, or
`Stop-Process -Name amass` in PowerShell.

## Where everything is kept

One folder holds the database, the configuration, the logs and the web
server's tokens:

| System | Folder |
| :--- | :--- |
| macOS | `~/Library/Application Support/amass` |
| Linux | `~/.config/amass` |
| Windows | `%AppData%\amass` |

To start over, stop both programs and move the folder away.

### Use another folder

For a separate engagement, or just to try things out, give every command the
same `-dir`. The folder is made for you:

```bash
amass engine -dir ~/amass-test
amass-mcp-http -dir ~/amass-test
amass viz -operator -dir ~/amass-test
amass enum -dir ~/amass-test -d example.com
amass lens report -dir ~/amass-test -d example.com
```

One engine runs at a time. To change folders, stop it and start it again with
the other `-dir`.

## Next to Docker Compose

Both can be installed on one computer, and each has a database of its own.
Compose's web server uses port 18090 too, so while it runs, give this one
another port:

```bash
amass-mcp-http -listen 127.0.0.1:18091
amass viz -operator -server http://127.0.0.1:18091
```

Don't enumerate with both at once. They share your Internet address, and the
data sources and name servers would get twice the questions from it.

## What to add

| To | Do this |
| :--- | :--- |
| Use data sources that need a key | [Store the key](#store-data-source-keys) |
| Connect an AI assistant | [Give it the server's address](#connect-an-ai-assistant) |
| Let Amass use a language model | Set [`options.ai`](../configuration/index.md#optionsai) in the `config.yaml` of the folder above, for example to an [Ollama](https://ollama.com) on your computer |
| Keep results in PostgreSQL | [Set up the database](../asset_db/postgres.md) and name it in `config.yaml` |
| Find known vulnerabilities | Nothing: the web server fetches the data and refreshes it daily. Without it, run [`amass vuln-update`](../usage/vuln-update.md) |
| Read street addresses written in unusual ways | [Run libpostal](../index.md#split-street-addresses-with-libpostal) |

Restart the web server after you edit `config.yaml` by hand.

### Store data source keys

Keys are stored encrypted in the database. Make the key that encrypts them
once, and keep it safe:

```bash
amass secrets new-key > ~/amass-secrets.key
chmod 600 ~/amass-secrets.key
```

Tell Amass where it is, in every terminal you use, before you start the engine
and the web server. A line in your shell's startup file (`~/.zshrc`,
`~/.bashrc`) does it for good:

```bash
export AMASS_SECRETS_KEY_FILE=~/amass-secrets.key
```

Then add keys on the **Data sources** page, or from the terminal:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set Shodan apikey
```

`amass enum -list-sources` shows which sources need one. See
[where credentials come from](../configuration/data_sources.md#where-credentials-come-from).

### Connect an AI assistant

The web server is also the MCP server that assistants connect to. Give yours
this address and header:

| Setting | Value |
| :--- | :--- |
| Transport | Streamable HTTP |
| Address | `http://127.0.0.1:18090/mcp` |
| Header | `Authorization: Bearer` and the token |

The token is in the Amass folder: `.mcp-token` only reads, and
`.mcp-operator-token` can also start enumerations and decide proposals, each
with your approval. For Claude Code on a Mac:

```bash
claude mcp add --transport http --scope user amass http://127.0.0.1:18090/mcp \
  --header "Authorization: Bearer $(cat ~/Library/Application\ Support/amass/.mcp-token)"
```

[What an assistant can do](../docker/assistants.md#what-it-can-do) is the same
as with Docker Compose.

## What Docker Compose adds

- PostgreSQL, set up for you
- The service that splits street addresses
- A small local model that sorts evidence, and with `--llm` a language model
- [The CROWler](../docker/crowler.md), which reads web sites in a real browser
- A script that [connects assistants](../docker/assistants.md) for you
- Everything starts, stops and updates with one command

## If something doesn't work

| What you see | What to do |
| :--- | :--- |
| `The Amass engine is already running.` | One is running, perhaps started by `amass enum`. Use it, or [stop it](#5-stop) first |
| `address already in use` from `amass-mcp-http` | Another one is running, such as Docker Compose's: [use another port](#next-to-docker-compose) |
| `could not reach the Amass MCP HTTP server` | Start `amass-mcp-http`, or give `amass viz` its address with `-server` |
| `no Amass MCP HTTP server has kept a token in …`, or `refused the token in …` | Give `amass viz` the same `-dir` as `amass-mcp-http`. With Docker Compose running too, check that `-server` names the one you mean |
| `The running engine keeps this enumeration's database in …` | The engine was started for another folder: read the results with that folder as `-dir`, or restart the engine |
| `The engine's public address is unknown` | The engine still works. The name servers that say what your address is couldn't be reached |
| The web interface can't start an enumeration | Start `amass engine`, and open a link from `amass viz -operator` |

Still stuck? Ask on [Discord](https://discord.gg/ANTyEDUXt5).
