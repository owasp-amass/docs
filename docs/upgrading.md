# :material-arrow-up-bold-circle: Upgrading from v5

Your data comes with you: v6 opens a v5 database and brings it up to date the
first time. A few commands and settings changed.

!!! warning "Back up first"
    v5 cannot open the database afterwards. Copy it before you start: the
    `asset.db` file in the Amass directory, or your PostgreSQL database with
    `pg_dump`.

## 1. Install v6

```bash
CGO_ENABLED=0 go install github.com/owasp-amass/amass/v6/cmd/amass@latest
```

The first command that opens the database upgrades it, which takes a while when
it is large. [Docker Compose](#with-docker-compose) has its own steps.

## 2. Check your configuration

If you never changed `config.yaml`, there is nothing to do: v6 replaces it with
its own. If you did, v6 stops and names each setting to change:

| In v5 | In v6 |
| --- | --- |
| `options.datasources` | Remove it, and [store the keys](#3-store-your-data-source-keys) |
| `options.default_transform_values` | `transformations.default` |
| `options.rigid_boundaries` | An [expansion policy](configuration/guiding.md): `policy-strict.yaml` keeps a run to what you name |
| `Location->...` under `transformations` | `StreetAddress->...` |

A configuration that does not load now always stops the command. v5 could go
on without it.

## 3. Store your data source keys

v6 does not read `datasources.yaml`. It keeps keys encrypted in the database, or
reads them from the [environment](configuration/data_sources.md#where-credentials-come-from).
Make a key to encrypt them with, once:

```bash
amass secrets new-key > ~/amass-secrets.key
chmod 600 ~/amass-secrets.key
export AMASS_SECRETS_KEY_FILE=~/amass-secrets.key
```

Then store each one. It is read without being shown:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set SecurityTrails apikey
```

`amass enum -list-sources` shows which sources take keys. Delete `datasources.yaml`
when you are done.

With Docker Compose, `./scripts/up` makes the encryption key for you, and
`docker compose run --rm -T secrets set SecurityTrails apikey` stores a key it
is given on standard input.

## 4. Change your commands

| In v5 | In v6 |
| --- | --- |
| `amass subs -d example.com` | `amass lens subdomains -d example.com` |
| `amass subs -names -d example.com` | `amass export targets -d example.com`, one name a line |
| `amass track -d example.com` | `amass lens changes -d example.com` |
| `amass viz` with `-d3`, `-dot` or `-gexf` | [`amass viz`](usage/viz.md) opens the graph explorer, whose **File** menu writes files for Gephi, Graphviz and others |
| `amass enum -list` | `amass enum -list-sources`. `-list` now lists the enumerations that are running |
| `amass enum` with `-passive` | Leave it out: passive is the default |
| `amass enum` with `-rigid` | The `policy-strict.yaml` [expansion policy](configuration/guiding.md) |
| `amass enum` with `-demo` | Removed |
| `amass enum` with `-brute` | Works again: in v5 it did nothing |
| `amass assoc` output under `entity` | `entities`, a list: a pattern can start a walk at many assets |

The separate programs `oam_subs`, `oam_track`, `oam_viz` and `oam_i2y` are gone;
use the commands above.

## 5. If your engine runs on another machine

The v5 engine answered anyone who could reach it. The v6 engine answers only
programs on its own host until you give it a user name and password. Those go to
another host only over HTTPS, unless you allow plain HTTP on a private network.
[Who the engine answers](engine/index.md#who-the-engine-answers) shows the
settings for the engine and for its clients. Docker Compose sets them for you.

## With Docker Compose

While v5 is still running, copy the database out of it. Then keep your settings
aside and update the repository:

```bash
docker exec assetdb pg_dump -U postgres assetdb > ../amass-v5.sql
docker compose down
cp .env ../amass-v5.env
cp config/config.yaml ../amass-v5-config.yaml
git stash
git pull
cp ../amass-v5.env .env
./scripts/up
```

Your `.env` holds the passwords your database was made with. Copy what you
changed in `config.yaml` into the new `config/config.yaml` by hand, leaving out
its `database` line: Compose now supplies it.

If `./scripts/up` says the database
[was made by another PostgreSQL](docker/troubleshooting.md#the-database-was-made-by-another-postgresql),
load the copy into a new one.

PostgreSQL moved from port `55432` to `55433`, open only to your own computer.

## If you use the libraries

- The Go module is `github.com/owasp-amass/amass/v6`.
- The Open Asset Model renamed some types, labels and fields for v1.0.0.
  `Location` is `StreetAddress`, its relation `location` is `street_address`, and
  the `registrant` of a network or an autonomous system is `registrant_contact`.
  An `Identifier` has `created_date` and `updated_date`.
- Fields have one name for one thing:

    | Was | Is now |
    | :--- | :--- |
    | `source` on a property, and `name` on a `SourceProperty` | `data_source` |
    | `source` on a `VulnProperty` (NVD, a scanner) | `reported_by` |
    | `desc`, `enum` and `ref` on a `VulnProperty` | `description`, `enumeration` and `reference` |
    | `account_type`, `id_type`, `product_type`, `service_type` | `type` |
    | `product_name` | `name` |
    | `account_number` | `number` |
    | `transfer_method` | `method` |
    | `first_name` | `given_name` |
    | `ext` and `country_abbrev` on a `Phone` | `extension` and `country` |
    | `ext_key_usage` | `extended_key_usage` |
    | `port_number` on a `PortRelation` | `port` |

- Only the new names work. Stored data is renamed for you.

---

*© 2027 Jeff Foley — Licensed under Apache 2.0.*
