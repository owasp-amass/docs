# :material-content-duplicate: lookalikes

Registered domains one typing mistake from the subject's, or under another
suffix, and whether each looks like the subject's own or another party's, and
the profiles under the organization's own handles that someone else holds on
social and other platforms. Part of [`amass lens`](../lenses.md).

```bash
amass lens lookalikes -d owasp.org
amass lens lookalikes -org "Example Corp"
```

## What you get

The stored lookalike domains, split by whether they appear to belong to the
subject or to someone else, each with signals that help you judge risk: whether
it **receives mail** (can be used for phishing), its name servers, and whether
its homepage copies the subject's site (a **likely clone**).

## Example

Run against `owasp.org` (excerpt of 15 found):

```text
Lookalike domains of owasp.org and open web application security project:
15 stored of 107 checked; 15 not tied to it.

Not tied to it (15):
  0wasp.org  (like owasp.org): receives mail; ns: *.ns.cloudflare.com
  owasp.com  (like owasp.org): receives mail; ns: fay/west.ns.cloudflare.com
  owasp.net  (like owasp.org): receives mail; ns: *.ns.cloudflare.com
  owasp.co   (like owasp.org): receives mail; ns: *.domaincontrol.com
  owsap.org  (like owasp.org): receives mail; ns: *.klczy.com
  owas.org   (like owasp.org): ns: ns1/ns2.afternic.com
  owasp.io   (like owasp.org): ns: *.domaincontrol.com
  … 
```

## Reading it

- **"receives mail" is the risk multiplier.** A lookalike with MX records can
  send and receive mail as a near-twin of the real domain — the basis of
  business-email-compromise phishing. `0wasp.org` (zero for O) and `owasp.com`
  receiving mail are the ones to watch.
- **A likely clone is the strongest sign of impersonation.** Amass reads each
  lookalike's homepage as the web archive keeps it (nothing is sent to the
  lookalike) and, in an active run, as it answers now, with its favicon. When
  that page carries the subject's analytics identifier, its favicon or its
  exact page content, the lookalike is marked `LIKELY CLONE`, listed first in
  its group with what it shares, and the run log reports it. A shared title
  is shown too but is not enough on its own.
- **A copy the organization's own mail points to is its own.** When a
  domain of the subject's sends its DMARC reports to the lookalike, the
  lookalike is listed under "Receiving its DMARC reports (likely part of it)":
  only the organization, or a provider it hires, receives those reports. It
  is not marked a likely clone even when its homepage shares the site, and
  the run log says it shares the site and receives the reports. Such a domain
  is a candidate for the organization's footprint, weighed by the
  related-domains signals.
- **Name servers hint at intent.** Parking hosts (`afternic.com`) suggest a
  for-sale squat; a real mail/DNS setup suggests active use.
- **Profiles under its handles held by others** are accounts with the
  organization's handle that Amass found are not its own: nothing in the
  profile has anything in common with the organization, or the AI judged it
  someone else's. Some are squatting or impersonation; many are just another
  holder of the same name.
- **A lookalike is not automatically hostile** — many are defensive
  registrations or unrelated names. The lens surfaces candidates; you judge.
  Typo models follow Moore & Edelman (insertion, deletion, substitution,
  transposition, alternate suffix).

## See also

- [`domains`](domains.md) · [`email`](email.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
