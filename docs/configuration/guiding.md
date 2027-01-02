# :material-compass-outline: Guiding an Enumeration

An enumeration starts from what you know about a target, and the
configuration decides how far it goes from there. This page puts the pieces
together: the seed, the scope, the expansion policy in `transformations`, and
the example files that set them up for common starting points.

## :material-sprout: From starting points to a footprint

- **The seed** is where the run begins: domains, names, addresses, networks,
  autonomous systems, organizations, phone numbers or street addresses (see
  [`seed`](index.md#seed)). Every seed entry is in scope.
- **The scope** is the seed plus anything you list in the `scope` section.
- **The footprint** is the scope plus what the run *admits* into it on the
  evidence it finds: another domain the organization registered, a netblock
  registered to it, a domain its certificates name.

Everything the run finds is stored, in or out of the footprint. The policy
only decides two things: where the work runs, and what joins the footprint.

## :material-map-marker-radius: `reach`: where the work runs

Each transformation's `reach` (see [transformations](transformations.md))
says how an asset must stand for the transformation to run on it:

| `reach` | Runs on assets that are… |
|:--|:--|
| `scope` | in the scope you gave |
| `footprint` | in the footprint (the default) |
| `connected` | within `hops` relations of the footprint |
| `any` | anywhere |

Assets that can't be judged by themselves (a phone number, an account, a
service) take the standing of what they belong to. A phone on the
organization's registration contact stands with the organization's domain,
and a username in the metadata of the organization's own document stands
with the site that published it. Probes of hosts and ports never run beyond
the footprint, whatever the `reach`.

An asset kept back by its `reach` isn't lost: if the footprint grows to take
it in later in the run, the work runs then.

## :material-shield-check: `confidence`: what joins the footprint

When evidence ties a new domain, network or organization to the target,
Amass scores it. The asset is admitted only when the score meets the
`confidence` of the transformation that reached it. Above `100`, nothing is
admitted through it. An asset that falls short is still stored, and waits for
review.

The same number is the bar for linking a platform account to its owner:
a profile found under a handle from the footprint is linked to the
organization or person only when what it says ties it to the footprint
strongly enough. See the
[accounts and people](#accounts-and-people) example.

## :material-tune-variant: Naming a transformation

A transformation is `FROM->TO`, where `TO` is a data source (as
`amass enum -list-sources` names it) or `ALL`:

- `FQDN->ALL` sets what every source that starts from a name takes.
- `FQDN->Shodan` sets one source; it overrides `FQDN->ALL`.
- `exclude`, on a `FROM->ALL`, leaves single sources out.
- Some sources are opt-in and run only when a transformation names them,
  such as `Identifier->XposedOrNot`.
- `ttl` sets how long a source's results are reused before it's asked again.

A setting a transformation leaves out comes from its `FROM->ALL`, then
`default`.

```yaml
transformations:
  default:
    reach: footprint
    confidence: 80
  FQDN->ALL:
    exclude:
      - Telegram          # never ask this source about names
  FQDN->Shodan:
    ttl: 10080            # ask again after 7 days
  Organization->GLEIF:
    reach: any            # identify every organization the run meets
```

## :material-robot-outline: Models work inside the policy

When AI is turned on, the main model can decide the cases the rules leave
open, such as a domain only supporting evidence ties to the target. Its
decisions meet the same `confidence` as the rules' do, and a transformation
that admits nothing (above `100`) is refused before any model is asked. A
model never widens the footprint further than the policy allows.

## :material-key-chain: Credentials per client

When you run enumerations for several clients, keep each client's API keys in
its own credential set, and name the set in that client's configuration. With
`fallback: none`, the run uses that client's keys and nothing else. See
[Credential sets](data_sources.md#credential-sets).

```yaml
options:
  secrets:
    set: acme
    fallback: none
```

## :material-file-cog-outline: Example files

The `examples` directory beside the default configuration
(`resources/examples` in the Amass repository, `config/examples` in the
Docker Compose project) holds ready-made files. Each is commented line by
line. Merge one into your `config.yaml`: its transformations replace yours
with the same key, `default` included.

| File | Use it when… |
|:--|:--|
| `policy-footprint.yaml` | You start from a domain. The recommended policy. |
| `policy-strict.yaml` | The run must stay inside the scope you gave. |
| `policy-horizontal-discovery.yaml` | You want the organization's other domains and networks. |
| `policy-third-party-mapping.yaml` | You want to know who the organization depends on. |
| `policy-broad-passive.yaml` | Passive sources may go wide, active work stays on the footprint. |
| `policy-accounts-and-people.yaml` | You want the organization's and its people's platform accounts. |
| `seed-organization.yaml` | All you have is the company's name. |
| `seed-phone.yaml` | All you have is a phone number. |
| `seed-street-address.yaml` | All you have is a street address. |

### A domain

The default configuration already holds the footprint policy:

```bash
amass enum -d owasp.org
```

### An organization

`seed-organization.yaml` seeds the company's name. Every organization source
runs on it, and the domains, netblocks and autonomous systems horizontal
discovery ties to it join the footprint when the evidence scores 85 or more.
Names are ambiguous, so add a domain you know is the organization's when you
have one.

### A phone number

A phone number leads to organizations, not to hosts:

```bash
amass enum -phone "+1 315 555 0100"
```

The first run is passive and finds the organizations tied to the number.
Run the same command again to see what it found, and to enumerate their
domains. The organizations are two relations from the number, outside the
footprint, so `seed-phone.yaml` lets the first run look up their websites
too, without running every organization source on them: a number can be a
call center's or a building's.

### A street address

```bash
amass enum -address "1 Main St, Anytown, CA 94000"
```

Name the city and the country, or a US state and ZIP code.

This works like `-phone`. A registered-agent or shared-building address,
held by more than ten organizations, is reported and not enumerated.
`seed-street-address.yaml` admits an organization at the address only when
the evidence scores 90 or more, so a neighbour in the same building stays
out.

### Accounts and people

`policy-accounts-and-people.yaml` checks public platforms for the
organization's handles (from its domains and stored profile links) and its
people's (from in-scope email addresses and usernames in its documents).
Handles never come from outside the footprint. It links an organization's
profile on any tie of 80 or more, and a person's only on a tie of 90 or more:
a website or email address at the organization's domains. It also turns on
the opt-in breach check for in-scope email addresses. See
[`amass lens accounts`](../usage/lenses/accounts.md) for what's found.

## :material-check-circle-outline: Checking a policy

- `amass enum` and the engine log say so when a configuration sets no
  `reach` and gets the footprint policy.
- `amass enum -list-sources` names every data source a transformation can
  name, and the credentials each needs.
- With the MCP server, `validate_config` checks a configuration before you
  use it.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
