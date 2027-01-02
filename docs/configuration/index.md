
# Amass Configuration Guide

This document explains the structure and options available in Amass
configuration files. Amass uses YAML files to define its scan scope, data
sources, and operational options. Understanding these files will help you
customize Amass for your use case.

!!! tip "Build it in your browser"
    The [web interface](../usage/viz.md#settings) has a Settings page that
    explains every setting, checks the file as you change it, and saves it.

---

## Main Configuration: `config.yaml`

The main configuration file, typically named `config.yaml`, controls the scope
of your scan, scanning options, and transformation rules. Below is a breakdown
of its main sections:

### `seed`

The `seed` is where an enumeration **starts**: the existing knowledge about
the target. It is the one section you really need, because every seed entry
is collected from and is automatically in scope. A simple run needs only a
seed; add a `scope` section (below) only when the boundary should be wider
than the starting points.

**Supported Fields:**

- `domains` (array of strings): registered domains to begin from, the usual
  starting point (e.g., `owasp.org`).
- `names` (array of strings): known DNS names, or *leads* — normally
  subdomains of a domain already in scope, supplied from other tooling or
  past knowledge so the enumeration does not overlook them. Each lead's
  registered domain is added to the scope. The `-nf` command-line flag adds
  names the same way.
- `names_file` (string): path to a file of leads, one name per line. A
  relative path starts at the config file's folder.
- `ips` (array of strings): IP addresses to begin from. Supports single IPs,
  dash-ranges, and full ranges.
- `cidrs` (array of strings): CIDR ranges to begin from (e.g., `192.0.2.0/24`).
- `asns` (array of ints): autonomous system numbers to begin from.
- `organizations` (array of strings): company names to begin from; the
  engine resolves each to its registered domains, networks and systems.
- `phones` (array of strings): phone numbers to begin from; the engine
  resolves each to the organizations tied to the number and their domains.
  Seed only: a number pivots to organizations, it does not bound the scope.
- `street_addresses` (array of strings): street addresses to begin from; the
  engine resolves each to the organizations at the address and their
  domains. Name the city and the country, or a US state and ZIP code. Seed
  only: a shared or registered-agent address is held for review rather than
  enumerated.

[Guiding an enumeration](guiding.md) shows how to start from an
organization, a phone number or a street address, and the example files for
each.

**Example:**

```yaml
seed:
  domains:
    - owasp.org
  names:
    - vpn.owasp.org
    - api.owasp.org
  names_file: ./known-names.txt
  cidrs:
    - 192.0.2.0/24
  asns:
    - 64496
  organizations:
    - Example Corporation
  street_addresses:
    - 1 Main St, Anytown, CA 94000
```

### `scope`

The `scope` is the **boundary** a discovered asset must fall within to be
kept. The engine may widen the scope as it finds evidence (for example, a
netblock or domain registered to an in-scope organization), as far as the
expansion policy allows, so it is a starting boundary, not a hard cap. The
policy is each transformation's `reach` and `confidence`; see
[transformations](transformations.md). `policy-strict.yaml`, in the examples
beside `config.yaml`, holds a run to exactly the scope you give it.
Leave `scope` out to bound the run by the seed alone; list entries here only
to allow assets beyond the seed.

**Supported Fields:**

- `domains` (array of strings): registered domain names allowed in scope.
- `ips` (array of strings): IP addresses allowed in scope. Supports single
  IPs (e.g., `192.0.2.1`), dash-ranges (e.g., `192.168.0.3-8`), and full
  ranges (e.g., `192.168.0.10-192.168.0.20`).
- `asns` (array of ints): autonomous systems allowed in scope (their
  announced networks).
- `cidrs` (array of strings): CIDR ranges allowed in scope.
- `organizations` (array of strings): companies discovered assets must be
  attributable to.
- `ports` (array of ints): ports active enumeration may probe on in-scope
  addresses. Leave out to probe every port the probes know, and those Shodan
  reports open on an address when it has a key; list ports only to narrow that
  (ranges such as `8000-8010` also work).
- `blacklist` (array of strings): names that will never be investigated, with
  everything below them.

**Example:**

```yaml
scope:
  domains:
    - owasp.org
  cidrs:
    - 192.0.2.0/24
  organizations:
    - Example Corporation
  ports:
    - 80
    - 443
  blacklist:
    - internal.owasp.org
```

### `options`

The `options` section controls data sources, brute force, alterations,
engine/database connections, and default values for transforms. Each option is
handled by dedicated loader functions in Amass, and must match the expected
type.

**Supported Options:**

Data source credentials are never options: they come from the environment and
the Asset Database's encrypted store. See
[Data Sources Configuration](data_sources.md).

- `engine` (string): URL for the Amass engine API (e.g., `http://127.0.0.1:4000`).
- `database` (string): Database connection string (e.g.,
  `bolt://neo4j:amass4OWASP@neo4j:7687/neo4j` or
  `postgres://amass:amass4OWASP@assetdb:5432/assetdb`).
  A PostgreSQL connection asks for TLS and goes on without it when the server
  has none. For a database on another host, add
  `?sslmode=verify-full&sslrootcert=/path/ca.pem`, which refuses a server
  that can't be verified. Write characters such as `@`, `/`, `?` and `#` in a
  password percent-encoded (`%40`, `%2F`, `%3F`, `%23`).
- `bruteforce` (object):
  - `enabled` (bool): Try each word of a list in front of the domains and the
    subdomains found. See [brute forcing](../usage/enum.md#names-and-brute-forcing).
  - `wordlists` (array of strings): Wordlist files to use instead of the 1,900
    common names that come with Amass. Each can be plain text or gzipped.
- `alterations` (object):
  - `enabled` (bool): Enable or disable name alteration techniques.
  - `wordlists` (array of strings): Wordlist files to use instead of the list
    that comes with Amass. Each can be plain text or gzipped.
  - Amass asks DNS about each altered name and stores only the ones that
    exist. A name that only a DNS wildcard answers for is left out.
- `resolvers` (array of strings): DNS resolvers for the enumeration's
  queries. Each entry is an IP address, with an optional port, or the path of
  a file listing one resolver per line. The `-r` and `-rf` flags override it.
- `trusted_resolvers` (array of strings): trusted DNS resolvers, in the same
  form. The first one tests for DNS wildcards, and they take the queries when
  `resolvers` is not set. The `-tr` flag overrides it. Without either
  setting, the engine's default public resolvers are used.
- `interface` (string): the network interface on the engine's host that the
  enumeration's traffic leaves through: an interface name, such as `eth0`, or
  one of the host's IP addresses. It covers HTTP requests, DNS queries, WHOIS
  and active probes. The `-iface` flag overrides it. Without it, the engine's
  own interface setting applies.
- `active_route` (string): the route active traffic takes (certificate,
  banner and HTTP probes, JARM fingerprints and zone transfers): an interface
  on the engine's host, or a proxy URL: `socks5h://host:port` (the proxy
  resolves names, as Tor needs), `socks5://host:port` or `http://host:port`
  (CONNECT). Active traffic never falls back to a direct connection: when the
  proxy is down the enumeration doesn't start, and a destination the proxy or
  a Tor exit refuses is skipped, not reported as closed. Through a proxy,
  probes wait three times as long. The `-active-route` flag overrides it.
- `active_udp_route` (string): the interface active UDP leaves from when
  `active_route` is a proxy, which carries TCP only. Without it, no active
  UDP is sent through a proxy route. The `-active-udp-route` flag overrides
  it.
- `active` (bool): Enable active enumeration (e.g., zone transfers, certificate
  checks).
- `background_hold` (duration, default `20m`): how long an enumeration keeps
  working on background collection once its other work is done. The web
  archives' lists of a domain's URLs (the Wayback Machine and Common Crawl)
  are such work, when the policy switches them on; see
  [transformations](transformations.md). A list can take an hour to answer for
  a big domain, so it's read beside the rest of the enumeration, one domain at
  a time (enumerations running at once take turns), and never holds it up. Each
  archive is asked first for the domain's documents (PDF and Office files), a
  small query that answers quickly, so documents are fetched while the full list
  is still being read. An archive that doesn't answer is asked once in a run,
  and again in the next run. A domain still waiting when the hold runs out is
  left for the next run, and the log says so. The same goes for a data source
  that refuses requests for a while: what it was still to be asked is left for
  the next run. `0` waits for none: background collection runs only while the
  run has other work. Longer holds, such as
  `2h`, suit runs that can wait for the archives. At most `24h`.
- `evidence_age` (object): how the age of stored evidence is weighed. A record
  that Amass has not seen again, although it has seen the asset the record
  belongs to, for longer than that kind of evidence allows is stale, and
  strong evidence that rests on it counts as supporting (see
  [When a domain is added without you](../usage/scope.md#when-a-domain-is-added-without-you)).
  `apply` (default `true`): `false` keeps evidence from ever going stale.
  `scale` (default `1`, above `0`, at most `100`): multiplies every window;
  `2` suits a database you refresh rarely. `days`: the window of single
  signals by ID, in whole days, in place of the built-in one (60 for DNS and
  web evidence, 180 for registries and public sources); `0` keeps that
  signal's evidence from going stale. `amass review signals` and
  `amass review signals domains` list the IDs and their windows. For
  example,
  `evidence_age: {scale: 2, days: {reverse-dns-own-network: 30}}`.
- `examine` (object): bounds the second look Amass takes at a domain it left
  for review as a possible domain of the organization, when it looks up the
  domain's registration and resolves its name (see
  [How the scope grows](../usage/scope.md)). `candidates` (default `25`, at most
  `1000`) is how many such domains an enumeration examines; `0` examines none.
  `names`
  (default `100`, at most `10000`) is how many names already known under one
  of them are resolved along with it. For example,
  `examine: {candidates: 50, names: 200}`.
- `exposure_checks` (bool, default `false`): in active mode, also ask each
  live web host in scope, once per path, for well-known files and pages that
  expose source control, environment files and server internals (`/.git/HEAD`,
  `/.env`, `/server-status`, `/actuator`, `/metrics`, OpenAPI documents, error
  logs and similar). A path is reported only when its answer is what the check
  looks for. It also starts an NTLM login with no name and no password on the
  RDP, SMB, MS-SQL, SMTP, IMAP and POP3 services Amass finds, and on web
  services that offer NTLM. The server's challenge gives the DNS names of its
  host, its domain and its forest, which are stored as names the service
  gives (`hostname` and `domain`). The login is cancelled, never finished,
  but a target may log it as a failed login. Off by default, since the
  requests look like a scanner's to the target.
- `join_running_jobs` (bool, default `true`): when engines share a
  PostgreSQL or SQLite Asset Database and another engine is already
  enumerating the same scope, join that enumeration and share its work.
  `false` starts a separate enumeration instead, as `amass enum -no-join`
  does. See [Several engines on one database](../engine/index.md#several-engines-on-one-database).
- `max_job_workers` (whole number, default `0`): the most engines that may
  work on an enumeration started with this configuration at once. Pool
  workers (`amass engine -worker`) don't join an enumeration that has this
  many, so other enumerations get their help. An engine asked to enumerate
  the same scope still joins. `0` sets no cap. Engines that join use the
  value the enumeration started with, not their own.
- `dispatch` (string, default `phased`): how the engine runs the data
  sources and probes for each asset it finds. `phased` runs DNS resolution
  first, then all the remaining sources and probes at once, so slow or
  rate-limited sources don't hold an asset up. A site is crawled only after
  its robots.txt and sitemaps have been read. Each source keeps its own
  limits, and the engine's probe gate bounds how many probes reach one
  domain, name or address at a time. `positions` runs them one after another,
  as earlier versions of Amass did.
- `probe_intensity` (whole number from `0` to `9`, default `2`): which hellos
  active enumeration sends to an open port that says nothing first, not even
  inside a TLS handshake. A hello is the first message a client of a
  protocol sends: an RDP connection request, an SMB negotiate, an MS-SQL
  prelogin, an LDAP read of the root entry, or blank lines. A server that
  waits for its client answers one and names its protocol. A port gets the
  hellos it is known for (3389, 445, 1433 and 389), plus every other hello
  whose rarity is at most this number. Rarity runs from `1`, which draws an
  answer from most servers, to `9`. `0` sends no hello. Each hello is a paced
  connection of its own and waits up to 3 seconds, so a higher number makes
  silent ports slower. No hello carries a credential or a command that
  changes anything.
- `nominatim_url` (URL, default `https://nominatim.openstreetmap.org`): the
  Nominatim server that gives street addresses outside the United States
  their position. US addresses go to the US Census Bureau's geocoder.
  OpenStreetMap's own server, the default, is a shared community service, so
  the engine asks it at most once a second, however many enumerations run,
  and asks about each address only once. A server of your own is asked up to
  ten times a second.
- `crowler` (object, not set by default): a
  [CROWler](https://github.com/pzaino/thecrowler), the heavier web crawler,
  which reads a site in a browser and so finds the pages and links that only
  JavaScript makes. The built-in crawler stays the default. It hands a site
  to the CROWler only in active mode, and only when this section can be
  used, the CROWler's account is stored and the CROWler answers as ready.
  Otherwise it crawls the site itself, and the engine's log says why the
  CROWler isn't used, so a mistake here never stops an enumeration. What is
  stored of a page depends on two settings of the CROWler's own,
  `crawler.collect_html` and `crawler.collect_events` (see
  [The CROWler](../usage/crowler.md)).
  - `url` (URL): the address of the CROWler's General API.
  - `allow_http` (bool, default `false`): let `url` be plain HTTP, for a
    CROWler on a trusted private network. Without it a plain HTTP address is
    refused, since the account's password would travel in the clear.
  - `enabled` (bool, default `true`): `false` leaves the CROWler alone.
  - `wait` (duration from `1m` to `6h`, default `30m`): how long one site's
    crawl may take once the CROWler has begun it. The time a site waits its
    turn in the CROWler's queue doesn't count. The pages read by then are
    kept.
  - `sites` (whole number from `1` to `16`, not set by default): a cap on
    how many sites a run keeps with the CROWler at once. Without it, every
    site is handed over as soon as it is found, and the CROWler queues them.
  - `images` (path, not set by default): the folder, as Amass sees it,
    where the CROWler writes its screenshots. With it, and with the
    CROWler's own `crawler.source_screenshot` on, a site's start page is
    marked with the screenshot taken of it, and the Explorer shows it. The
    engine and the server that draws the Explorer only read the folder
    (see [screenshots](../usage/crowler.md#screenshots-of-a-sites-start-page)).
  - The account is never written here. Store it once with
    `amass secrets set CROWler username` and
    `amass secrets set CROWler password`.
- `photon_url` (URL, no default): a Photon geocoding server of your own. It
  gives a precise position, such as a photo's GPS position, its street
  address when Nominatim gives none: one with a house number within 50 m.
  Photon's public demonstration server isn't for an application's use, so
  nothing is asked unless this is set.
- `probe_printer_ports` (bool, default `false`): let the active probes that
  send data reach TCP ports 9100 to 9107 when `scope.ports` lists them. These
  probes send HTTP requests, TLS handshakes and protocol hellos. A printer on
  one of those ports may print whatever arrives, so they are sent nothing by
  default. A probe that only listens for a greeting still reaches them. Set
  `true` only where nothing on those ports prints.
- `probe_rate` (number above `0`, no limit by default): the most active
  requests and connections a second that the enumeration sends to its targets,
  all hosts together. DNS queries through the resolvers and requests to data
  sources don't count. Each engine of a shared enumeration keeps to it on its
  own.
- `probe_headers` (names and values, none by default): HTTP headers that every
  active request to a host in scope carries, such as the one a bug bounty
  program asks its testers to send. Data sources and hosts out of scope don't
  get them. A header that HTTP doesn't allow stops the run before it starts.
  While `probe_rate` or `probe_headers` is set, sites aren't handed to the
  CROWler, whose browser would keep to neither.
- `sweep_probes` (`likely`, `named` or `all`, default `likely`): in active
  mode, how Amass probes the neighboring addresses it stores around each host
  it locates in address space the scope holds. It applies only to such an
  address with no DNS name. `likely` tries the ports of `sweep_first_ports`
  and probes the others only when one of them accepts or refuses the
  connection; `named` doesn't probe it; `all` probes every port. See
  [Passive vs. active collection](../usage/enum.md#active-collection).
- `sweep_first_ports` (array of ints, default `[443, 80, 22]`): the ports
  `sweep_probes: likely` tries first. Only those that `scope.ports` allows
  are tried.
- `sweep_first_pace_ms` (int, default `500`): the milliseconds between the
  first-port tries of two neighboring addresses under `sweep_probes: likely`.
  They are made in the background, one address each interval. A longer
  interval is gentler on the network and makes a large netblock take longer;
  `1000` was seen to miss no service. `0` tries each address as soon as it is
  handled.
- `secrets` (object): the credential sets the enumeration takes data source
  credentials from: `set`, a set to use first; `fallback`, the set used last
  (default `shared`, or `none` for no other keys); and `sources`, a set for
  single data sources. See
  [Credential sets](data_sources.md#credential-sets).
- `export` (object): the systems `amass export` sends records to and
  `amass reconcile` reads inventories from, each under its name: `splunk`,
  `elastic`, `sentinel`, `taxii`, `defectdojo`, `pagerduty`, `jira`,
  `sysreptor`, `faraday`, `netbox`, `servicenow`, `jira-assets`, the DNS
  accounts `route53`, `cloudflare`, `azure-dns` and `google-dns`, and the
  accounts' addresses `aws-ips`, `azure-ips` and `google-ips`. A system
  is used only when a command names it with `-to` or `-from`. No
  token, key or password is set here; a setting named like one is
  refused. The default configuration file carries a commented example of
  each. See [Exports](../usage/export.md). One setting there is not a
  system: `scope` is the path of the engagement's scope file, which
  holds the exports that aim other tools, such as `amass export targets`
  and `amass export nmap`, to what a test may touch. See
  [The engagement's scope file](../usage/export/tools.md#the-engagements-scope-file).
- `expansion` (object): bounds how much one run may add on its own, beside the
  [policy](guiding.md) that says what it may add. `admissions` is how many
  domains, netblocks and autonomous systems its scope may take in, and
  `model_decisions` is how many candidates it may ask the main model about. What
  is over a limit waits for your review. Both are whole numbers up to `10000`,
  with no limit unless you set one.
- `organization_aliases` (string): the path of a JSON file of names you know an
  organization by, such as a trade name or a former one, each pointing at the
  organization's `unique_id`:
  `{"aliases": [{"alias": "Example", "unique_id": "...", "source": "..."}]}`.
  Amass uses them to find organizations, to match a page's copyright notice and
  to compare duplicates. An alias alone never creates an organization.
- `ai` (object): Optional model settings for `amass ai` and the MCP server;
  enumeration needs no model, and nothing here turns AI on by itself. See
  [`options.ai`](#optionsai) below.

> **Notice:** Relative paths are relative to the config file location.

**Example:**

```yaml
options:
  engine: "http://127.0.0.1:4000"
  database: "bolt://neo4j:amass4OWASP@neo4j:7687/neo4j"
  bruteforce:
    enabled: false
    wordlists:
      - "./namelist.txt"
  alterations:
    enabled: false
    wordlists:
      - "./alterations.txt"
  active: true
```

#### `options.ai`

The model settings for questions (`amass ai ask`), model-assisted review and
the MCP server, and, under `documents`, the one model allowed to read the
content of collected documents. Each `AMASS_LLM_*` environment variable
overrides its setting, and `amass ai` flags override both. An enumeration
sends these settings to the engine, where the engine's own environment
variables override them in the same way. A misspelled key
stops the configuration from loading, and an `ai` section at the top level
of the file is refused with a message to move it under `options`.

`attribution` sets how the automatic decisions are made during an
enumeration: ownership, merges of duplicate organizations, admissions into
scope and whether a name is a person's or an organization's. `auto` (the
default) applies the strong ones and records the rest for review, `journal`
records them all for review, and `off` turns them off. It needs no model; see
[AI](../ai/index.md) for what a main model adds.

```yaml
options:
  ai:
    provider: ollama            # ollama, compatible or anthropic
    endpoint: http://127.0.0.1:11434
    model: qwen3:8b
    model_timeout: 4m
    attribution: auto           # automatic decisions: auto, journal or off
    documents:                  # see "Documents and the document model"
      enabled: true
      provider: ollama
      endpoint: http://127.0.0.1:11434
      model: qwen3:8b
      share_with_assistants: false
    contributions:
      strong_evidence: false    # let assistants' contributions be strong evidence
```

The other settings are rarely needed. Each has a default that suits most uses:

| Setting | Default | What it sets |
| :--- | :--- | :--- |
| `api_key_env` | `AMASS_LLM_API_KEY` | The variable that holds a hosted model's key, never the key. Its name must end in `_API_KEY` |
| `allow_http` | `false` | Allows a model over plain HTTP on a trusted private network |
| `investigation_timeout` | `8m` | How long one question may take, at most `30m` |
| `max_tokens`, `temperature` | the provider's | The length and the randomness of a model's reply |
| `context_tokens` | `16384` | The size of an Ollama model's context |
| `think` | `false` | Lets an Ollama reasoning model think first, which is slower |
| `depth` | `16` with target types, else `1` | The longest path a question searches |
| `max_matches` | `20` | The most paths an answer returns |
| `max_paths_per_asset` | `3` | The most paths kept for one asset, `1` to `8` |
| `max_expansions` | `0` | The most further searches a model may guide |
| `guidance_rounds` | `2` | How many times a model may steer the search, `0` to `3` |
| `classifier_applies` | `false` | Lets a [trained classifier](../ai/index.md#person-or-organization) apply its confident answers |
| `classifier_endpoint`, `classifier_model` | none | The [triage classifier](../ai/classification.md), as a service or a file |
| `classifier_review` | `true` | Sends what the triage classifier picks to review |
| `announce_decisions` | `true` with attribution | Tells you, at the end of a run, what was decided and proposed |
| `journal` | `review.jsonl` in the output directory | The review journal, when the database keeps none |
| `attribution_canary_every` | `0` (off) | A diagnostic: checks every so many passes that cached reads change nothing |

`contributions.strong_evidence` decides whether what an assistant adds with
the MCP `contribute` tool can be strong evidence. Off (the default), a strong
signal that only a contribution supports, such as a registrant organization
an assistant recorded, counts as supporting evidence: it adds weight and
backs up other evidence, but can't on its own propose or apply an ownership
relationship, widen scope or merge organizations. Contributed assets are
investigated either way.

See [Documents and the document model](../ai/documents.md) for the document
model's settings and examples for the containerized Ollama, an Ollama on the
host and hosted providers.

#### Environment Variables for Engine and Database

Amass supports configuring the Engine API and Database connection using
environment variables as an alternative to specifying the `engine` or `database`
URI in the `options` section. **If you specify a URI in the config file for
either `engine` or `database`, Amass will NOT use the corresponding environment
variables for that object.** There is no merging of environment variables and
config values per object—it's either one or the other for each. The one
exception is the engine's user name and password: a client sends them
whenever its engine URL carries none.

**Engine API Environment Variables:**

- `AMASS_ENGINE_USER`: Username for Engine API authentication
- `AMASS_ENGINE_PASSWORD`: Password for Engine API authentication (see
  [Who the engine answers](../engine/index.md#who-the-engine-answers))
- `AMASS_ENGINE_HOST`: Host for the Engine API (default: `localhost`)
- `AMASS_ENGINE_PORT`: Port for the Engine API (default: `4000`)
- `AMASS_ENGINE_SCHEME`: Scheme for the Engine API (`http` or `https`, default:
  `http`, or `https` where the engine has a certificate)
- `AMASS_ENGINE_TLS_CERT` and `AMASS_ENGINE_TLS_KEY`: PEM files of the
  certificate and private key the engine serves HTTPS with. Set both, on the
  engine.
- `AMASS_ENGINE_TLS_CA`: PEM file of a certificate authority, or of the
  engine's own certificate, that a client trusts for the Engine API besides
  the system's authorities
- `AMASS_ENGINE_ALLOW_HTTP`: `true` lets the Engine API's password cross
  between hosts over plain HTTP, for a private network. Without it the engine
  and its clients refuse.

**Database Environment Variables:**

- `AMASS_DB_USER`: Username for the database
- `AMASS_DB_PASSWORD`: Password for the database
- `AMASS_DB_HOST`: Host for the database (default: `localhost`)
- `AMASS_DB_PORT`: Port for the database (default: `5432`)
- `AMASS_DB_NAME`: Database name (default: `assetdb`)

**Important:**

- If you set the `engine` or `database` URI in the config file, Amass will use
  only that value and ignore the related environment variables for that object.
- You cannot mix or merge environment variable values with a URI specified in
  the config for either the Engine API or the Database. For now, it is one or
  the other, per object.

---

### `transformations`

The `transformations` section controls how assets should be proccessed, how long
results from specific transforms are considered valid (TTL), and the minimum
confidence level. This can be customized per entity and transform type.

- Each transformation key is parsed as `<from>-><to>`. Amass validates these
  against the Open Asset Model (OAM) and ensures there are no conflicts (e.g.,
  you can't have both `FQDN->ALL` and `FQDN->none`). You can set `ttl`,
  `confidence`, `priority`, and `exclude` for each transformation.
- The one key that isn't `<from>-><to>` is `default`: the `ttl`,
  `confidence`, `priority`, `reach` and `hops` a transformation takes when it
  sets none and its type's `->ALL` sets none either.
- You can add or modify transformations in Go by editing the
  `Config.Transformations` map and calling validation methods.

**Supported Format:**
  
- `<from>-><to>` (object):
  - `ttl` (int, optional): Time-to-live for this transformation result, in minutes.
  - `confidence` (int, optional): Confidence value for this transformation (percentage).
  - `priority` (int, optional): Priority value for this transformation.
  - `exclude` (array of strings, optional): List of transforms to exclude.
In this example, the TTL and confidence settings will only apply when the
transformation is handled by the plugin named `myplugin`.

> **Tip:** Use `ALL` as the transform to apply the rule to all transforms for a
> given entity.

**Example:**

```yaml
transformations:
  FQDN->DNS:
    ttl: 1440
  FQDN->DomainRecord:
    ttl: 43200
  Account->ALL:
    ttl: 1080
```

**Granular Example (per plugin):**
[Amass handles plugin level granularity](https://github.com/owasp-amass/amass/blob/main/engine/plugins/support/support.go#L91C1-L105C1).
You can specify transformation rules as granularly as you want—even down to a
single plugin. If you use the plugin's name as the `<to>` in your `<from>-><to>`
transformation key, Amass will apply that rule only for that plugin. This
enables highly targeted configuration and fine-grained control over how results
are handled for each plugin.

```yaml
transformations:
  FQDN->myplugin:
    ttl: 60
    confidence: 90
```

---

For more details, see the
[example configuration files](https://github.com/owasp-amass/amass/tree/main/resources)
and the [Amass documentation](https://github.com/owasp-amass/amass/wiki).

---

## How Amass Loads Configuration

Amass supports flexible configuration loading. allowing you to control settings
via YAML files, environment variables, and programmatic overrides.

### Configuration Loading Order

1. **Explicit file**: If you specify a config file path (e.g., with `-config`),
   it is loaded first.
2. **Environment variable**: If the `AMASS_CONFIG` environment variable is set,
   its path is used.
3. **Default locations**: Amass looks for `config.yaml` in the Amass directory,
   then for `/etc/amass/config.yaml`, which Windows doesn't have.

The Amass directory also holds the local database and the logs, unless `-dir`
names another:

| System | Amass directory |
| :--- | :--- |
| Linux | `~/.config/amass` |
| macOS | `~/Library/Application Support/amass` |
| Windows | `%AppData%\amass` |

### Programmatic Configuration

If you use Amass as a Go library, you can construct a `Config` object directly
in code, set fields, and call methods like `LoadSettings()` or `AcquireConfig()`
to merge YAML and programmatic settings.

---

## Advanced Configuration Details

Amass uses Go interfaces and flexible types in its configuration structs to
allow for advanced and custom settings:

- **Flexible Options:** [The `options` section in YAML is loaded into a
  `map[string]interface{}`](https://github.com/owasp-amass/amass/blob/f46cda51b3e9a701a0498eafa0e9f82a0f26e864/config/config.go#L67).
  This means you can add arbitrary keys and values—even ones not officially
  documented. If Amass has a loader for your option (like `active`, or future
  features), it will be parsed and used (e.g.,
  check out the code for
  [loading the `database` option](https://github.com/owasp-amass/amass/blob/f46cda51b3e9a701a0498eafa0e9f82a0f26e864/config/graphdb.go#L40-L57)).
  Otherwise, you can access these values programmatically if you use Amass as a
  library.

- **Scope Parsing:** The `Scope` struct uses fields like
  `PortsRaw []interface{}` so you can specify ports as single values, lists, or
  ranges in YAML. Amass normalizes these internally, so you have flexibility in
  how you define scope.

- **Loader Functions:** After deserialization,
  [Amass runs a series of loader functions to process, validate, and normalize settings](https://github.com/owasp-amass/amass/blob/f46cda51b3e9a701a0498eafa0e9f82a0f26e864/config/config.go#L292-L302).
  This means you can experiment with new options or override behaviors by adding
  new keys to your YAML, as long as you handle them in your own fork or via the
  Go API.

- **Programmatic Access:** If you use Amass as a Go library, you can read,
  modify, or extend the config structs directly, including any custom or
  experimental options you add to your YAML.

> **Tip:** This flexibility is powerful for advanced users and developers, but
> be careful—unsupported or misspelled options may be silently ignored unless
> handled in code.
