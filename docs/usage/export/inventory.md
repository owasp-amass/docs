# Inventory and reconcile

What the subject holds, as an asset inventory lists it, and how that
differs from your own inventory or from what a scan covered.

## The inventory, for an asset inventory

```bash
amass export inventory -org "Example Corp" -format csv -o amass-assets.csv
```

`inventory` writes one record for each asset the subject holds, as an asset
inventory, a CMDB or an IPAM lists assets: by kind, and by what names it.

| Kind | What it is | Written as |
|---|---|---|
| `name` | A host name | `www.example.com` |
| `address` | An IP address | `198.51.100.7` |
| `network` | A network range | `198.51.100.0/24` |
| `domain` | A registered domain | `example.com` |
| `asn` | An autonomous system | `64496` |
| `certificate` | A TLS certificate | its serial number |
| `service` | A listening service | `www.example.com:443` |
| `url` | A web address | `https://www.example.com/login` |
| `bucket` | A cloud storage bucket | its name |
| `account` | A cloud account or tenant | its ID |
| `software` | A product a service runs | its name |
| `app` | A mobile app its sites declare, or a store lists it as making | its app ID or package name |
| `organization` | The organization and those it controls | its name |

Each record has `kind`, `asset`, the asset's type and ID in the Asset
Database, the `addresses` a name points at, the `owner` the assets are
attributed to, and when the asset was first stored and last seen. A
product has the `version`s Amass sees running, separated by commas, and
a certificate when it `expires`. People,
phone numbers and street addresses are never written. The schema is
`amass.asset/1`.

## Reconcile with your inventory

```bash
amass reconcile -org "Example Corp" -inventory cmdb.csv
amass reconcile -d example.com -inventory ipam.json -format csv
```

`amass reconcile` compares an inventory file you keep, or a system or an
account it reads with `-from`, with what Amass holds for the subject, and
writes one record for each difference. `amass export reconcile` is the
same command, with every flag `amass export` takes.

| Difference | Meaning |
|---|---|
| `unknown_to_inventory` | Amass holds it for the subject; the file does not list it |
| `not_seen` | The file lists it; Amass never stored it (`never`) or has not seen it in the time compared (`not_since`) |
| `disagreement` | Both have it and say different things (see below) |

A disagreement has a reason:

- `addresses_differ`: the file gives a name addresses, and Amass sees it
  point at none of them.
- `retired_but_seen`: the file's status says the asset is out of use, and
  Amass has seen it in the time compared.
- `owner_differs`: the file's owner is not an organization Amass attributes
  the subject's assets to. Organizations are matched by name, so this one is
  marked `approximate`.
- `version_differs`: the file gives a product's version, and it is none of
  the versions Amass sees running: those of the releases it stored, and
  those the services' headers and banners name. `1.24` and `1.24.0` are
  the same, and so are `1.18.0` and `1.18.0-1ubuntu`. Several versions in
  one cell are separated by commas. Software is matched by name, so this
  one is marked `approximate`.
- `expiry_differs`: the file gives a certificate's expiry, and it is more
  than a day and a half from the one Amass stored.

One more difference comes only from a cloud account's addresses:
`unknown_to_inventory` with the reason `dangling_address` (see
[Cloud accounts' public addresses](cloud.md#cloud-accounts-public-addresses)).

A summary goes to standard error: how many rows and assets were read, how
many agree, and the count of each difference. Nothing in the file is ever
added to an enumeration's scope, and neither the file nor the database is
changed.

### The file

The file is CSV with a header row, or JSON: an array of objects, an object
holding one under `result`, `results`, `data` or `items`, or one object on
each line. Columns are found by their headers:

| A column holds | Headers recognized |
|---|---|
| Host names | `name`, `hostname`, `host`, `fqdn`, `dns_name` |
| IP addresses | `address`, `ip`, `ip_address`, `ipv4`, `ipv6`, `primary_ip` |
| Networks | `network`, `cidr`, `prefix`, `subnet` |
| Registered domains | `domain`, `domain_name`, `zone` |
| AS numbers | `asn`, `as_number` |
| Certificates | `serial`, `serial_number`, `public_key_sha256`, with `expires`, `not_after`, `valid_to` or `expiration_date` |
| Services | `service` or `endpoint` (`host:port`), or `port` beside a host |
| Web addresses | `url`, `uri` |
| Buckets | `bucket`, `bucket_name` |
| Accounts | `account`, `account_id`, `tenant_id`, `subscription_id`, `project_id` |
| Software | `software`, `product`, `application`, with `version` |
| Apps | `app`, `app_id`, `mobile_app`, `bundle_id`, `package_name` |
| Owner | `owner`, `organization`, `company`, `tenant`, `legal_entity` |
| Status | `status`, `state`, `install_status`, `operational_status` |

Capitals, spaces and punctuation in a header do not matter (`IP Address` is
`ip_address`). An expiry date is read as `2027-03-01`, with a time or without,
or as certificate tools write it (`Mar 1 23:59:59 2027 GMT`). A date written
with slashes is not read, because it can mean two days. A row can name several
assets: a host with an address and a port is a name, an address and a service.
An address beside a name is where the name points. An organization beside
another asset is its owner; a row with only an organization lists the
organization. A file can also have just two columns, `kind` and `asset`, which
is how `amass export inventory` writes it.

When your headers are different, name the columns:

```bash
amass reconcile -d example.com -inventory cmdb.csv \
  -columns "name=CI Name,owner=Dept,status=Lifecycle"
```

| Flag | Meaning |
|---|---|
| `-inventory <file>` | The inventory file to compare |
| `-from <system>` | Read the inventory from `netbox`, `servicenow` or `jira-assets` in place of a file |
| `-columns <list>` | What a column holds, `=`, and its header; separated by commas |
| `-since <time>` | The time compared with: a date, an age such as `30d` (the default), or `all` |
| `-retired <list>` | The statuses that mean out of use |

The statuses that mean out of use, unless you name your own, are `retired`,
`decommissioned`, `decommissioning`, `disposed`, `removed`, `deprecated`,
`absent` and `stolen`.

### Reading the result

- Only the kinds your file lists are compared. If it has no certificates,
  the certificates Amass holds are not called unknown; the summary names the
  kinds left out.
- A name under none of the subject's domains, or an address in none of its
  networks, that Amass does not hold is counted as outside the subject, not
  reported as not seen.
- An asset Amass has not seen in the time compared, and your file does not
  list, is left out and counted in the summary.
- Software and organizations are matched by name ("Nginx 1.24" and "nginx"
  are the same product; "Acme, Inc." and "ACME" the same organization), so
  their differences are marked `approximate`. Versions are not compared.

The schema is `amass.difference/1`. Each record has `difference`, `reason`,
`kind`, `asset`, the `row` of your file that lists it, what the `inventory`
and `amass` each say for a disagreement, and when Amass last saw the asset.

### In the explorer

Write the result to a file with `-o`, as JSON Lines or CSV, and open it in
the graph explorer with **File** › **Open differences…**. The reconcile
window lists the differences under their kind; click one to draw its asset
and see its details, or a heading to light all of them. The assets it names
that are drawn get a dashed ring: red for an address a cloud account no
longer holds that names still point at, orange where the inventory and
Amass disagree, and yellow for what the inventory does not list, in 2D
and in 3D alike. The file is read
in your browser: it is not sent to Amass, and it is not kept once the page
is closed. **View** › **Overlays** › **Reconcile** (or **i**) opens the
window again.

## What a scan covered

```bash
amass reconcile -org "Example Corp" -scan nuclei-results.jsonl
amass reconcile -d example.com -scan weekly.nessus
amass reconcile -d example.com -scan openvas-report.xml
```

`-scan` compares what a vulnerability scan reached with what Amass holds,
from the scan's own results: Nuclei's JSON Lines (or its JSON export), a
Greenbone or OpenVAS XML report, or a Nessus file. Amass tells which from
the file. It reads the names, addresses and services the scan reached, and
not what it found on them:

| Difference | Meaning |
|---|---|
| `unknown_to_inventory` | Amass holds it for the subject, and the scan never reached it: a gap in what was scanned |
| `not_seen` | The scan reached it, and Amass never stored it |
| `disagreement` | The scan reached a name at an address Amass never saw it point at |

The scan reaches a name or an address only if it was given it, so a gap is
usually a name or an address left out of the scan's targets. Amass never
starts a scan. To aim the next one, see
[Target lists, for other tools](tools.md#target-lists-for-other-tools).

See [Exports](../export.md) for the other systems Amass works with.
