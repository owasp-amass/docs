# Amass Data Sources Configuration

This page explains how Amass gets the credentials its data sources need, and
how to control how each data source runs. Many data sources need no
credentials; some need an API key or an account.

> **Note:** Some data sources require a paid subscription or API key to access
> advanced features. Using paid or premium data sources can unlock extra
> capabilities and may provide a better experience for the Amass engine,
> including more comprehensive results and faster queries.

There is no data sources file: credentials never go in a configuration file.
A data source's TTL and where it runs are set in the
[transformations](transformations.md), like any other plugin's.

---

## Which data sources need credentials

```bash
amass enum -list-sources
```

lists every data source and plugin. A data source that needs credentials shows
the fields it reads, such as `needs apikey` or `needs username, secret`, or that
the environment gives them. The data sources declare these fields themselves,
so the list is always complete.

---

## Where credentials come from

Without `options.secrets` (see [Credential sets](#credential-sets)), a data
source takes all of its credentials from the first of these that has any:

1. Environment variables named `AMASS_SECRET_<SOURCE>_<FIELD>`: the source's
   name in capitals, with anything but letters and digits as `_`, and a field
   of `APIKEY`, `SECRET`, `USERNAME` or `PASSWORD`. For example,
   `AMASS_SECRET_SHODAN_APIKEY`, or `AMASS_SECRET_CENSYS_USERNAME` and
   `AMASS_SECRET_CENSYS_SECRET`.
2. The Asset Database (PostgreSQL or SQLite), encrypted under a key that the
   engine and tools read from `AMASS_SECRETS_KEY`, or from the file that
   `AMASS_SECRETS_KEY_FILE` names. The database holds only ciphertext, and
   every engine that shares the database uses keys added once. With Neo4j as
   the Asset Database, there's no encrypted store: use the environment.

Manage the database's credentials with `amass secrets`:

```bash
# make a key once, and give it to every engine and tool
amass secrets new-key > ~/.config/amass/secrets.key
chmod 600 ~/.config/amass/secrets.key
export AMASS_SECRETS_KEY_FILE=~/.config/amass/secrets.key

# store a key; the value is read from standard input, never a flag
read -rs KEY && printf '%s' "$KEY" | amass secrets set Shodan apikey

amass secrets list            # sets, sources and fields, never values
amass secrets delete Shodan   # one source's credentials (or name a field)

# move every credential to a new key, then give the engines the new key
amass secrets new-key > new.key
amass secrets rotate < new.key
```

Each command also takes `-config` and `-dir` to find the database. Every
change is recorded in the database's journal, without its value. Keep the
key safe and backed up with the database: credentials can't be read without
it. In the AI Compose stack, `./scripts/up` makes the key and the `secrets`
service runs these commands.

### Credential sets

The database keeps credentials in named credential sets. Keys stored without
`-set` are in the `shared` set. Keep other keys apart, such as each client's,
by naming a set when you store them:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set -set acme Shodan apikey
amass secrets list -set acme             # one set's credentials
amass secrets delete -set acme Shodan    # one set's source
```

A set name is lower-case letters, digits, `-` and `_`. Choose the sets an
enumeration uses in its configuration:

```yaml
options:
  secrets:
    set: acme              # this client's keys first
    fallback: none         # and no other keys at all
    sources:
      Shodan: acme-trial   # except Shodan, which uses its own set
```

A data source takes all of its credentials from the first of these that has
any:

1. The set `sources` names for it.
2. The set `set` names.
3. The environment variables.
4. The `fallback` set, which is `shared` unless you name another.

`fallback: none` keeps the enumeration to the sets it names: the environment
and the `shared` set aren't used, so one client's enumeration never uses
another's keys. A source the named sets have no credentials for is skipped.

The engine's log lists each source's credentials and where they came from,
such as `Shodan (acme), Censys (environment)`, and the database's journal
records the same for each session. Neither ever shows a value.

When an enumeration finds a credential exposed by the target, such as a key
in a web page, a document or a TXT record, Amass never uses or tests it.
Reports show its
kind, a masked preview and a reference, and models only ever see the masked
form. With the secrets key, the value itself is kept encrypted in the same
store. To read it, pass the reference from the report:

```bash
amass secrets found exposed_secret:github_token:<hash>
```

Each read is recorded in the journal.

---

## Key-less data sources

Many data sources need no credentials and run automatically. These include
certificate-transparency and passive-DNS sources such as:

- **CertSpotter** — subdomains from the Certificate Transparency logs
  through SSLMate's CertSpotter API, and **crt.sh** — the same logs through
  Sectigo's search, which is often overloaded.
- **Anubis** — subdomains from the Anubis-DB index (`anubisdb.com`).
- **Apple-App-Store** — for each iOS app a domain declares in its
  `apple-app-site-association` file, the app's name, developer, developer
  site and current version from Apple's lookup service, stored as a Product
  joined to the app's ID. Apple documents the service but not a lookup by
  bundle ID, which is the one Amass uses. Requests are 4 seconds apart, under
  the 20 a minute Apple documents, and each app is asked about once per TTL.
  Only the US storefront is asked.
- **urlscan.io** — names under a domain in scope, from the public scans
  of its pages in urlscan.io's Search API. Amass sends no key: the service
  answers under a quota for your address, and Amass stops asking once the
  service says the quota is used up. Without a key the service searched the
  last 30 days of scans when this was written (December 2026); the engine's
  log line for each search says how many days it covered (`days_searched`).

Every data source is its own plugin, named as in the table below, so each has
its own `ttl`, its own transformations (such as `FQDN->Keybase` or
`IPAddress->Spamhaus-DROP`) and its own lines in the engine log. Other key-less
sources include:

| What they find | Data sources (plugin names) |
| --- | --- |
| Code-host organizations | `GitHub-Organizations`, `GitLab-Groups` |
| Published packages | `Maven-Central`, `npm-Registry`, `NuGet`, `crates.io`, `RubyGems`, `Packagist` |
| Platform profiles for footprint handles | `GitHub-Users`, `GitLab-Users`, `Docker-Hub-Users`, `Codeberg-Users`, `Keybase`, `DEV-Community`, `Mastodon-Social`, `Bluesky`, `Telegram`, `Linktree` |
| Reputation listings of addresses and netblocks | `Spamhaus-DROP`, `Tor-Exit-List`, `FireHOL` |
| Routing records of netblocks | `RIPEstat` (route objects, RPKI, and the prefixes an autonomous system in scope announces), `RADb` (a maintainer's other routes) |
| Identity tenants and sign-in hosts | `Microsoft-Identity`, `Okta`, and `Identity`, which asks the organization's own hosts in active runs |

They query public endpoints that are rate-limited rather than
credentialed, so they work out of the box.

---

## A data source's TTL

How long a data source's results are reused is its transformation's `ttl`, in
minutes:

```yaml
transformations:
  FQDN->CertSpotter:
    ttl: 1440    # reuse results for one day
  FQDN->Shodan:
    ttl: 10080   # one week
```

A data source without its own entry takes its type's `->ALL` TTL, then
`transformations.default`'s.

---

## Opt-in breach-exposure sources

Two sources report which known data breaches an in-scope email address appears
in: breach name, date and the categories of data exposed, never the leaked
secret. Looking an address up sends it to the source, so neither runs unless
you choose it:

- `XposedOrNot` (free, no key) runs only when a transformation names it. A
  type's `->ALL` doesn't turn it on:

  ```yaml
  transformations:
    Identifier->XposedOrNot:
      ttl: 10080
  ```

- `HaveIBeenPwned` runs once it has a key:

  ```bash
  read -rs KEY && printf '%s' "$KEY" | amass secrets set HaveIBeenPwned apikey
  ```

---

## Tips

- Keep API keys out of configuration files and chat: use `amass secrets set`,
  the AI assistant's one-time key links, or the environment.
- Back up the secrets key with the database; stored credentials can't be read
  without it. Keep the two copies apart, though: whoever holds both can read
  every stored credential, and the database alone gives them nothing.
- When the database is on another host or is shared, keep the key off that
  host. Point `AMASS_SECRETS_KEY_FILE` at a file only the engine's own
  account can read, or pass the key in `AMASS_SECRETS_KEY` from a secret
  manager.
- `amass secrets list` shows which sources and fields are stored, never the
  values.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
