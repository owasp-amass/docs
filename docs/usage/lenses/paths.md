# :material-routes: paths

How one asset leads to another: the relations stored between them, step by step.
Use it to see why an address, a name or an organization turned up. Part of
[`amass lens`](../lenses.md).

```bash
amass lens paths -d example.com -to 192.0.2.10
amass lens paths -org "Example Corp" -to www.example.com
amass lens paths -from AS64496 -to Organization
```

## What you get

Each path starts at the asset you give and lists one relation a line, with the
asset it leads to. An arrow points the way the relation is stored.

- **To one asset**, you get the shortest path. Name it as you know it: a domain
  or host name, an address, a network, an AS number, a URL, an email address,
  or the name of an organization or a person.
- **To a type**, such as `IPAddress`, you get the shortest path to each asset of
  that type, up to 50. Separate several types with commas.

## Example

A made-up domain:

```text
Paths from example.com [FQDN] to 192.0.2.0/24, of up to 6 relations: 1

1. example.com [FQDN]
     -- node --> www.example.com [FQDN]
     -- dns_record --> 192.0.2.10 [IPAddress]
     <-- contains -- 192.0.2.0/24 [Netblock]
```

## Options

| Flag | Meaning |
| :--- | :--- |
| `-to <asset or types>` | The asset to reach, or types of assets |
| `-from <asset>` | Any asset to start from, in place of `-d` or `-org` |
| `-depth <n>` | Most relations a path has (default 6) |
| `-direction in\|out` | Follow relations only the way they are stored (`out`) or against it (`in`) |
| `-since <when>` | Leave out relations not seen since: a date, an RFC 3339 time or an age (`30d`) |

A path is only what is stored. It doesn't say that the start controls what it
leads to: a shared address or a hosting company ties strangers together too.

## See also

- [Association walks](../assoc.md), to follow a route you describe yourself
- [Web interface](../viz.md), to follow relations by clicking
