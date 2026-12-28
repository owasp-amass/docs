# :material-vector-link: related

The other domains that evidence ties to an organization: its brands, its other
suffixes, its subsidiaries' sites. Part of [`amass lens`](../lenses.md).

```bash
amass lens related -org "Example Corp"
amass lens related -org "Example Corp" -d example.com,example.net
```

This lens starts from an organization. `-d` names the domains you already have:
they are left out of the list, and taken as the organization's own when the
evidence is weighed.

## What you get

Each domain, with its confidence, the signals that tie it, and what the
[rule for adding domains](../scope.md#when-a-domain-is-added-without-you)
makes of it:

- **enough alone**, or **enough together**: a run that may expand adds it by
  itself;
- **waits for review**: only one side says so, and you decide.

## Example

For a made-up organization:

```text
Related domains for Acme Corporation [acme]
  acme.com (confidence 93): shared registrant organization: Acme Corporation, shared certificate subject organization: Acme Corporation
    enough alone: cert-subject-org is asserted by an authority
  acme.net (confidence 70): shared registrant organization: Acme Corporation
    waits for review: only the candidate says so
  acme.org (confidence 80): official website
    waits for review: only a public source says so
```

## Reading it

- **Who says it matters more than how much is said.** A certificate authority
  checked `acme.com`. Anyone can type an organization's name into a registration,
  which is all that ties `acme.net`.
- **A certificate counts only when an authority issued it.** Anyone can make
  a certificate that names any organization and any domains. One that a
  server presented is checked against the public certificate authorities,
  and ties a domain to the organization only when that check passed.
- `amass review signals domains` explains each signal, and when it misleads.
- To collect a domain you agree with, name it in the next `amass enum`.

## See also

- [`related-nets`](related-nets.md) · [`lookalikes`](lookalikes.md) ·
  [`family`](family.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
