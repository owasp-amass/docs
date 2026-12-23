# :material-robot: AI assistants

The AI assistant you already use can read the Asset Database, draw it and, if you
allow it, start enumerations and review proposals. It connects to the MCP server
that `./scripts/up --llm` starts.

## Connect one

```bash
bash scripts/ai-connect.sh --operator   # connect it, and let it act
bash scripts/ai-connect.sh              # connect it to read only
bash scripts/ai-connect.sh cursor       # connect one by name
bash scripts/ai-connect.sh --list       # what is installed and connected
bash scripts/ai-connect.sh --check      # test the connection
bash scripts/ai-connect.sh --remove cursor
```

Without a Bash shell, run `python scripts\ai-connect.py` with the same options.
Restart the assistant, then ask it something: "Using Amass, what does example.com
expose?"

| Assistant | Name |
| --- | --- |
| Claude Code, Claude Desktop | `claude-code`, `claude-desktop` |
| Cursor, Windsurf, Zed | `cursor`, `windsurf`, `zed` |
| VS Code and GitHub Copilot agent mode | `vscode` |
| GitHub Copilot CLI | `copilot-cli` |
| Gemini CLI, OpenAI Codex | `gemini-cli`, `codex` |
| Cline, opencode, Kiro, Kit, LM Studio | `cline`, `opencode`, `kiro`, `kit`, `lm-studio` |
| goose, Continue, JetBrains AI Assistant, Cherry Studio | `goose`, `continue`, `jetbrains`, `cherry-studio` (prints what to paste) |
| Any other that speaks MCP | `generic` (prints the address and the header) |

The script keeps a copy of each configuration file before it changes it, and
keeps your other servers and settings. The connection's token is written into
that file, so run the script again if you replace the token.

!!! note "Assistants on the web"
    Claude.ai and ChatGPT connect only to servers with a public HTTPS address,
    so they cannot reach a stack on your computer. `ai-connect.sh web` explains
    the choices.

## What it can do

Every connection can ask, draw and report: each [lens](../usage/lenses.md),
[investigations](../ai/index.md), the [graph explorer](../usage/viz.md) and the
[exports](../usage/export.md).

With `--operator`, it can also:

- **Collect.** "Enumerate example.com" plans a run and shows you its exact scope.
- **Watch.** "Check example.com every week" repeats a run you approved once.
- **Review.** It lists proposals, and approves or rejects them for you.
- **Configure.** It drafts a change to the configuration and shows you the
  difference. For a data source key it gives you a link to a local page; the key
  never passes through the assistant.

**Nothing is collected or written until you approve it.** You are asked in the
assistant's own window, or with a one-time link to a page on your computer.

!!! warning "Assistants that can do neither"
    A few assistants can neither ask you nor show you a link, and rely on their
    own prompt for running a tool. Set `AMASS_MCP_REQUIRE_CONFIRMATION=true` in
    `.env` to refuse actions from those.

A run started this way stops when its work is done, after 30 minutes without
progress, or after 24 hours.

## A chat page without an assistant

```bash
./scripts/up --llm --chat
```

Open `http://127.0.0.1:18080` and turn on the Amass tools from the chat's tools
menu. It uses the stack's [model](models.md). Small local models call tools less
reliably than large ones; use `qwen3:8b` or larger.

The page has no login. To require one, set `AMASS_CHAT_AUTH=true` in `.env`
before its first start.
