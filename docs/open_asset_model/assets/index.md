# :amass-oam: Assets

In the [OWASP](https://owasp.org)
[Open Asset Model](https://github.com/owasp-amass/open-asset-model), an asset
represents any discrete, observable element in the external environment of an
organization that holds security or operational relevance. Assets can range from
technical resources like domain names and IP addresses to organizational
constructs such as legal entities and brand names. What makes assets central to
the model is that they serve as the primary objects of analysis—entities that
can be discovered, attributed, linked, enriched, and ultimately assessed for
risk. Each asset is uniquely identified, carries contextual metadata such as
confidence and source of discovery, and participates in a web of typed
relationships that form a dynamic, queryable graph of an organization's external
footprint.

## :material-graph-outline: Why *Assets* Are the First‑Class Citizens

In the **Open Asset Model (OAM)**, *assets* are the atomic units of knowledge
that describe an organization’s externally observable footprint. Every other
class in the model—attributes, properties, relations—exists to enrich or
contextualize an asset. By treating *everything discoverable* (from a DNS name
to a cloud storage bucket) as an asset, we gain three strategic advantages:

1. **Uniform Vocabulary** – Analysts, tools, and automation pipelines can
   exchange data without bespoke translation layers.
2. **Composable Reasoning** – Graph analytics, enrichment, and risk scoring can
   be applied consistently because every node shares a common set of metadata
   fields (`id`, `confidence`, `data_source` …).
3. **Auditability** – Each asset retains a pointer to discovery provenance,
   making it trivial to reproduce findings or trace errors.

## :material-graph-outline: Asset Definition

> **Asset**: *An identifiable object—digital, network, or legal—that an
> organization owns, operates, or relies on and that can be observed from
> outside the security perimeter.*

An asset is **not** just a label; it is a self‑contained document that answers
three questions:

1. **What is it?**
   A type‑specific schema (e.g., *FQDN*, *TLSCertificate*, *AutonomousSystem*).
2. **Where did it come from?**
   One or more *DiscoveryMethods* with timestamps and collection method.
3. **How certain are we?**
   A *confidence* score that downstream pipelines can use to gate actions.

## :material-graph-outline: Asset Taxonomy

| Category               | Asset Types                                            | Typical Sources                       |
| ---------------------- | ------------------------------------------------------ | ------------------------------------- |
| **Network & DNS**      | [`FQDN`](./fqdn.md), [`IPAddress`](./ip_address.md), [`Netblock`](./netblock.md), [`AutonomousSystem`](./autonomous_system.md) | DNS enumeration, passive DNS, BGP |
| **Registration**       | [`DomainRecord`](./domain_record.md), [`IPNetRecord`](./ipnet_record.md), [`AutnumRecord`](./autnum_record.md) | WHOIS, RDAP |
| **Products & Services** | [`Product`](./product.md), [`ProductRelease`](./product_release.md), [`Service`](./service.md), [`CloudResource`](./cloud_resource.md) | Port scanning, banner grabbing, cloud storage probes |
| **Web & Content**      | [`URL`](./url.md), [`File`](./file.md)                 | Crawling, web archives, public documents |
| **Organization & People** | [`Organization`](./organization.md), [`Person`](./person.md), [`Account`](./account.md), [`FundsTransfer`](./funds_transfer.md) | GLEIF, business registries, funding records |
| **Identity & Contact** | [`ContactRecord`](./contact_record.md), [`Identifier`](./identifier.md), [`Phone`](./phone.md), [`StreetAddress`](./street_address.md), [`GeoLocation`](./geo_location.md) | TLS certs, WHOIS, RDAP, websites, document metadata |
| **Cryptographic**      | [`TLSCertificate`](./tls_certificate.md)              | CT logs, public websites |

*These are all of the asset types the Open Asset Model defines today; community
pull requests add new asset types as technology evolves.*

## :material-graph-outline: Core Asset Attributes

Every asset embeds a minimal yet powerful set of metadata:

```json
type: "FQDN"
created_at: "2025-06-11"
last_seen: "2025-06-27"
```

Additional attributes are type‑specific—for instance, an `IPAddress` has the
**address** field, while an `Organization` stores jurisdiction and registration
numbers.

## :material-graph-outline: Relationships: Building the Graph

Assets rarely exist in isolation. The model expresses **typed, directed edges**
such as:

- `dns_record` – *FQDN* → *IPAddress*
- `contains` – *Netblock* → *IPAddress*
- `announces` – *AutonomousSystem* → *Netblock*
- `registration` – *Netblock* → *IPNetRecord*

These links turn the asset collection into a searchable **property graph**,
enabling path‑finding queries like *“Which IP ranges host domains that roll up
to Acme Corp’s legal entities?”*

## :material-graph-outline: Lifecycle in the Discovery Pipeline

```mermaid
flowchart LR
  subgraph Discovery Engine
    A[Raw OSINT] --> B(Parse & Normalize)
    B --> C(Create Asset)
    C -->|Deduplicate| D[Graph DB]
    D --> E(Enrichment / Risk Scoring)
  end
```

1. **Parse & Normalize** – A discovery plugin converts evidence into the
   canonical asset schema.
2. **Create Asset** – New or updated asset documents are emitted with provenance.
3. **Deduplicate** – The graph layer merges assets sharing the same unique `key`.
4. **Enrichment** – Plugins append properties, such as alternative names,
   vulnerabilities, etc.
5. **Analytics & Export** – Downstream tools run path queries, generate reports,
   or feed alerting pipelines.

## :material-graph-outline: Quick Example: From Evidence to Asset

Imagine Amass extracts the email address `security@example.com` from the footer
of `www.example.com`:

```text
Source URL: https://www.example.com
Evidence: "Contact us at security@example.com for vulnerabilities."
```

The *web scraper* module produces:

```json
type: "ContactRecord"
discovered_at: "http://www.example.com"
created_at: "2025-06-28"
last_seen: "2025-06-28"
```

An edge will be created between the **ContactRecord** and **Identifier**
containing the email address (`security@example.com`). Future encounters with
the same email address will reference the same asset in the graph.

## :material-graph-outline: Where to Go Next

Take a look at the pages where details are provided for each asset type.

- [Relations](../relations/index.md) – Overview of Relations in the Open Asset Model.
- [Properties](../properties/index.md) - Overview of a Property in the Open
  Asset Model.
- [Triples](../../asset_db/triples.md) – Querying the graph with SPARQL‑inspired
  triples.

---

*© 2027 Jeff Foley — Licensed under Apache 2.0.*
