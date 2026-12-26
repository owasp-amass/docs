# :material-eye-outline: Lenses

A **lens** is a read-only view of the [Asset Database](../asset_db/index.md).
`amass lens` answers a question about what a domain or organization controls
directly from the stored evidence, with no language model involved. Lenses
compute their answer each time and never write a conclusion back, so an
answer changes as the evidence does and nothing is left behind to clean up.

```bash
amass lens report -d example.com
amass lens network -org "Example Corp"
```

Every lens below links to its own page with worked examples (from a real
enumeration of `owasp.org`) and notes on reading the output. Most lenses start
from a domain (`-d`) or an organization (`-org`). Lenses only read. The scans
that find records to fix and write **proposals** are a separate subcommand,
[`amass db`](db.md), reviewed with [`amass review`](review.md).

## :material-flag: Choosing a subject

| Flag | Meaning |
| :--- | :--- |
| `-d <domain>` | The enumerated domain the lens starts from |
| `-org <name>` | The organization the lens starts from |
| `-with <domain>` / `-with-org <name>` | Second subject, for `compare` |
| `-since <when>` | Date, RFC 3339 time or age (`7d`); for `changes` |

An `-org` name is matched exactly; if it is misspelled or partial, or several
organizations share it, the lens lists the closest stored names so you can pick
the one you meant instead of failing.

## :material-cog-outline: Common options

| Flag | Meaning |
| :--- | :--- |
| `-format text\|json` | Output format (default `text`) |
| `-config <file>` / `-dir <path>` | Configuration file and data directory |
| `-max-assets <n>` | Optional limit on the controlled assets a lens follows |
| `-max-reads <n>` | Optional limit on the database reads of one lens run |
| `-holder-steps <n>` | How many assets the search for who holds an asset visits before giving up (default 100) |
| `-holder-depth <n>` | How many levels the search for who holds the subject climbs (default 8) |
| `-read-stats` | Report what the run read and how long it took |
| `-vuln-data <file>` | Data file the `vulns` lens reads |

A lens reads the whole footprint, so a result is complete unless the run
ran out of time (`-timeout`) or reached a limit you set; then
it says it is partial and why.

Text output prints stored text such as page titles and banners, which the
observed systems wrote. Control characters in it, such as the escape
sequences a terminal would act on, are left out; JSON output keeps them,
escaped.

## :material-view-dashboard: Posture lenses

These read what a subject controls and report on its security posture.

### [report](lenses/report.md)

```bash
amass lens report -d example.com
```

The attack surface report: the key findings first, then a section from each
posture lens below. Start here.

### [subdomains](lenses/subdomains.md)

```bash
amass lens subdomains -d example.com
```

The names a domain or organization controls, in order, each with its stored
IP addresses (a CNAME is followed to the addresses at the end of its chain),
and a summary of how many names fall into each autonomous system and
netblock. This replaces the former `subs` command: the name list, the names
with their addresses, and the per-AS/per-netblock counts are all here.

### [family](lenses/family.md)

The organizations behind an enumerated domain — its registrant, the
organizations named on its certificates, and the networks and other
registered domains that serve it — and how they relate (same institution,
parent, affiliate or vendor). A matching name alone is never treated as
strong: organizations in different jurisdictions often share a name.

### [vendors](lenses/vendors.md) / [group-vendors](lenses/group-vendors.md)

`vendors` lists the outside parties a domain and its organization's assets
depend on (DNS, hosting, certificates, mail, and more). `group-vendors`
does the same across a whole corporate group and shows which organization in
the group uses each vendor.

### [group](lenses/org-group.md)

The corporate group around an organization: its ultimate parent and every
subsidiary and unit, as an indented tree with each one's jurisdiction and
registration number. The links are stored control relationships (such as
GLEIF parent/child records), never inferred from a shared name.

### [related](lenses/related.md) / [related-nets](lenses/related-nets.md)

The other domains, and the networks, that evidence ties to an organization, each
with its confidence and whether a run would add it by itself.

### [affiliation](lenses/affiliation.md)

Organizations the subject is affiliated with — tied by a shared phone, person,
funder or address — each with the signals behind the link and a confidence.
A shared name alone is never enough.

### [accounts](lenses/accounts.md)

The platform accounts the subject has (code hosts, social media and the like),
computed from the profile URLs stored for it.

### [funding](lenses/funding.md)

The funding a domain's or organization's company has received, from stored
`FundsTransfer` records: each round or award with its amount, date and the
investor or agency behind it, and a total when the rounds share a currency.
Funding comes from keyless public sources — US federal awards and grants
(USAspending, NSF, NIH, SBIR), US nonprofit and securities filings
(ProPublica, SEC EDGAR) and public procurement in Europe (TED) and beyond
(Open Contracting / OCDS). See [Funding and procurement data](../ai/funding.md).

### [group-funding](lenses/group-funding.md)

The funding above rolled up across a whole corporate group — the organization
and every parent, subsidiary and unit — merged, noting which group organization
received each round, with a group total. One institution's funding is often
split across records that different funders name differently (a university
system and one of its campuses, say); this shows the whole picture when those
records are linked in the group.

### [mergers](lenses/mergers.md)

Signs that the organization may be buying a company, or being bought: its
merger filings with the SEC, its business aircraft, and the airports they newly
land at. Each is something for a person to look into. The aircraft and the
airports come from two sources that are off until you turn them on.

### [services](lenses/services.md)

The services stored for what the subject controls: where each listens, its
type, the software its response headers and banners name (`nginx 1.24.0`,
`OpenSSH 9.6p1`), the certificates it presented, and recognized web
applications, and the software the crawled pages name. It flags services on
unusual ports and weak or expiring certificates. Software is identified from
stored evidence when asked, never written down, since a banner can be hidden or
faked.

### [web](lenses/web.md)

The subject's web presence: its website URLs and endpoints, the host and
address each one reaches, the web applications recognized on them, and the
other organizations' domains its crawled pages load scripts from, and the
components its status pages report.

### [network](lenses/network.md)

The netblocks and autonomous systems registered to the subject, where its
names are hosted (its own space or a provider's), address space none of its
names use (worth checking for forgotten assets), and other domains found in
its space. When the database supports range lookups, an address with no
stored netblock is placed in the netblock that contains it.

### [cloud](lenses/cloud.md)

The public cloud and CDN providers hosting the subject's names — by provider,
region and service — from the providers' own published IP ranges.

### [dangling](lenses/dangling.md)

DNS records that may point at something the subject no longer holds, most severe
first: confirmed takeovers, claimable aliases (the classic subdomain takeover),
expired or expiring alias targets and name servers, unresolved aliases, alias
loops, and stale addresses. Each is a lead to confirm with a live lookup.

### [changes](lenses/changes.md) { #changes }

```bash
amass lens changes -d example.com -since 2026-11-01
amass lens changes -org "Example Corp" -since 7d
```

What was first stored since a time, and what later enumerations stopped
seeing, by asset type and relationship purpose. When the database records
[collection runs](../asset_db/collection_runs.md), it compares against the
latest finished run that covered the subject and reports what that run did
not see — firmer than comparing timestamps, because the run is known to have
looked. Without `-since`, the window is the last 30 days.

### [certs](lenses/certificates.md)

The subject's TLS certificates — expired, expiring, weak, self-issued or
overlong ones, and wildcards — and the certificate authorities it relies on.

### [domains](lenses/domains.md)

The subject's registered domains: registrar, expiry, transfer lock, DNSSEC
status and DNS providers.

### [email](lenses/email.md)

The subject's mail providers and its SPF, DMARC and DKIM records, and which
of its domains can be spoofed because the records are missing or weak.

### [contacts](lenses/contacts.md)

The subject's contact details — phone numbers, email addresses, contact people
and postal addresses — from its stored contact records.

### [address](lenses/address.md)

What is at a street address: its place on the map, the organizations listed
at it and which data sources listed each, and their identifiers and websites.
It starts from an address (`-address`), not a domain or an organization.

### [paths](lenses/paths.md)

How one asset leads to another through the relations stored, such as from a
domain to an address. It can start from any asset (`-from`).

### [apps](lenses/apps.md)

The subject's mobile apps: the Apple and Android apps its sites declare, and
the apps a store lists it as making, with each app's name, maker and latest
release.

### [ids](lenses/identifiers.md)

The registered identifiers attached to what the subject controls — LEI, tax,
company and registry numbers and handles — grouped by type.

### [exposure](lenses/exposure.md)

What the subject exposes that deserves attention: remote access, databases,
file sharing, management interfaces and login pages, including the crawled
pages with a password form.

### [headers](lenses/headers.md)

The HTTP security headers of the subject's web services — HSTS, CSP,
clickjacking and MIME-sniffing protection, and cookie flags — and which are
missing or weak, with the crawled pages' cookies and sign-in pages.

### [documents](lenses/documents.md)

The documents a subject publishes, and the authors, software, user accounts and
contacts they give away.

### [disclosure](lenses/disclosure.md)

How the subject invites vulnerability reports: its `security.txt` contacts,
policy and encryption links, and any of those files that have expired.

### [concentration](lenses/concentration.md)

How much the subject relies on single providers for DNS, registration,
certificates, hosting and mail — where one provider's trouble would matter
most.

### [coverage](lenses/coverage.md)

How complete the stored data is for the subject, and what collection would
fill each gap. Useful for deciding what to enumerate next.

### [geography](lenses/geography.md)

The countries of the subject's stored addresses and of the parties hosting
its names. For an organization it also reports an inferred country — Amass's
best determination from the evidence it has (legal jurisdiction, a registration
or contact address, a registrant phone).

### [compare](lenses/compare.md)

```bash
amass lens compare -d a.com -with b.com
amass lens compare -org "A Corp" -with-org "B Corp"
```

What two domains or organizations share: common assets and common outside
parties.

### [vulns](lenses/vulnerable.md)

```bash
amass vuln-update                      # fetch/refresh the data first
amass lens vulns -d example.com
```

Checks the software versions the `services` lens identifies, crawled pages'
included, against NVD's CVE
data and lists those with CVEs, known-exploited ones first (CISA KEV), with
each CVE's score and link. A product without a version, or a version the
data does not yet cover, is listed as not checked. See
[`vuln-update`](vuln-update.md).

### [lookalikes](lenses/lookalikes.md)

Domains that resemble the subject's and could be used to impersonate it,
with those whose homepage copies the subject's site marked as likely clones.

### [attack](lenses/attack-paths.md)

```bash
amass lens attack -d example.com
```

What an attacker could do with what the other lenses found, step by step:
paths from a way in to an outcome, most likely first, each step with its
MITRE ATT&CK techniques and the fix that breaks it, then the fixes that break
the most paths. A plan only: nothing is tested or contacted.

## :material-broom: Database hygiene

The scans that find records to fix — duplicate organizations, contradicted
identities, and organizations that are really people — are **not** lenses:
they walk the whole database and write proposals rather than viewing one
subject. They live under their own subcommand, [`amass db`](db.md).

## :material-brain: Asking in plain language

Every lens is also reachable through [`amass ai`](../ai/index.md), which uses
a language model to turn a plain-language question into the right lens and to
summarize the answer with its evidence. The lenses themselves never need a
model.
