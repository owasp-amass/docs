# :material-family-tree: family

The organizations behind an enumerated domain — its institution (name variants
and departments) and affiliates — with the evidence tying each to the domain,
the networks serving its names, and other registered domains those networks
serve. Part of [`amass lens`](../lenses.md).

```bash
amass lens family -d owasp.org
amass lens family -org "Example Corp"
```

With `-org`, the lens starts from the registered domain of the
organization's stored website. When it has websites on more than one domain,
it lists them; run it again with `-d` and the one you mean.

## What you get

The domain's **main organization**, the organizations grouped as its same
institution or affiliates (each with its evidence), and the networks serving
the domain's names. A shared name alone is never treated as strong — the
evidence is hosting, registration and contact ties.

## Example

Run against a domain with a registrant on record, `acme.example`, hosted on
its own netblock and on a CDN:

```text
Organization family of acme.example (40 of its names sampled).
Main organization: acme corporation [512]

Same institution:
  acme corporation [512]
    - registered acme.example
    - holds 203.0.113.0/24, which serves 12 of the sampled acme.example names
    - the domain's main organization

Networks serving its names:
  203.0.113.0/24 (acme corporation): 12 of the sampled names, the family's
  104.16.0.0/13 (cloudflare): 28 of the sampled names
```

## Reading it

- **"Main organization" is inferred from the evidence, not assumed.** It is
  the organization with the most ties: registering the domain, publishing it
  as its official website, being named on its certificates, a registration
  contact at its domain, or holding the networks that serve its names.
- **A cloud or CDN provider is never the family by its networks alone.** A
  provider the cloud-ranges catalog names (Cloudflare, Fastly, AWS and the
  rest) serves its customers' names from its networks, so a network only it
  holds is not the family's. A network the provider publishes in its range
  feed counts as the provider's even when no registration for it is
  stored. The provider joins the family only with a
  tie of its own, as for its own domains. For a fully cloud-hosted domain
  whose registrant is hidden, such as `owasp.org`, the tie is the
  organization that publishes the domain as its official website (as
  Wikidata records it, `publishes https://owasp.org/ as its official
  website`). With neither a registrant nor an official website stored, the
  lens names no main organization.
- **Evidence lines** tell you *why* each organization is in the family (which
  netblock it holds and how many names it serves), so you can weigh it.
- `family` also records findings in the review journal; confirm or reject
  identity calls with [`amass review`](../review.md).

## See also

- [`group`](org-group.md) · [`network`](network.md) ·
  [Organizations & geography](../../ai/organizations.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
