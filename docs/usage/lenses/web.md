# :material-web: web

The web presence of a domain or organization: its website URLs and endpoints,
the host each reaches, and the web applications recognized on them. Part of
[`amass lens`](../lenses.md).

```bash
amass lens web -d owasp.org
amass lens web -org "Example Corp"
```

## What you get

The URLs stored for the subject, its largest websites by the pages stored, the
URLs split into endpoints on its domains and off-domain URLs (links out to
social profiles or third-party pages), followed by any web applications Amass
recognized from the pages' markup and scripts — with product, vendor and
version where it could tell.

When the built-in crawler read the subject's sites (active mode), a last
section lists the **scripts its pages load from other organizations'
domains**, grouped by domain: how many crawled pages load one, which of the
subject's hosts those pages are on, the hosts the scripts come from,
whether any is loaded over plain HTTP, and how many pages load one without an
integrity hash. A host in front of which a CDN or web
firewall sits (a CNAME to the CDN's name) is read like any other.

Names that serve another host's site are listed together under that site:
when the crawler finds that a host's home page repeats one it already read in
the run (a catch-all virtual host answering for many names), it reads that
host no further, and the lens shows "N name(s) serve the same site as …".

A host that serves the subject's Atlassian Statuspage page is listed with the
components the page reports ("Status page at … reports N component(s): …").
These are the names the page uses, kept on the host's home page URL.

## Example

Run against `owasp.org` (1347 URLs stored; excerpt):

```text
Web presence of owasp.org and open web application security project:
1347 URL(s) — 1339 on its domains, 8 off-domain.

Its largest websites, by pages stored:
  …

Endpoints on its domains:
  https://20thanniversary.owasp.org/
  https://oldproject.owasp.org/
  https://aivss.owasp.org/calculator/
  https://asvs.owasp.org/
  https://board.owasp.org/
  … 

Off-domain URLs (social profiles, third-party pages):
  http://crt.r2m04.amazontrust.com/r2m04.cer
  http://i.pki.goog/we1.crt
  http://ye1.i.lencr.org/
  … 

Web applications recognized:
  https://genai.owasp.org: WordPress (WordPress Foundation),
    jQuery 3.7.1, plugins: elementor 4.4.0, jetpack 16.5, download-monitor 5.3.5
```

## Reading it

- **On-domain endpoints** are the subject's own pages — the live surface a
  visitor (or an attacker) sees. Deep paths (such as historical board-meeting
  pages) show how much of a site is indexed in the database.
- **Off-domain URLs** are links the pages make outward: here they are
  certificate-authority OCSP/CRL endpoints (`amazontrust`, `pki.goog`,
  `lencr.org`), not social profiles — a reminder to read them before assuming
  intent.
- **Recognized applications** are the highest-value part: a named product and
  version (`WordPress`, `jQuery 3.7.1`, specific plugin versions) is what the
  [`vulns`](vulnerable.md) lens matches against CVE data. Software is
  identified from stored evidence, never written back, since markup can be
  faked.

- **Third-party scripts** are code another party serves that runs in the
  subject's pages, with the pages' access to cookies and forms: a chat widget,
  an analytics tag, a library from a public CDN. A domain you do not
  recognize, or one loaded over plain HTTP (anyone on the network path can
  replace it), is worth a look. A script loaded without an integrity hash
  (Subresource Integrity) runs whatever the other party serves next. The
  script hosts are listed only; they never join the subject's footprint.

## See also

- [`services`](services.md) — listeners, ports and certificates
- [`headers`](headers.md) — HTTP security headers on these sites
- [`vulns`](vulnerable.md) — CVEs for the identified software

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
