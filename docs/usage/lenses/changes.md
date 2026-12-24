# :material-history: changes

What changed recently in what a domain or organization controls: records first
stored in a recent window, and records that later enumerations stopped seeing.
Part of [`amass lens`](../lenses.md).

```bash
amass lens changes -d owasp.org -since 2026-10-18
amass lens changes -org "Example Corp" -since 7d
```

## What you get

Three parts: the assets and relations that are **new**, first stored since the
window began; those **not seen again** by the latest enumeration; and the
crawled pages that answer differently now. With no
`-since`, the window is the last 30 days. When the database records
[collection runs](../../asset_db/collection_runs.md), "not seen again" is judged
against the latest finished run that covered the subject — firmer than
comparing timestamps.

An enumeration's page in the [web interface](../viz.md) shows the same for that
one enumeration, with every asset a link to the graph.

## Example

Run against `owasp.org` just after its first enumeration, everything is new:

```text
What changed in owasp.org since 2026-10-18, with all that belongs to open web
application security project. Assets compared: 1551.

New assets, by type:
  URL: 1338        Service: 134       FQDN: 64
  TLSCertificate: 13   DomainRecord: 1   Organization: 1

New relations, by what they are for:
  web: 1340    dns: 214    certificate: 202
  network: 154    hierarchy: 63    identity: 2
  contact: 1    registration: 1
```

## Reading it

- **Group by type and purpose** tells you *what kind* of thing changed — a jump
  in `FQDN` means new names; a jump in `certificate` relations means new or
  rotated certificates.
- **"Not seen again"** doesn't prove that an asset was removed — confirm before
  acting. On a first enumeration (like this one) everything is new.
- **Crawled pages that answer differently now** are listed when the crawler read
  the subject's sites in more than one run: the date the new answer was first
  stored, a status change (`200 -> 301`), the security headers the page lost or
  gained (HSTS, CSP, clickjacking and MIME-sniffing protection, cookie flags)
  and the server software its headers name before and after. A site that dropped
  its CSP on the 28th shows up here.
- Run the same target over time into a persistent database to make this lens a
  monitoring tool: schedule re-enumerations and read `changes` between them.

## See also

- [`coverage`](coverage.md) · [Collection runs](../../asset_db/collection_runs.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
