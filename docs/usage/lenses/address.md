# :material-map-marker-outline: address

What Amass holds about a street address: where it is on the map, the
organizations listed at it, which data sources listed each, and their
identifiers and websites. Part of [`amass lens`](../lenses.md).

```bash
amass lens address -address "100 MAIN ST, ANYTOWN, NY 13500, US"
amass lens address -address "100 Main"
```

The address can be written as Amass stores it, in any case, or as part of
it. When several stored addresses match, each is listed with its ID; run the
lens again with `-address <ID>`. It reads what is stored and looks nothing
up: `amass enum -address` looks a new address up.

## What you get

- **Where it is on the map**, and which geocoder placed it there.
- **Each organization listed at it**, with the data sources that listed it,
  such as OpenStreetMap, Overture Maps, the IRS's file of exempt
  organizations or Companies House. An organization whose own recorded
  address this is says so.
- **Its identifiers**, such as an EIN or a company number.
- **Its websites.** A website a place listing names is marked as a candidate
  only: it's weighed as supporting evidence and left for your review.
- **Its domains**, the ones `amass enum -address` would enumerate.

## Example

A made-up address:

```text
At 100 MAIN ST, ANYTOWN, NY 13500, US
  On the map at 43.10000, -75.20000 (Census-Geocoder)

1 organization is listed at it:

  Acme Example
    listed by IRS-EO-BMF, Overture-Places
    EIN 99-0000001
    website www.acme.example (listed: a candidate only)
```

## Shared addresses

An address more than ten organizations are tied to is shared: an
accountant's office or a registered agent's, say. The lens lists the
organizations but doesn't describe them, none is taken for the address's
own, and their domains aren't weighed.

## Elsewhere

- In the graph explorer, **What is at this address** (in an address's
  details or the Go menu) draws the same view. Each organization is tied to
  the address by the stored relations of its tie: its own address relation
  (`legal_address`, `hq_address` or `street_address`), or a contact record's
  `street_address` and `organization` relations, with the contact record
  drawn too.
- The MCP tool `describe_address` gives it to an AI assistant.
- `-format json` writes it as JSON.
