# :material-docker: Amass with Docker Compose

[amass-docker-compose](https://github.com/owasp-amass/amass-docker-compose)
starts the whole framework with one command: the collection engine, a
PostgreSQL [Asset Database](../asset_db/index.md) and every Amass command. The
AI features and [the CROWler](crowler.md) are added when you ask for them.

## :material-play: Start it

You need [Docker](https://www.docker.com/products/docker-desktop/) with Compose,
Git and Python 3.

```bash
git clone https://github.com/owasp-amass/amass-docker-compose.git
cd amass-docker-compose
./scripts/up
```

On Windows, run `scripts\up.cmd` in a Command Prompt or `.\scripts\up.ps1` in
PowerShell, and `down` the same way.

The first start:

- makes the database's passwords and saves them in `.env`. To choose your own,
  set `POSTGRES_PASSWORD` and `AMASS_PASSWORD` there before it: PostgreSQL keeps
  the ones it was created with;
- asks whether to turn on the features that use a language model, and remembers
  the answer;
- builds the images, which takes a while.

`./scripts/down` stops everything and keeps your data.

| Option of `up` | What it does |
| --- | --- |
| `--llm`, `--no-llm` | Turns the AI features on or off, and remembers it |
| `--chat` | Adds a chat page in your browser (with `--llm`) |
| `--crowler`, `--no-crowler` | Adds or removes the CROWler, and remembers it |
| `--branch NAME` | Builds another branch or tag |
| `--local [PATH]` | Builds Amass from your own checkout |

## :material-console: Run Amass

Every Amass command is a service with the same name:

```bash
docker compose run --rm enum -d example.com
docker compose run --rm lens report -d example.com
docker compose run --rm review proposals
```

The `amass` wrapper runs the same commands from any directory. Install it once,
then open a new terminal; it adds [Tab completion](../usage/completion.md) too:

```bash
./bin/amass completion install
amass lens report -d example.com
```

On Windows it is `bin\amass.cmd completion install`. PowerShell loads the
completion only when its execution policy allows scripts:
`Set-ExecutionPolicy -Scope CurrentUser RemoteSigned`.

!!! note "Files the exports write"
    The containers cannot see your files. Run an export that writes files with
    the `export-files` service, which writes into `output/`.

## :material-server: What runs

| Service | What it is |
| --- | --- |
| `engine` | Collects; every `enum` hands it the work |
| `assetdb` | PostgreSQL, on `127.0.0.1:55433` |
| `classifier` | A small local model that sorts evidence; not a language model |
| `postal` | Splits street addresses into their parts |
| `syslog` | Keeps the logs, in `logs/` |
| `vuln-refresh` | Updates the vulnerability data once a day |
| `mcp` | Serves AI assistants and the graph explorer, on `127.0.0.1:18090` (with `--llm`) |
| `provider-health` | Checks that the model answers (with `--llm`) |
| `ollama` | Runs a local model (with `--llm`, unless you use another) |

Nothing accepts connections from other computers. The engine's API is not
published at all: it answers the other containers only with
`AMASS_ENGINE_PASSWORD`, which `up` makes in `.env`. The containers talk to it
over plain HTTP on the stack's private network, which the stack allows with
`AMASS_ENGINE_ALLOW_HTTP`. If you publish the engine's port, give the engine a
certificate first and set that to `false`: see
[Who the engine answers](../engine/index.md#who-the-engine-answers).

## :material-cog: Settings

- `config/config.yaml` is the [Amass configuration](../configuration/index.md).
  It names no database, so the stack's own is used; `options.database` names
  another.
- `.env` holds passwords, ports and the model. `.env.example` lists every
  setting, with its default.
- `versions.env` names the versions of Amass and the Asset Database that `up`
  builds.

Data source keys are kept encrypted in the Asset Database, where every engine
finds them. The key is read from standard input, so it stays out of your
shell's history:

```bash
docker compose run --rm enum -list-sources
docker compose run --rm -T secrets set Shodan apikey < shodan.key
docker compose run --rm secrets list
```

See [where credentials come from](../configuration/data_sources.md#where-credentials-come-from).

### Ownership decided during a run

`AMASS_ATTRIBUTION` in `.env` says what the engine does with the ownership it
infers: `auto` (the default) records what strong evidence supports, `journal`
proposes everything for [review](../usage/review.md), and `off` does neither.
Apply a change with `docker compose up -d engine`.

## :material-update: Update

```bash
./scripts/down
git pull
./scripts/up
```

`up` builds the versions the update names and brings the database up to date.

!!! warning "Back up first"
    With the stack stopped, copy `.env`, `config/`, `assetdb/` and `data/`. The
    database needs `data/state/.secrets-key`: the keys stored in it cannot be
    read without it. Store the copy of that file apart from the copy of the
    database, since the two together open every stored key.

## :material-source-branch: Test a change to Amass

`./scripts/up --local` builds from `../amass`, or from the path you give,
including edits you have not committed. Run it again after each change. Without
the option, `up` builds from GitHub again.
