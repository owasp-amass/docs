# :material-star-four-points: What's new in v6

Amass v5 collected. **Amass v6 also tells you what it found means**: who is
behind an asset, what is exposed, what changed and what to look at first. Coming
from v5? [Upgrading from v5](upgrading.md) lists what to do.

## Read the results, not the database

`amass lens` answers one question at a time, and `amass lens report` puts the
answers together, most important first.

```bash
amass lens report -d example.com
```

There are 36 [lenses](usage/lenses.md): remote access and login pages left open,
software with known vulnerabilities, records that could be taken over,
certificates about to expire, mail that can be spoofed, vendors, look-alike
domains, and more. [`attack`](usage/lenses/attack-paths.md) chains the findings
into what an attacker could do, with the fix that breaks each path.

## Work in your browser

`amass viz` opens the [web interface](usage/viz.md). Its Dashboard shows a
target at a glance: what has been covered and what is missing, where its names
are hosted, and its problems by severity. From there you can plan and start an
enumeration, watch it run, decide what waits for review, read every report,
download exports and build a configuration file.

The graph explorer draws the data in 2D or 3D. Click an asset to see its
details, the organization behind it and the sources that reported it, and
double-click to follow it further.

![The graph explorer in 3D: owasp.org in the middle, its host names around it, and the networks that host them, colored by provider](assets/explorer.jpg)

## Finds much more

There are 130 collectors and data sources, up from 37, most of them without a
key. New in v6:

- **Web sites**: a [crawler](usage/websites.md), and optionally
  [the CROWler](usage/crowler.md), which reads pages in a real browser
- **Documents**: the authors, accounts and host names that
  [published files](usage/lenses/documents.md) give away
- **Software**: what runs on each service and page, checked against known
  vulnerabilities
- **Organizations**: subsidiaries, funding, registry numbers and street addresses
- **Cloud storage, packages, mobile apps and code hosts**
- **Exposed keys**: stored encrypted, and never used or tested

## Knows what belongs to the organization

Starting from one domain, Amass can add the organization's other domains and
networks to a run. [How the scope grows](usage/scope.md) says what counts as
evidence and who has to say it. It adds only what an authority, or both sides,
confirm. The rest waits for your [review](usage/review.md), and you can undo
anything it added.

When two organizations seem related, Amass asks
[how](usage/review.md#how-two-organizations-relate): the same one, a part, a
subsidiary or an affiliate.

## Works with your AI assistant

Connect Claude, Cursor, VS Code or [another assistant](docker/assistants.md), and
ask it about the data, have it draw the graph, or have it start an enumeration you
approve. Answers carry numbered evidence that can be checked.

AI is optional. Collection, the lenses, reviews and exports need no language
model, and a model on your own computer works too.

## Fits the tools you have

[`amass export`](usage/export.md) writes findings for SIEMs, ticket systems,
SARIF, STIX, MISP, OpenCTI, BloodHound, Burp, ZAP and more.
[`amass reconcile`](usage/export/inventory.md#reconcile-with-your-inventory)
compares what was found with your inventory, your CMDB or a cloud account.

## Easier to run

- [Docker Compose](docker/index.md) starts everything with one command, and makes
  its own passwords.
- [Several engines](engine/index.md#several-engines-on-one-database) can share
  one database, and the work.
- Data source keys are [kept encrypted](configuration/data_sources.md) in the
  database, never in a file.
- `amass completion install` completes commands and flags with Tab.

## The Open Asset Model reaches v1.0.0

The [model](open_asset_model/index.md) behind the data is now stable: its names
won't change within a major version. Each relationship also says
[what it means](open_asset_model/relations/index.md#what-a-relation-says-about-control)
for who controls an asset.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
