# :material-lan-connect: related-nets

The netblocks and autonomous systems that evidence ties to an organization. Part
of [`amass lens`](../lenses.md).

```bash
amass lens related-nets -org "Example Corp"
amass lens related-nets -d example.com
```

## What you get

Each network, with its confidence and the signals that tie it, such as:

- its registration names the organization;
- the organization's own autonomous system announces it;
- its owner authorized the organization's autonomous system to announce it (a
  ROA), or a maintainer that files only the organization's routes keeps its
  route objects.

## Example

For a made-up organization:

```text
Related infrastructure for Acme Corporation [acme]
  AutonomousSystem 64500 (confidence 75): shared AS registrant organization: Acme Corporation
  Netblock 192.0.2.0/24 (confidence 75): shared netblock registrant organization: Acme Corporation
  Netblock 203.0.113.0/24 (confidence 70): announced by an AS of Acme Corporation that announces 1 prefixes
```

## Reading it

- **A registration is the strongest tie.** The registry records who holds the
  address space. During an enumeration, a registration that shares only the
  organization's name with it ("registered to an organization named ..., with
  nothing else in common") is a namesake's until you say otherwise, and waits
  for your review. The lens run by hand counts every registration of the name.
- An announcement is weaker: a large network also announces its customers' blocks.
- A network on a list of hijacked address space is only ever proposed for your
  review, whatever else ties it.
- `amass review signals nets` explains each signal, and when it misleads.

## See also

- [`network`](network.md) · [`related`](related.md) ·
  [How the scope grows](../scope.md#networks-and-autonomous-systems)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
