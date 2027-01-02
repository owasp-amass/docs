# :amass-assetdb: Asset Database

The **Asset Database** is the persistent store for all
entities and relations discovered during an Amass
enumeration. It is backed by the
[`owasp-amass/asset-db`][asset-db] library, which
provides a unified repository interface over multiple
storage backends.

[asset-db]: https://github.com/owasp-amass/asset-db

Every Amass **Session** receives its own database
connection. Assets are stored as typed entities
following the [Open Asset Model][oam]; the connections
between them are stored as directed edges (relations)
with optional properties attached to both entities
and edges.

[oam]: ../open_asset_model/index.md

```mermaid
flowchart LR
  ENUM["amass enum"]
  DB[("Asset Database<br/>SQLite · PostgreSQL · Neo4j")]
  ENUM -->|writes entities &amp; relations| DB
  DB -->|read-only| L["lens"]
  DB -->|read-only| AI["ai"]
```

## :material-database: Supported Backends

| Backend | Connection String | Best For |
| :--- | :--- | :--- |
| **SQLite** | Auto-created | Dev, quick scans |
| **PostgreSQL** | `postgres://u:p@host:5432/db` | Production |
| **Neo4j** | `neo4j://u:p@host:7687/db` | Graph queries |

If no database is configured, Amass automatically
creates a local SQLite database in its configuration
directory.

## :material-cog: Configuring the Database

Set the connection string in `config.yaml`:

```yaml
options:
  database: "postgres://amass:amass4OWASP@host:5432/db"
```

Without a `database` in the configuration, Amass uses the
PostgreSQL database these environment variables name, if
`AMASS_DB_USER` is set:

```text
AMASS_DB_USER      database username
AMASS_DB_PASSWORD  database password
AMASS_DB_HOST      database host
AMASS_DB_PORT      database port
AMASS_DB_NAME      database name
```

## :material-graph-outline: How It Fits Together

The asset database sits at the center of the data
model. The Amass engine writes every discovered asset
into the database during enumeration. Assets are
stored once and referenced many times — the same IP
address discovered by multiple data sources is a
single entity with multiple `SourceProperty`
annotations. A property records the collector that
stored it in its `data_source` field, and that field is part
of its identity: the same property from two collectors
is two tags, and a collector storing it again refreshes
its own.

Relations between assets (e.g., an FQDN resolving to
an IP address via a `dns_record` relation) are stored
as directed edges. This graph structure is what makes
the [Triples Query Language](triples.md) possible.

Beside the graph, the database records each
[collection run](collection_runs.md): what an
enumeration or another tool was asked to collect, and
whether it finished. Any tool can record its runs there.

## :material-shield-check-outline: What the database refuses

Nearly everything in the database was written by someone else: a page, a
registration, a banner. So every asset, property and relation is checked as
it is stored, whichever tool stores it.

An asset's own fields say what it is, and are held to strict rules. An asset
that breaks one is not stored:

- Text must be valid UTF-8, with no NUL, no control character other than a
  tab or a line's end, and no character that turns the direction of the text
  around it. A field holds at most 8 KB.
- A host name is stored as DNS has it: lower case, no dot at the end, labels
  of letters, digits, hyphens and underscores. Amass stores a name in another
  script in its ASCII form (`xn--`).
- A URL has a scheme that names a place on a network, such as `http`,
  `https` or `ftp`. A `javascript:`, `data:` or `file:` URL is refused.
- An email address is one mailbox at one host.

What was only observed (a property, a service's output and attributes, a
registration's raw text) is evidence, and is kept as found. Only NUL
characters and invalid UTF-8 are taken out, and a value is cut at 256 KB.

Amass counts each refusal by the plugin that tried to store the value, and
its log names the first of each kind, without the value.

## :material-page-next: Next Steps

- [PostgreSQL Setup](postgres.md) — production
  PostgreSQL setup guide
- [Collection Runs](collection_runs.md) — record
  what each enumeration or tool run collected
- [Triples Query Language](triples.md) — traverse
  the asset graph with subject-predicate-object queries

---

*© 2027 Jeff Foley — Licensed under Apache 2.0.*
