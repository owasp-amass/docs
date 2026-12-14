# :material-graph-outline: Explorer links

`amass viz` prints a link that opens the graph explorer at a domain, an
organization or any other stored asset. Open it in a browser to travel
through the graph: every asset type and relation, who owns each asset, and
the footprint, correlation and infrastructure views.

```bash
amass viz -d owasp.org
amass viz -org "OWASP Foundation" -view infrastructure
amass viz "+1 555 0100"               # any text a stored asset holds
```

The link is printed on its own line, so a script can read it, and works for
eight hours.

## Where the link comes from

The Amass MCP HTTP server (`amass-mcp-http`) serves the explorer, so
`amass viz` asks it for the link. The server must be running, with
`AMASS_MCP_PUBLIC_URL` set to the address your browser reaches it at.

The command finds the server at `-server`, else at `AMASS_MCP_URL`, else at
`http://127.0.0.1:18090/mcp`, where the Compose stack publishes it. It
authenticates with the server's token from `AMASS_MCP_TOKEN`. With
`-operator` it uses `AMASS_MCP_OPERATOR_TOKEN` instead, and the explorer can
then decide the proposals awaiting review. Tokens are read only from the
environment, never from a flag: from the variable, or from the file that
`AMASS_MCP_TOKEN_FILE` (or `AMASS_MCP_OPERATOR_TOKEN_FILE`) names.

With Compose, the `viz` service has all of this set, and reads the tokens
from the files `scripts/up` keeps. Start the MCP server first with
`scripts/up --llm`; `viz` asks the running server and never starts it:

```bash
docker compose run --rm viz -d owasp.org
```

## When a subject names several assets

Text that several stored assets hold lists them with their IDs. Run the
command again with the one you mean:

```bash
amass viz -id 12345
```

## Options

| Flag | Meaning |
| :--- | :--- |
| `-d <domain>` | Domain the explorer opens at |
| `-org <name>` | Organization the explorer opens at |
| `-id <ID>` | Asset ID the explorer opens at |
| `-view <view>` | `footprint` (default), `correlation` or `infrastructure` |
| `-server <URL>` | The Amass MCP HTTP server's address |
| `-operator` | Use the operator token, so proposals can be decided |
| `-timeout <duration>` | Longest to wait for the link (default 3m) |
