# :material-handshake-outline: mergers

Signs that the organization may be buying a company, or being bought: its
merger filings, its aircraft and the airports they newly land at. A merger
changes the attack surface, often before any record of the organization says so.
Part of [`amass lens`](../lenses.md).

```bash
amass lens mergers -org "Example Corp"
amass lens mergers -d owasp.org
```

## What you get

- **Merger filings** with the SEC, the United States' market regulator, by the
  company or about it, over the last three years.
- **Aircraft** registered to it in the United States.
- **Visits worth a look**: airports where one of its aircraft landed in the last
  two full months and none did in the months before. When an airport mostly
  serves one large company, the lens names that company.
- **Regular airports**, for comparison.

## Turn it on

The merger filings need nothing. The aircraft and the airports come from two
sources that are off until your configuration names them:

```yaml
transformations:
  Organization->FAA-Aircraft-Registry:
  Identifier->FlightAware:
```

FlightAware also needs a key that covers historical flights, which is a paid
one, and it bills each request. Store it with
`amass secrets set FlightAware apikey`.

!!! note "Try it, and tell us"
    The FlightAware source has been tested with stand-ins only, not with the
    real service.

## Example

```text
Aircraft:
  N0AC1: ACME JETS SWIFT 200, registered to Acme Holdings Inc since 2016-03-09; 6 months stored

Merger filings by it or about it, the latest first:
  2026-12-05 DEFM14A: The final document that asks a company's shareholders to vote on a merger, ...

Visits worth a look, at airports with a landing counted in 2026-10 or 2026-11 and none before:
  KVBT, Bentonville Municipal, Bentonville (N0AC1; 2026-11)
    - no landing there in the earlier months counted: 4 for N0AC1
    - 2 landings by 1 aircraft
    - the airport points to one large company: Walmart
```

## Reading it

- **It's a weak sign.** Most visits to a new city are for customers, suppliers
  or events. The lens gives reasons, and no score.
- **Much isn't seen.** Many companies hold their aircraft through a trust or
  another company, and many aircraft are hidden from flight trackers.
- **It never widens the scope.** A company named here isn't part of the target,
  and must not be scanned without its permission.
- **Aircraft of private persons are left out**, and only counts by month are
  stored, never a flight or a time.

## See also

- [`funding`](funding.md) · [`group`](org-group.md) ·
  [`affiliation`](affiliation.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
