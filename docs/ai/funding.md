# Funding and procurement data (development preview)

!!! warning "Unreleased feature"
    This page describes the `feature/ai-investigation-inference` branches.
    These capabilities are not yet published or production-ready.

Amass collects the public funding an organization has received — venture
rounds, government grants, contracts and procurement awards — and stores each
as a `FundsTransfer` in the Open Asset Model. The [`funding`](../usage/lenses.md#funding)
and [`group-funding`](../usage/lenses.md#group-funding) lenses surface it. A
funder named on a transfer is a strong signal of an organization's backers,
partners, suppliers and grantees.

## How a transfer is modelled

Each award or round is one `FundsTransfer` (its amount, currency and date). It
is linked:

- `FundsTransfer --recipient--> Account` — a checking `Account` the recipient
  organization controls, so the organization's funding is reachable from the
  organization.
- `FundsTransfer --third_party--> Organization` — the funder (investor, agency
  or contracting body).

```mermaid
flowchart LR
  REC["Organization<br/>recipient"] -->|account| ACC["Account"]
  FT["FundsTransfer<br/>amount · currency · date"] -->|recipient| ACC
  FT -->|third_party| FUN["Organization<br/>funder"]
```

A record with no monetary value is skipped rather than stored.

## Sources

All of the collectors below are **keyless and on by default** — no API key or
setup. Each applies only where it has coverage (a US source matches nothing for
a non-US organization, and stores nothing), requests are rate-limited, and
collection follows the normal TTL cadence. Any source can be turned off per
session through the `transformations` section of the configuration (see
[Transformations](../configuration/transformations.md)); each is its own named
source so they can be excluded individually.

| Source | Region | What it adds |
| :--- | :--- | :--- |
| USAspending | US | Federal contracts and assistance; the recipient's UEI and its parent in the SAM.gov entity hierarchy, stored as the parent organization's subsidiary |
| NSF, NIH-RePORTER, SBIR | US | Federal research grants, and the recipient's UEI |
| ProPublica | US | Nonprofit 990 data (EIN, address, contributions) |
| SEC-EDGAR | US | CIK, Form D raises, business phone and address, subsidiaries from the annual report |
| TED | EU | European public procurement |
| OCDS publishers | International | Public procurement (see below) |

### Awards under another legal name

Some organizations receive federal awards under a registration whose legal name
is not their own. A public university campus, for example, often receives them
under its university system's research foundation or board of regents, with its
own Unique Entity ID (UEI) under that shared name. A search by the campus's name
finds none of these awards.

The research grant sources list the campus under its own name and give its UEI.
Amass stores that UEI on the organization and then searches USAspending by it,
so the awards made under the UEI are the campus's whatever legal name they
carry. Once an organization's UEI is known, only awards made under it count as
its awards, so a research foundation is credited with its own awards, not with
every campus's. The foundation's legal name is never stored on the campus.

### One award from several sources

The same federal grant can be stored by more than one source: USAspending
records the whole award, NSF the same award under its own number, and NIH
RePORTER one record for each budget year of the project. The funding report
recognizes them by the award number each source's ID carries, so a grant
counts once. When USAspending holds the award, its record stands for the
whole award, the other records are listed as stored under it, and they aren't
added to the total again. When it doesn't, each budget year counts, since each
is money the organization received.

## Open Contracting (OCDS)

Amass reads public procurement published in the Open Contracting Data Standard
(OCDS). Publishers differ in how their data is reached:

- **Supplier-search publishers** offer an API that can be queried by supplier
  name; Amass queries it for each organization.
- **Bulk publishers** offer only a full export. These are fetched **on-demand**:
  a country's export is downloaded (once per day, then matched by supplier) only
  when an organization from that country is enumerated, so a run that touches no
  organizations from a country never downloads its data.

Currently enabled publishers include Mexico (Nuevo León), the United Kingdom
(Find a Tender), Rwanda, the Dominican Republic, Honduras and Paraguay.

## Identifiers and correlation

Alongside funding, Amass collects government and registry identifiers (LEI,
D-U-N-S, EIN, SEC CIK, and others). A shared registry identifier is a strong
indication that two stored organizations are the same company, and shared
funders suggest two organizations are affiliated. These surface as
[review](../usage/review.md) proposals for you to confirm.
