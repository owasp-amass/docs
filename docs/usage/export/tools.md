# Testing tools

What other tools are aimed with: target lists, a scan file, a Burp scope,
a ZAP context, wordlists, an ATT&CK Navigator layer and a BloodHound graph.

## Target lists, for other tools

```bash
amass export targets -d example.com > names.txt
amass export targets -d example.com -include addresses,networks -o hosts.txt
amass export targets -org "Example Corporation" -include services -since 7d
```

`amass export targets` writes what the subject holds as plain text, one
target to a line, so that a scanner, a web testing tool or a script reads
it as it is. It writes names unless `-include` asks for something else:

| `-include`  | A line                          | What is listed                |
|-------------|---------------------------------|-------------------------------|
| `names`     | `www.example.com`               | The subject's host names      |
| `addresses` | `192.0.2.10`                    | Its addresses, see below      |
| `networks`  | `192.0.2.0/24`                  | Its networks                  |
| `urls`      | `https://www.example.com/login` | Its web addresses             |
| `services`  | `www.example.com:443`           | Its TCP services, `host:port` |

Several kinds are separated by commas and written in the order you name
them, each sorted. A list never holds a person, a mail address or an
account.

- **Addresses include a provider's.** A name often points at an address
  the subject does not hold: a content delivery network's, a cloud
  provider's, a shared host's. Those are listed with the subject's own.
  `-held-only` leaves them out, so that the list holds only addresses the
  subject holds.
- **Services are recent ones.** A service is listed when it was last seen
  in the past 30 days. `-since` changes that (`7d`, `72h`, a date), and
  `-since all` lists every service stored. A service that is not TCP is
  left out. A line says the port was open when Amass last saw it, not
  that it is open now.
- **What was written is said apart.** How many targets of each kind were
  written, and how many were left out and why, go to standard error, so
  that the list holds targets and nothing else.
- **`-o` writes a file only you can read.** A target list says where an
  organization can be reached.

The command only reads the Asset Database and writes a list. It scans
nothing and connects to nothing.

!!! warning "A list is not permission"
    Amass cannot know what you are allowed to test. Before you aim a tool
    with a list, hold the list to what you were given permission for,
    with a scope file.

### The engagement's scope file

A scope file says what a test may touch, what it may not, and between
which dates. With `-scope`, a list holds only what the file allows:

```bash
amass export targets -d example.com -scope scope.yaml -include addresses
```

```yaml
name: Q1 external test
from: 2026-12-01
until: 2026-12-19
in:
  - example.com
  - "*.example.com"
  - 192.0.2.0/24
  - AS64496
out:
  - dev.example.com
  - 192.0.2.128/25
```

Every key is optional, though a file that says nothing is refused. An
entry of `in` or `out` is one of these:

| Entry                   | What it covers                                          |
|-------------------------|---------------------------------------------------------|
| `example.com`           | That one name, and no name under it                     |
| `*.example.com`         | Every name under it, and not `example.com` itself       |
| `192.0.2.10`            | One address, IPv4 or IPv6                               |
| `192.0.2.10-192.0.2.20` | The addresses from the first to the last, both included |
| `192.0.2.0/24`          | A network                                               |
| `AS64496`               | The addresses and networks that system announces        |

- **Out always wins.** A name an `out` entry names is left out, and so is
  a name that points at an address an `out` entry covers, whatever `in`
  says. A network is left out when any part of it is out.
- **In is exact.** When the file has `in` entries, a name is listed only
  when one names it, and an address only when one covers it. A name that
  is in does not bring the addresses it points at: a provider's address
  is listed only when the file covers it, by address, network or
  autonomous system.
- **No `in` entries means everything else.** A file with only `out`
  entries lists everything they do not cover.
- **A web address and a service follow their host.** Each is listed when
  its host name or address is.
- **The dates are enforced.** `from` and `until` are dates, read as whole
  days of the local time zone, or RFC 3339 times. Before `from` or after
  `until`, the command writes nothing and says which date stopped it.
- **A mistake is refused.** A key the file does not have, such as a
  misspelled `out`, stops the command: it is never read as no list.

With a scope, the summary on standard error names the engagement and
counts what was left out:

```text
Targets for example.com: addresses 12
Held to the scope of Q1 external test
Left out: 3 out of scope, 9 not in the scope file
```

To hold every run to one file without naming it each time, name it in the
configuration; `-scope` then names another file for one run:

```yaml
options:
  export:
    scope: "scope.yaml"
```

A path that is not absolute is beside the configuration file. This is not
the configuration's `scope` section, which says what an enumeration may
investigate. Only `amass export targets`, `nmap`, `burp`, `zap`,
`navigator` and `bloodhound` read the scope file; the other exports are
not changed by it.

### Nmap XML, for the tools that import it

```bash
amass export nmap -d example.com -o example.xml
amass export nmap -d example.com -scope scope.yaml -held-only -since 7d
```

Tools that keep a test's hosts and services, and many reporting tools,
import Nmap's XML output. `amass export nmap` writes the subject's TCP
services in that format: each address as a host, the names that point at
it, and its open ports with the kind of service and the software
identified, when Amass knows them.

- **Nothing is scanned.** A port is written as open because it was open
  when Amass last saw it, in the past 30 days unless `-since` says
  otherwise. Scan again before you rely on it.
- **A service is listed under an address.** The format has no host
  without one. A service seen through a name is listed under each
  address the name points at, since which of them answered is not
  stored. A service on a name with no known address is left out and
  counted.
- **A provider's addresses are included.** A name that points at a
  content delivery network puts that network's address in the file.
  `-held-only` keeps only the addresses the subject holds, and a scope file
  keeps only those it covers.
- **The file says who wrote it.** The format allows no scanner to be
  named but `nmap`. A comment in the file's first lines, its `args` and
  its summary say that Amass wrote it and that nothing was scanned.

A sample of what the command writes validates against Nmap's own
definition of the format. A tool that reads the file shows its hosts as
coming from an Nmap run.

### A Burp scope and a ZAP context

```bash
amass export burp -d example.com -scope scope.yaml -o burp-scope.json
amass export zap -d example.com -scope scope.yaml -o example.context
```

`amass export burp` writes the subject's names as the target scope of a
Burp Suite project, a settings file to load from Burp's settings.
`amass export zap` writes them as a ZAP context file to import.

- **One rule for each name.** A rule matches that host and no other, on
  any protocol, port and path. A name Amass does not hold is not in
  scope: a subdomain you meet while browsing stays out until you export
  again.
- **`-include names,addresses` adds addresses.** Each is a rule of its
  own. `-held-only` leaves out a provider's.
- **The scope file's `out` entries are exclude rules.** A name, every
  name under one and an address are written for both tools, and an IPv4
  network for Burp. A tool has no rule for the rest, such as an
  autonomous system; the command says how many. What they put out is
  not included either way, since only allowed names are written.
- **Loading changes only the scope.** The Burp file holds a project's
  target scope and nothing else, with advanced scope control on. The
  ZAP context is named `OWASP Amass:` and the subject; ZAP refuses a
  second context of the same name, so remove the old one first.

These two files follow what each tool saves itself. They have not been
loaded into Burp or ZAP by the Amass project's tests, so check the scope
a tool shows after loading one.

### Wordlists, for the tools that guess

```bash
amass export wordlist -d example.com -o labels.txt
amass export wordlist -d example.com -include paths -o paths.txt
```

`amass export wordlist` writes the words a subject already uses, a word
to a line, the most used first. Give them to a tool that guesses names
or pages, alone or with a general wordlist of your own.

| `-include` | The words                                      | For        |
|------------|------------------------------------------------|------------|
| `labels`   | The labels of its names before its domains: `vpn`, `dev`, `portal` | Guessing more names |
| `paths`    | The segments of the paths of its web addresses: `admin`, `api`, `v2` | Guessing more pages |

- **Labels are the default.** `-include labels,paths` writes both, the
  labels first.
- **Only the subject's own words are written.** Nothing is added or
  combined: a word appears once, however often it is used.
- **What is not a word is left out:** a number alone, a long run of
  hexadecimal digits such as an ID, a word with a space, and a word
  longer than 64 characters.
- **No word that may name a person is written.** A segment after
  `/users/`, `/people/`, `/author/`, `/profile/`, `/team/` and the like,
  or one that begins with `~` or holds an `@`, is left out and counted.
- **A scope applies.** With `-scope`, a name or a web address the scope
  does not allow gives no words.

## An ATT&CK Navigator layer

```bash
amass export navigator -d example.com -o example-layer.json
amass export navigator -org "Example Corporation" -scope scope.yaml
```

Every finding carries the MITRE ATT&CK techniques of the attack step that
uses it. `amass export navigator` writes them as a layer for the
[ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/): open
the Navigator, choose to open an existing layer, and upload the file.

- **A technique is there because of a finding.** The layer holds the
  techniques that what Amass found opens up, and no others. Nothing was
  attacked: it shows what an attacker could do, not what one did.
- **The score is the most severe finding.** 4 is high, 3 medium, 2 low
  and 1 info, and the colours run from yellow to red. The legend says
  so.
- **The comment says why.** Each kind of finding has a line with its
  severity and how many assets it is about, the first ten named. People
  are counted and never named.
- **Entries name no tactic.** The Navigator shows each technique under
  every tactic it belongs to in the version of ATT&CK it has loaded.
  ATT&CK renames tactics and moves techniques between versions, and an
  entry under a tactic its technique has left would not be shown.
- **A retired technique is not shown.** If ATT&CK has withdrawn a
  technique since Amass's rules were written, the Navigator leaves its
  entry out.
- **A scope applies to findings.** With `-scope`, a finding about a host
  the scope does not allow is left out and counted. A finding about no
  host, such as a count of people, is kept.

The layer is written in layer format 4.5 for the enterprise matrix.

## A BloodHound graph

```bash
amass export bloodhound -d example.com -o example-graph.json
amass export bloodhound -d example.com -include assets -scope scope.yaml
```

BloodHound ingests graphs from sources other than Active Directory.
`amass export bloodhound` writes the subject's outside as one: upload the
file where you upload collected data.

| Node                     | What it is                                  |
|--------------------------|---------------------------------------------|
| `Amass_Subject`          | The domain or organization asked about      |
| `Amass_Name`             | A host name; `held` says whether it is its own |
| `Amass_Address`          | An address; `held` says whether it is its own |
| `Amass_Network`          | A network the subject holds                 |
| `Amass_AutonomousSystem` | The system that announces a network or an address |
| `Amass_Service`          | A TCP service, as `host:port`               |
| `Amass_Finding`          | Something found, with its severity and fix  |

| Edge                | From, to                                         |
|---------------------|--------------------------------------------------|
| `Amass_Holds`       | The subject, to what it holds                    |
| `Amass_ResolvesTo`  | A name, to an address it points at               |
| `Amass_InNetwork`   | An address, to the subject's network it is in    |
| `Amass_AnnouncedBy` | A network or an address, to its autonomous system |
| `Amass_Exposes`     | A name or an address, to a service on it         |
| `Amass_Affects`     | A finding, to the service, host or subject it is about |
| `Amass_HasFinding`  | The service, host or subject, to its finding     |

- **Paths need the extension definition.** Without it, BloodHound shows
  the nodes and answers Cypher queries about them, such as
  `MATCH p=(:Amass_Finding)-[:Amass_Affects]->() RETURN p`, but does not
  find paths through them. See below.
- **Every node carries the kind `Amass`.** BloodHound registers it as the
  source of the data, so `MATCH (n:Amass) RETURN n` finds everything this
  export gave it, and BloodHound's database management can remove it.
- **`-include` narrows it.** `assets` leaves the findings out;
  `findings` holds the findings and only the assets they are about. With
  neither, the graph holds both.
- **A provider's address is in the graph, marked.** An address a name
  points at that the subject does not hold has `held` set to false and
  no `Amass_Holds` edge. `-held-only` leaves such addresses out, and a finding
  about one is then on the subject.
- **A finding can bring another party's name.** A finding about a name
  the subject does not hold, such as a look-alike domain, puts that name
  in the graph with `held` set to false and no `Amass_Holds` edge. To
  see only the subject's own, ask for `held` true:
  `MATCH (n:Amass_Name) WHERE n.held = true RETURN n`.
- **Services are recent ones**, as in a target list: seen in the past 30
  days unless `-since` says otherwise.
- **A scope applies to nodes and findings.** With `-scope`, a name, an
  address, a network or a service the scope does not allow is no node,
  and a finding about one is left out.
- **Node IDs are hashes.** BloodHound allows no colon in an ID, and an
  address or a service has them. The same asset has the same ID in
  every export.
- **No person is a node.** Findings about people carry a count.

A sample of what the command writes validates against the schemas in
BloodHound's own source. It has not been uploaded to a BloodHound by the
Amass project's tests, so look at what arrives after your first upload.

### Find paths: the extension definition

```bash
amass export bloodhound -definition -o amass-extension.json
```

BloodHound finds paths through a graph once an extension definition for
it is installed. `-definition` writes Amass's; it is the same for every
subject, so it takes no `-d` or `-org` and reads no database. An
administrator installs it once, on BloodHound's OpenGraph Management
page, before or after the graphs are uploaded. A BloodHound that manages
extensions is needed: BloodHound Community Edition 9 or later.

- **A path follows four edges:** `Amass_Holds`, `Amass_ResolvesTo`,
  `Amass_Exposes` and `Amass_HasFinding`. So a path runs from the
  subject to a name, to an address, to a service on it, and to a finding
  there. `Amass_InNetwork`, `Amass_AnnouncedBy` and `Amass_Affects` say
  where something is or what a finding is about, and a path does not
  follow them.
- **Each kind of node has a panel** showing its severity and fix, or
  whether the subject holds it and when Amass last saw it.
- **It adds saved queries** under OWASP Amass: high-severity findings,
  the paths from the subject to them, known exploited vulnerabilities,
  exposed services, and the names and addresses the subject does not
  hold.
- **`Amass_HasFinding` is written into the graph file only.** Nothing is
  added to the Asset Database.

See [Exports](../export.md) for the other systems Amass works with.
