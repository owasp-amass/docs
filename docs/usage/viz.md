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

![The graph explorer in 3D: owasp.org in the middle, its host names around it, and the networks that host them, colored by provider](../assets/explorer.jpg)

Where the names of owasp.org are hosted, in 3D and colored by hosting party.

## How the views draw relations

A line between two stored assets is a stored relation: it carries the Open
Asset Model's label and points the way the relation is stored. In the
infrastructure view a name has a `dns_record` to its alias or its address, a
network `contains` an address, and an autonomous system `announces` a
network. In the address view an organization's own address relation, or a
contact record's relations, tie it to the address.

A line that stands for several stored relations, or for none, belongs to the
view. It's dashed, and its details name the stored relations it stands for:

| Line | View | What it stands for |
| :--- | :--- | :--- |
| `held_by` | infrastructure | The network's registration, read to the organization holding it |
| `owns` | infrastructure | An organization's domains, to a name under one of them |
| `announces`, dashed | infrastructure | An autonomous system announcing an address whose network isn't stored |
| `registrant` | correlation | The domain's registration names the organization |
| `website` | correlation | The domain is the organization's official website's |
| in scope | correlation | The domain was named as in scope: nothing is stored |
| listed at, its address | address | A tie whose stored relations couldn't be drawn |

The signals, the proposals and the attack paths are drawn with lines of
their own too: they describe a finding, not a stored relation.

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
