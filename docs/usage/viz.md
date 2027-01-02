# :material-graph-outline: Web interface

`amass viz` prints a link that opens Amass in your browser. Without a subject
it opens at the Dashboard; with a domain, an organization or any other stored
asset it opens the graph there, to travel through every asset type and
relation, who each asset belongs to, and the footprint, correlation and
infrastructure views.

```bash
amass viz -operator                   # the Dashboard, able to start and decide
amass viz -d owasp.org
amass viz -org "OWASP Foundation" -view infrastructure
amass viz "+1 555 0100"               # any text a stored asset holds
```

The link is printed on its own line, so a script can read it, and works for
eight hours.

With Docker Compose, `scripts/up --llm` starts all it needs. Otherwise, see
[Without Docker](#without-docker).

![The graph explorer in 3D: owasp.org, its host names and the networks that host them, colored by provider](../assets/explorer.jpg)

Where the names of owasp.org are hosted, in 3D and colored by hosting party.

## The pages

The menu on the left leads to each page. On the Graph page it's a strip of
icons. The graph stays as you left it while you're on another page: what is
drawn, where it is, and the **View** options. A link to an asset makes it the
focus, and leaves those options alone.

| Page | What it does |
| :--- | :--- |
| Dashboard | What runs now, a target at a glance, each target's last enumeration, what stands out, and what waits for you |
| Graph | The explorer |
| Enumerations | Start one, watch its progress, finds and scope, and stop it |
| Watches | The targets enumerated again on a schedule |
| Review | Every proposal that waits for a decision. **Why?** says in plain words what it rests on, and **Graph** shows what it asks about |
| Reports | What the [lenses](lenses.md) find out about a domain or an organization, as tables |
| Assets | Everything stored for it, by kind, and what is new or gone quiet |
| Exports | Download files for other tools, and send to the ones you've set up |
| Data sources | Which data sources have the credentials they need, and where to add them |
| Settings | Build, check and save configuration files |

The Dashboard draws the target enumerated last as charts: what Amass has
covered, where its names are hosted, its largest websites by the pages Amass
found, its problems by severity, the host names each enumeration found new, and
when its certificates run out. Click a target in the list to see another's.
Every mark leads to what it stands for.

**What Amass has covered** shows gaps: domains that belong to the organization
and that no enumeration was started for, names never checked in DNS, data
sources without a key. The striped part is what is missing. Click it to list
what that is and what fills it. Domains nobody enumerated have a link that
fills them in under New enumeration.

Starting an enumeration shows first what it would do. Nothing starts until
you press **Confirm and start**, and an active enumeration also asks you to
say that you're authorized to test the target. To enumerate a target again on
a schedule, tick **Repeat it**.

Enumerations started elsewhere, such as with `amass enum`, are listed too when
they use the same database. You can watch one, but it's stopped where it was
started.

While an enumeration runs, its page lists its scope and why each domain,
network and autonomous system is in it. **Undo** takes back one that Amass
added.

When two organizations have something in common, such as a website and an
address, the Review page asks how they relate: the same organization, a
part, a subsidiary, an affiliate, or not related. If it's another organization
that is the right one, you can choose that one instead. [Review][relate] says
what each answer records.

[relate]: review.md#how-two-organizations-relate

An organization's details in the graph list the names it's also known by and
the organizations it's related to, each a click away. **Show them in the
graph** draws them all. With an operator's link, **Relate to another
organization** connects it to any stored one.

On the Review page, assets that raise the same question on the same evidence
share one card. Decide them all at once, or open **One by one**.

When a document names a unit, such as a team on an org chart, approving it
asks which organization it's a part of. The page lists the organization and
its parts, with the likeliest chosen: see [Review][unit].

[unit]: review.md#which-organization-a-unit-is-part-of

A decision can carry your name: type it once when you confirm, and your
browser remembers it. It's recorded with the decision and with any
enumeration you start, so a team can see who decided what. It's what you say
your name is, not a sign-in.

!!! note "What a link may do"
    A link from `amass viz` only reads. One from `amass viz -operator` can
    also start, stop, decide, send exports, add and remove credentials, and
    save settings, until it expires. Anyone who has the link can do the same,
    so don't share an operator's link.

## Reports and assets

Both pages start with the last target you enumerated. Type another domain or
organization to see that one instead. They read what past enumerations
stored, and contact nothing.

**Reports** has a page for each question: what to act on, what there is, who
is behind it and what changed. **Findings** is the place to start: every
problem that stands out, most severe first, with where it is and what fixes
it. **Open** shows each host it was found on, with what was seen there.

Most reports start with charts of what's in their tables. Click a bar, a dot
or a slice to see only the rows it stands for, and **Only … ×** to see them
all again.

**Assets** lists the host names, addresses, networks, services and everything
else stored for the target. Use **First stored** to see what is new, and
**Last seen** to see what an enumeration hasn't met for a while.

**Graph** on a finding draws what it rests on, such as the hosts, services and
software it was seen on, lit apart from the rest. It works the other way too:
an asset's details in the graph list the problems found on it.

Click a column's name to sort by it, and an asset to see it in the graph.
**Download CSV** saves the table as you see it, with what you searched for
and how you sorted it.

## Exports and data sources

**Exports** makes the files that [`amass export`](export.md) writes, each with
its own choices: a report to read, records for a spreadsheet or a SIEM, and
target lists for a scanner. What aims other tools is held to the engagement's
scope file (`options.export.scope`), as the command holds it.

With an operator's link, the page can also run the deliveries that
`options.export.run` names. **Preview and send…** shows what each would send,
and nothing leaves until you confirm. **Check them** asks each system that is
set up whether it answers and takes its credentials.

**Data sources** lists the sources that need credentials, what each finds and
where its credentials come from. **Add…** gives you a page of its own to enter
them on. That page works once, and stores them encrypted in the database.
This needs the [secrets key](../configuration/data_sources.md), which the
Compose stack makes for you.

## Settings

The Settings page shows a configuration file as groups of settings, each with
what it does and its usual value, and the file itself beside them. Change a
setting and its line changes in the file; click a line and the page goes to
its setting. Your comments stay. A bar at the top says whether Amass accepts
the file, and names any setting it doesn't know, such as a misspelled one.

- **New file…** starts one that's empty, a copy, or one of the example
  policies.
- **Edit as text** lets you type in the file itself.
- **Save…** shows the lines that change and asks before it writes them. What
  the file held before is kept beside it, as `config.yaml.previous`.
- **Download** gives you the file without saving it.

Files are saved in the folder that holds the server's `config.yaml`. Only an
operator's link can save. A password in a database address is never sent to
the page: it shows as `***`, and saving puts it back.

With more than one saved file, **New enumeration** lets you choose the one to
use, and a watch keeps using it. The database and the engine are always those
of the server's `config.yaml`, and the target is the one you name.

## The focus and the selection

The drawing grows out from one asset, the **focus**. Clicking an asset, a
relation or a link in the panels selects it: its details are shown, and the
focus stays where it is. An asset that isn't drawn yet is brought in. To move
the focus, use **Make focus** in the details, the search, or the trail of
earlier ones.

## Where names are hosted

**Hosting**, in an asset's details, draws where its names lead: their
aliases, their addresses, the networks holding those, the autonomous systems
announcing the networks and the organizations holding them.

An organization with thousands of names doesn't fit in one drawing. It then
draws up to 25 names in each network, so every network, autonomous system and
hosting party is there and every address is tied to its network. A network's
other addresses are one group beside it, which you open a page at a time. The
key says how many of the names are drawn, and counts all the names of each
party, drawn or not.

## How the views draw relations

A line between two stored assets is a stored relation: it carries the Open
Asset Model's label and points the way the relation is stored. In the
infrastructure view a name has a `dns_record` to its alias or its address, a
network `contains` an address, and an autonomous system `announces` a
network. In the address view an organization's own address relation, or a
contact record's relations, tie it to the address.

Every stored relation between two assets you can see is drawn, whichever
view, search or chart brought the assets in, in 2D and 3D alike. When two
assets have several, the lines bow apart so you can click each one. A very
dense drawing holds up to ten relations for each asset of the drawing limit,
and says so at the top when some are left out.

The drawing limit is 2,000 assets. When there are more, the ones you looked at
longest ago leave to make room. Set it from 100 to 5,000 in **View**.

A line that stands for several stored relations, or for none, belongs to the
view. It's dashed, and its details name the stored relations it stands for:

| Line | View | What it stands for |
| :--- | :--- | :--- |
| `held_by` | infrastructure | The network's registration, read to the organization holding it |
| `holds` | infrastructure | An organization's domains, to a name under one of them |
| `announces`, dashed | infrastructure | An autonomous system announcing an address whose network isn't stored |
| `registrant` | correlation | The domain's registration names the organization |
| `website` | correlation | The domain is the organization's official website's |
| in scope | correlation | The domain was named as in scope: nothing is stored |
| listed at, its address | address | A tie whose stored relations couldn't be drawn |

The signals, the proposals and the attack paths are drawn with lines of
their own too: they describe a finding, not a stored relation.

## Where the link comes from

The Amass MCP HTTP server (`amass-mcp-http`) serves the web interface, so
`amass viz` asks it for the link. The server must be running.

### Without Docker

Install the server beside `amass`, once:

```bash
CGO_ENABLED=0 go install github.com/owasp-amass/amass/v6/cmd/amass-mcp-http@latest
```

Start it, and leave it running:

```bash
amass-mcp-http
```

Then ask for the link in another terminal:

```bash
amass viz -operator
```

It needs no settings. The server reads the same `config.yaml` and database as
the `amass` command, and listens only on your own computer. The first time it
starts, it makes the two tokens it asks for and keeps them in the
[Amass directory](../configuration/index.md#configuration-loading-order),
where `amass viz` finds them. Press ++ctrl+c++ to stop it.

To start enumerations from the web interface, run `amass engine` in a terminal
too. Without it, you can still read everything and review proposals.

| To | Do this |
| :--- | :--- |
| Use another configuration | `amass-mcp-http -config <file>` |
| Keep everything in a folder of its own | Give the same `-dir <path>` to `amass-mcp-http`, `amass viz`, `amass engine` and the other commands |
| Use another port | `amass-mcp-http -listen 127.0.0.1:9000`, then `amass viz -server http://127.0.0.1:9000` |
| Add data source keys on the web page | Set `AMASS_SECRETS_KEY_FILE` for the server and for the engine: see [data sources](../configuration/data_sources.md#where-credentials-come-from) |
| Serve it to other computers | Set `AMASS_MCP_PUBLIC_URL` to the address browsers use, `-listen` to one they can reach, and put HTTPS in front of it |

### Where the command looks

The command finds the server at `-server`, else at `AMASS_MCP_URL`, else at
`http://127.0.0.1:18090/mcp`. It authenticates with the server's token from
`AMASS_MCP_TOKEN`. With `-operator` it uses `AMASS_MCP_OPERATOR_TOKEN` instead,
and the web interface can then start enumerations and decide the proposals
awaiting review. Tokens are never taken from a flag. They come from the
variable, or the file that `AMASS_MCP_TOKEN_FILE` (or
`AMASS_MCP_OPERATOR_TOKEN_FILE`) names, or the file a server on this computer
keeps in the Amass directory.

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
| `-operator` | Use the operator token, to start enumerations, decide proposals, send exports, manage credentials and save settings |
| `-timeout <duration>` | Longest to wait for the link (default 3m) |
