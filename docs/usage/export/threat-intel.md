# Threat intelligence: STIX and MISP

What was found, as a STIX bundle for a threat intelligence platform or a
TAXII server, or as a MISP event.

## A STIX bundle, for a threat intelligence platform

```bash
amass export stix -org "Example Corp" -o example-corp.json
amass export stix -d example.com -include assets -tlp green
```

`stix` writes the subject's assets and what was found about them as one
[STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/stix-v2.1.html) bundle,
the form threat intelligence platforms import.

| Amass | In the bundle |
|---|---|
| Host names, registered domains | `domain-name` |
| Addresses and networks | `ipv4-addr`, `ipv6-addr` |
| AS numbers | `autonomous-system` |
| Web addresses | `url` |
| Certificates, by serial number | `x509-certificate` |
| Software | `software` |
| Cloud accounts and tenants, by ID | `user-account` |
| Services and storage buckets | `infrastructure` |
| Organizations | `identity` |
| A known vulnerability | `vulnerability` |
| Every finding | `note`, about the asset it names |
| ATT&CK techniques of an attack step | `attack-pattern` |

The objects are related as Amass relates the assets:

| Relationship | Meaning |
|---|---|
| name `resolves-to` address | Where a name points |
| address or network `belongs-to` AS | The AS that announces it |
| service `consists-of` host | The name or address it listens on |
| service `consists-of` software | What a vulnerable service runs |
| software or service `has` vulnerability | A known vulnerability |
| technique `targets` vulnerability | How an attacker would use it |
| asset `related-to` organization | Who the asset is attributed to |

One `report`, named for the subject, gathers every object. Each object is
made by an `identity` named OWASP Amass.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject the bundle is about |
| `-include all`, `assets` or `findings` | What the bundle holds; `all` when not given |
| `-tlp <mark>` | The sharing mark: `white` (or `clear`), `green`, `amber`, `amber+strict`, `red` or `none` |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-to taxii` | Add the objects to a TAXII server's collection (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

What to know before you import one:

- **The sharing mark.** Every object carries a
  [Traffic Light Protocol](https://www.first.org/tlp/) mark, which a platform
  uses to decide who may see it. It is `TLP:AMBER` unless `-tlp` names
  another, because a bundle says where an organization is weak. `-tlp none`
  leaves the bundle unmarked. `clear` is written as `TLP:WHITE`, the mark the
  STIX standard defines for it. `amber+strict`, which keeps a bundle inside
  the recipient's own organization, is a mark of the newer Traffic Light
  Protocol: it is written as OASIS publishes it for STIX, and a platform
  that has not caught up may not read it.
- **No people.** Only organizations become identities. A person, a contact,
  a phone number or a street address is never written, and a finding about
  one is a note about the subject that does not name it.
- **The same thing is the same object.** An object's ID is derived from
  what it names, so a second export updates what a platform holds and does
  not add a copy. An address or a domain has the ID every STIX producer
  derives for it, so it joins what the platform already knows of it.
- **What a name points at.** An address a name resolves to that the
  subject does not hold (a provider's) is in the bundle with its AS, and
  is not attributed to the subject.
- **A partial bundle looks whole.** When a limit stops a lens early, the
  command says so on standard error.

A certificate is written by its serial number alone, and software by its
name as Amass stores it. A finding's severity, the attack step that uses
it and its fix are in the note's text.

### Add the bundle to a TAXII server

`-to taxii` adds the bundle's objects to a collection of a
[TAXII 2.1](https://docs.oasis-open.org/cti/taxii/v2.1/taxii-v2.1.html)
server, which is how many threat intelligence platforms take STIX without
a file.
Say where the server is in the
[configuration file](../../configuration/index.md):

```yaml
options:
  export:
    taxii:
      url: "https://taxii.example.com/taxii2/root/"
      collection: "00000000-0000-0000-0000-000000000000"
```

`url` is the server's API root and `collection` the ID of the collection
the objects go into. Store a token, or a user name and a password:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export TAXII apikey
```

A token is sent as a bearer token. Without one, `TAXII username` and
`TAXII password` are sent as HTTP Basic credentials. The address must be
`https`.

```bash
amass export stix -org "Example Corp" -to taxii
```

The objects are sent in as many requests as the server's size limit asks
for. What is printed is what the server said became of them: how many it
stored, how many it still has pending and how many it refused, with the
reason for the first few refusals. It only adds objects: it reads none back
and deletes none. Add `-o <file>` to keep a copy of what was sent.

### Push the bundle into OpenCTI

`-to opencti` gives the bundle to an
[OpenCTI](https://github.com/OpenCTI-Platform/opencti) platform the way
its own connectors do: Amass registers as an external
import connector named OWASP Amass, then pushes the objects to the
platform's queue, a thousand at a time, and OpenCTI's workers ingest them.
Say where the platform is:

```yaml
options:
  export:
    opencti:
      url: "https://opencti.example.com"
```

Store the API token of a user allowed to use connectors, such as one with
the Connector role:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export OpenCTI apikey
```

```bash
amass export stix -org "Example Corp" -to opencti
```

Every object's ID is the same from one run to the next, so running it
again updates what OpenCTI holds rather than adding it twice. The objects
are ingested after the command returns, so it prints them as pending;
follow them in OpenCTI under the OWASP Amass connector. Amass registers
with one ID shared by every Amass; name another in `connector_id` to tell
several apart. It only adds: it reads nothing back and deletes nothing.

## A MISP event, for threat intelligence sharing

```bash
amass export misp -org "Example Corp" -o event.json
amass export misp -org "Example Corp" -to misp
```

`misp` writes the subject's assets and findings as one
[MISP](https://www.misp-project.org/) event. What it carries is the
organization's own attack surface, not indicators of compromise, so no
attribute is ever marked for detection (`to_ids` is off on every one) and
Amass never publishes the event.

| Asset | MISP attribute |
|---|---|
| A name | `hostname` |
| A domain | `domain` |
| An address or a network | `ip-dst` |
| An autonomous system | `AS` |
| A web address | `url` |
| Software, a certificate, a bucket | `text` |

A service is a `hostname|port` attribute, or an `ip-dst|port` one when its
host is an address. A finding is a `text` attribute, and a vulnerability it
rests on a `vulnerability` attribute with its CVE. People, accounts and
organizations are not written. `-include assets` or `-include findings`
writes one part alone, and `-tlp` tags the event `tlp:amber` unless you name
another mark (`none` for no tag).

### Put the event into MISP

Say where MISP is, and who the event reaches:

```yaml
options:
  export:
    misp:
      url: "https://misp.example.com"
      distribution: "0"
```

| `distribution` | Who the event reaches |
|---|---|
| `0` | Your organisation only (when not set) |
| `1` | This community |
| `2` | Connected communities |
| `3` | All communities |
| `4` | The sharing group whose ID `sharing_group` gives |

Store the API key of a user allowed to add and edit events:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export MISP apikey
```

The first run creates the subject's event and every run after updates
it: the event and each attribute keep the same ID, so what is new is
added and what MISP holds is kept. Nothing is removed. The command prints
the event's ID and how many attributes it carries; publish it from MISP
when you choose to share it. Add `-o <file>` to keep a copy of what was
sent.

See [Exports](../export.md) for the other systems Amass works with.
