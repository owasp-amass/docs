# :material-magnify-scan: Enumeration

`amass enum` runs a collection against a target and stores everything it
observes in the [Asset Database](../asset_db/index.md). It talks to the
collection engine, starting a local one when none is already running.

```bash
amass enum -d example.com
```

## :material-target: Choosing the target

| Flag | Meaning |
| :--- | :--- |
| `-d <domain>` | Root domain names, comma-separated and repeatable |
| `-df <file>` | A file of root domain names |
| `-addr <ips>` / `-addrf <file>` | IP addresses and ranges (`192.168.1.1-254`) |
| `-cidr <cidrs>` / `-cidrf <file>` | CIDR ranges, comma-separated and repeatable |
| `-asn <asns>` | Autonomous system numbers, comma-separated and repeatable |
| `-bl <names>` / `-blf <file>` | Subdomains to exclude from investigation |

Giving an organization's own netblocks (`-cidr`) or autonomous systems
(`-asn`) puts that address space in scope, so active probes cover its
servers, not only the hosts its names resolve to.

## :material-radar-off: Passive vs. active collection { #active-collection }

Collection is **passive** by default — data sources and the DNS only.

```bash
amass enum -active -d example.com
```

`-active` adds collection that contacts the target directly: zone transfer
attempts, certificate name grabs, service probes on in-scope addresses, and
the files a site publishes, such as `security.txt`, `ads.txt`, the mail policy
(MTA-STS) and the sign-in discovery document.
Amass probes every port of a service by default (`-p` narrows the list) and
covers SSH, the mail, file, news, Telnet, MySQL and VNC greetings, HTTP, and
JARM.

A port that takes the connection but doesn't answer as a web server is
identified next. Amass listens for what the server says first, such as an
SSH, MySQL, VNC or Telnet greeting, on whatever port it runs. If the server
says nothing, Amass tries a TLS handshake and listens inside it. If it's
still silent, Amass sends hellos, the first message a client of a protocol
sends (RDP, SMB, MS-SQL, LDAP, or blank lines), as `probe_intensity`
allows. A TLS service is recorded with its certificate even when its
greeting isn't recognized. No credential and no command that changes
anything is sent, and nothing is sent to the printer ports (see
`probe_printer_ports` in [Configuration](../configuration/index.md)).

A bug bounty program may ask its testers to identify themselves and to keep to
a rate. `-header` adds an HTTP header to every request to a host in scope, and
`-rate` limits the requests and connections of the whole run, all hosts
together:

```bash
amass enum -active -d example.com -header "X-Bug-Bounty: your-name" -rate 5
```

To keep Amass from looking like a port scan to a firewall — and to avoid
being auto-blocked, which would collect nothing — active collection spaces
each host's probes a short, randomized interval apart and probes a host's
ports in a random order. Different hosts are probed in parallel, so pacing
one host does not slow an enumeration with many hosts in flight. Pacing only
ever delays a probe; it never skips one or changes a result. Two options
tune it (bounded defaults; set in `options:`):

```yaml
options:
  probe_pace_ms: 500     # minimum spacing between probes to one host
  probe_jitter_ms: 1500  # additional random spread
  probe_timeout_ms: 2000 # longest a probe waits to connect to a port
```

`probe_timeout_ms` applies to every probe, HTTP included. Most probed ports
never answer, and each waits out this timeout, so it is the main lever on how
long active collection takes; raise it for slow or distant networks.

Set `probe_pace_ms: 0` to turn pacing off when you are probing hosts you
control and want maximum speed.

The engine also bounds how many probes are in flight at once from its public
address, across every enumeration it runs: by default 16 to one registered
domain, 4 to one host name and 8 to one IP address. Names behind a CDN share
a few edge addresses, and too many connections to them at once get the
probes slowed or dropped. A probe waits its turn before its own timeout
starts. An enumeration can set lower limits for its own probes:

```yaml
options:
  probe_per_domain: 8    # probes in flight to one registered domain
  probe_per_name: 1      # to one host name
  probe_per_address: 2   # to one IP address
```

These can only lower the engine's limits. To raise them, set them for the
engine (see [How the Engine Works](../engine/index.md)).

Amass also looks up the reverse DNS names of the addresses around each host it
locates, in passive runs too. Outside the address space the scope holds, only
the names it finds in scope are stored, not the addresses. Inside it, the
addresses are stored as well, and an active run probes them. Most of those
addresses have no host behind them. By default, an address found only that way,
with no DNS name, is first tried on three ports (443, 80 and 22), and its other
ports are probed only when one of the three accepts or refuses the connection.
Those first tries are made in the background, two addresses a second, while the
run goes on. Three options change that:

```yaml
options:
  sweep_probes: likely             # or all, or named
  sweep_first_ports: [443, 80, 22] # the ports likely tries first
  sweep_first_pace_ms: 500         # time between two addresses' first tries
```

| `sweep_probes` | A neighboring address with no DNS name |
| :--- | :--- |
| `likely` | Gets the first ports; the others follow a sign of a host |
| `named` | Is not probed |
| `all` | Is probed on every port |

An address has a DNS name when a name resolves to it or its reverse lookup
answers. Such an address, and any address found another way, is probed on
every port whatever the value, and an address that gains a name later in
the run is then probed in full. Only first ports that `-p` allows are
tried. Choose `all` to find a host that has no DNS name and drops the first
ports; in a large network that is most of the probes the run sends, nearly
all of them unanswered.

The first tries are paced because reaching several new addresses a second,
most of which nothing answers at, can cost the run connections to the hosts
that are there. At the default a network with 2,500 neighboring addresses
takes about 30 minutes of background tries. Set `sweep_first_pace_ms` to
`1000` to be thorough: at that pace no service was seen to be missed, where
the default missed a few on addresses with no DNS name, and the tries take
half as long again. A lower value shortens them and risks more; `0` tries
each address as soon as it is handled.

!!! warning "Authorized use"
    Active collection sends traffic to the target's own infrastructure.
    Only enumerate assets you own or are explicitly authorized to assess.

### See the plan first

Add `-plan` to any command to see what it would do. Nothing is sent, and the
engine isn't needed:

```bash
amass enum -d example.com -active -plan
```

It shows where the run starts and what may be added, how many data sources it
asks, how many names it would guess, and which ports of the target it would
contact. Run the same command without `-plan` to start it.

## :material-dns: Names and brute forcing

| Flag | Meaning |
| :--- | :--- |
| `-brute` | Try each word of a list in front of the domains and the subdomains found |
| `-w <file>` | A wordlist for brute forcing, instead of the 1,900 common names that come with Amass |
| `-wm <mask>` | Masks for brute forcing: `web?d` is `web0` to `web9`, `?l` a letter, `?a` any character |
| `-norecursive` | Brute force below the domains only |
| `-min-for-recursive <n>` | Names found right below a subdomain before the words are tried there (default 1) |
| `-max-depth <n>` | Most labels a brute forced name has in front of the domain (default no limit) |
| `-alts` | Try altered forms of the names found |
| `-aw <file>` / `-awm <mask>` | Wordlist and masks for alterations |
| `-nf <file>` | Seed names already known from other tools. A run goes on without a missing file |

Brute forcing and alterations ask only the DNS resolvers, never the target's
hosts, and work without `-active`. A name is stored when DNS has it, and one
that only a wildcard answers for is left out. Each works without the other.

With a long wordlist, give the run more resolvers (`-rf`): each one is asked at
a limited pace.

## :material-arrow-expand: Scope and resolvers

| Flag | Meaning |
| :--- | :--- |
| `-p <ports>` | Ports and ranges (`8000-8100`) to probe (default: FTP, SSH, mail, web, mgmt) |
| `-header "<name>: <value>"` | HTTP header that active requests to the target carry (repeatable) |
| `-rate <number>` | Most active requests and connections a second to the target (default: no limit) |
| `-r <ips>` / `-rf <file>` | DNS resolvers to send this enumeration's queries to |
| `-tr <ips>` | Trusted DNS resolvers: the first one tests for DNS wildcards, and they take the queries when no `-r` resolvers are given |
| `-iface <name>` | Network interface on the engine's host (a name such as `eth0`, or one of its IP addresses) to send this enumeration's traffic through |
| `-active-route <iface or URL>` | Route for this enumeration's active traffic: an interface on the engine's host, or a proxy URL such as `socks5h://tor:9050` |
| `-active-udp-route <iface>` | Interface for active UDP when the active route is a proxy |
| `-timeout <minutes>` | Minutes without progress before stopping (default 30) |

A resolver is an IP address, with an optional port (`192.0.2.53:5353`). Without
`-r` or `-tr`, the engine uses its default public resolvers. However many
enumerations share a resolver, the engine keeps the queries it sends to it
under its per-resolver limit (`-resolver-qps`, see
[How the Engine Works](../engine/index.md)).

`-iface` names an interface on the host the engine runs on, which may not be
the host you run `amass enum` from. Without it, the enumeration uses the
engine's own interface setting.

## :material-cog: Engine, data sources and output

| Flag | Meaning |
| :--- | :--- |
| `-engine <url>` | Collection engine URL (default `http://127.0.0.1:4000`). An engine on another host [asks for credentials and HTTPS](../engine/index.md#who-the-engine-answers): put them in the URL (`https://user:password@host:4000`) or set `AMASS_ENGINE_USER` and `AMASS_ENGINE_PASSWORD` |
| `-no-join` | Start a separate enumeration even when another engine on the same database is already enumerating this scope; without it, this enumeration [joins that one](../engine/index.md#several-engines-on-one-database) and says so |
| `-list` | List the enumerations running on the engine (`-engine`, or the configuration's `engine` option): each session, the registered domains in its scope and its progress |
| `-plan` | Show what the enumeration would do, and start nothing |
| `-list-sources` | Print the data sources and the other plugins, marking those that need credentials with the fields they read, or that the environment gives them, and exit without enumerating |
| `-include <names>` | Ask only these data sources |
| `-exclude <names>` | Leave out these data sources or other plugins |
| `-config <file>` / `-dir <path>` | Configuration file and data directory |
| `-oA <prefix>` | Path prefix for all output files |
| `-log <file>` | Where errors are written |
| `-v` | Verbose status and troubleshooting output |

### Choose the data sources

`-include` asks only the data sources you name. What works on their answers
still runs: names are looked up in DNS, and an active run probes and reads the
target's hosts. `-exclude` leaves out what you name, whether it's a data source
or another plugin. Names come from `amass enum -list-sources`, and a misspelled
one stops the command.

```bash
amass enum -d owasp.org -include crt.sh,HackerTarget
amass enum -d owasp.org -exclude Shodan
```

Registries such as `RDAP` and `BGP.Tools` are data sources too. Name them to
learn whose networks the addresses are in.

### When a data source doesn't answer

Free data sources are often overloaded. When one that knows host names fails,
Amass asks it again after 30 seconds, 2 minutes and 5 minutes. A source that still
gives no answer is named at the end of the run, since names it knows may be
missing:

```text
These data sources gave no answer, so names may be missing: crt.sh. The next run asks again.
```

AI assistants see the same list as `unanswered_sources` in `enumeration_status`.
Sources that need a key are asked only when you
[store one](../configuration/data_sources.md), and add many names the free ones
don't have.

## :material-history: Recording the run

Each enumeration is recorded as a
[collection run](../asset_db/collection_runs.md):
its scope, mode and session, marked finished when all of its work completed
and stopped otherwise. The [changes lens](lenses.md#changes) uses runs to
report what a later enumeration no longer found.

## Examples

```bash
# Passive discovery of a domain
amass enum -d example.com

# Active, including the organization's own network and ASN, with brute forcing
amass enum -active -brute -d example.com -cidr 192.0.2.0/24 -asn 64496

# Probe only the web ports (to hold strictly to the given scope, use the
# strict expansion policy, policy-strict.yaml, in your config.yaml)
amass enum -active -p 80,443,8080,8443 -d example.com
```
