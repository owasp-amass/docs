# :material-export: Exports

`amass export` writes what Amass found, what changed, what the subject holds
and how that differs from your own inventory, as records another system
reads, as one STIX bundle, a MISP event or a SARIF log. It also tells a
channel or a pager of what is new, keeps tickets, and writes what other
tools are aimed with: target lists, Nmap XML, a Burp scope, a ZAP context,
wordlists, an ATT&CK Navigator layer and a BloodHound graph, and the
findings for a pentest report in SysReptor or Faraday, and draws charts of
it. It only reads the [Asset Database](../asset_db/index.md): nothing is
collected, and nothing there is changed.

## Check what is set up

```bash
amass export check
amass export check -to misp,github
```

`check` makes each system the exports send to or read from as the export
would, from the configuration and the stored secrets, and says what it
found:

| State | Meaning |
|---|---|
| `ok` | It answers, and takes the credentials |
| `ready` | It is set up; it was not contacted, since the only way to reach it is to send to it (a chat channel, PagerDuty, a webhook, a SIEM's collector) |
| `unreachable` | It is set up, and did not answer or refused the credentials: what it said is shown |
| `problem` | A setting is wrong or a secret is missing |
| `not set up` | It has no settings or secrets (shown for a system `-to` names) |

To ask a system, `check` makes one read that changes nothing, such as
asking MISP its version or GitHub for the repository. It sends nothing and
changes nothing. A system with no settings and no secrets is only counted,
unless `-to` names it, and then `check` says what it lacks. AWS and Google
Cloud accounts are also set up by the credentials their own tools read
from the environment, so `check` asks them when those are there.

The command fails when a system that is set up, or named, is not usable,
so a script or a CI job can run it before an export. `-format jsonl`
writes one JSON object a system.

## Findings, for a SIEM

```bash
amass export findings -d example.com
amass export findings -org "Example Corp" -format csv -o findings.csv
```

`findings` writes one record for each asset a finding is about: an exposed
remote-access service, a name that can be taken over, software with a known
vulnerability, a mail domain anyone can spoof. These are the findings the
[lenses](lenses.md) report and the [attack paths](lenses/attack-paths.md)
are planned from.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are written |
| `-format jsonl` or `csv` | JSON Lines (when none is named) or CSV |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-to <system>` | Send to `splunk`, `elastic` or `sentinel` (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

JSON Lines is one JSON object on each line, which Splunk, Elastic and
Microsoft Sentinel forwarders read as they are. CSV has a header row.

### The record

| Field | Meaning |
|---|---|
| `schema` | The record's version, `amass.finding/1` |
| `time` | When the record was written (UTC) |
| `subject`, `subject_type` | The domain or organization asked about |
| `lens`, `kind` | What was found, in the lens's own names |
| `title` | The kind in words |
| `severity` | `high`, `medium` or `low`; `info` when no attack step uses it |
| `asset`, `asset_type` | What the finding is about |
| `asset_id` | Its ID in the Asset Database, when it is stored there |
| `via` | What it is reached through: a product's host, a service's address |
| `count` | How many more the record stands for, when it names no asset |
| `detail` | More about the finding |
| `vulnerability`, `cvss` | The CVE and its score, for vulnerable software |
| `known_exploited` | `true` when the CVE is in CISA's catalog of exploited ones |
| `software` | The software and version the vulnerability is in |
| `attack_step` | The attack step that uses the finding |
| `tactic`, `techniques` | Its MITRE ATT&CK tactic and technique IDs |
| `fix` | What breaks that step |

The severity is how likely the attack rules rate an attacker to use the
finding, not a measured risk to your organization. A lens names a few assets
of many; the rest are counted in one more record with no asset.

A field keeps its name and meaning from one release to the next. A new field
may be added, last in the CSV; the version changes only when a field is
renamed, removed or changes its meaning.

## Changes, for a SIEM

```bash
amass export changes -d example.com -since 7d
amass export changes -org "Example Corp" -since 2026-11-01 -o changes.jsonl
```

`changes` writes one record for each thing that changed in what the subject
controls since a time: an asset or a relation first stored since then
(`new`), one not seen again since then though the subject was (`quiet`), and
a crawled page that answers differently (`answer_changed`). It is the
[changes lens](lenses/changes.md) with every change listed, where the lens
shows counts and a few examples. Run after each enumeration, it tells a SIEM
what appeared on the attack surface and what dropped off it.

`-since` takes a date, an RFC 3339 time, or an age such as `7d` or `72h`;
without it the last 30 days are compared. The other flags are those of
`findings`.

| Field | Meaning |
|---|---|
| `schema` | The record's version, `amass.change/1` |
| `time` | When the record was written (UTC) |
| `subject`, `subject_type` | The domain or organization asked about |
| `since` | The start of the time compared with |
| `change` | `new`, `quiet` or `answer_changed` |
| `object` | `asset`, `relation` or `page` |
| `type` | The asset's type, or what the relation is for |
| `asset`, `asset_id` | The asset, the relation's source, or the page's URL |
| `relation` | The relation's label |
| `to`, `to_type`, `to_id` | The relation's target |
| `first_stored`, `last_seen` | The stored times the change is read from |
| `compared_with` | The enumeration a quiet record was not seen by |
| `detail` | How a page's answer changed, or how many a record counts |

Quiet means not observed again, not proven removed. People and their mail
addresses are counted, never named: their changes are one record for each
kind of change and type, with the number in `detail`. If the lens stops
early, a line on standard error says the records are partial.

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
[Cloud accounts' public addresses](#cloud-accounts-public-addresses)).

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
[Target lists, for other tools](#target-lists-for-other-tools).

## NetBox

Amass can read a NetBox instance as the inventory to reconcile with, and
can put what it holds into NetBox. NetBox has a place for addresses,
networks and autonomous systems. It keeps a host name only as the DNS name
of an address, so a name goes in with the address it points at; the other
kinds are not written.

Say where NetBox is in the [configuration file](../configuration/index.md),
and store its API token as you store a SIEM's. The default configuration
file carries a commented example of every system on this page.

```yaml
options:
  export:
    netbox:
      url: "https://netbox.example.com"
      rir: "ARIN"
```

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set -set export NetBox apikey
```

Both kinds of NetBox token work: the newer ones, which begin with `nbt_`,
and the older ones. `rir` is the registry NetBox files autonomous systems
under, by the name NetBox gives it; without it they are left out, because
NetBox takes none without one. `tag` names the tag that marks what Amass
creates, `amass` unless you name another.

### Reconcile with NetBox

```bash
amass reconcile -org "Example Corp" -from netbox
```

`-from netbox` reads NetBox's addresses (with their DNS names, statuses and
tenants), networks and autonomous systems, and compares them as it compares
a file. The tenant is read as the owner. It only reads.

### Files for NetBox's import

```bash
amass export inventory -org "Example Corp" -format netbox -o netbox-import
```

This writes up to three CSV files into the directory, in the columns
NetBox's own import takes: `netbox-prefixes.csv`, `netbox-ip-addresses.csv`
and, when `rir` is set, `netbox-asns.csv`. Import them in NetBox in that
order. Each address carries the length of the smallest of the subject's
networks that holds it and the first name that points at it. An address a
name points at that the subject does not hold, such as a provider's, is not
written. The files name a tag only when you set `tag`, since NetBox's import
refuses a tag it does not have. Amass never touches NetBox this way: you
import the files.

### Put what NetBox lacks into it

```bash
amass export inventory -org "Example Corp" -to netbox
amass export inventory -org "Example Corp" -to netbox -apply
```

Without `-apply`, Amass reads NetBox and prints what it would do, one line
for each object, and changes nothing. With `-apply` it:

- creates the addresses, networks and autonomous systems NetBox does not
  hold, each as active, described as found by Amass and carrying the tag;
- sets the DNS name of an address NetBox holds with none, when Amass sees a
  name point at it.

It never changes anything else, never replaces a DNS name NetBox has, and
never deletes. An address NetBox keeps in a routing table of its own (a
VRF) is left as it is. Run it again and it finds nothing left to do.

!!! warning "NetBox is usually the record others trust"
    Read what the run without `-apply` prints before adding it. The token
    needs permission to add addresses, prefixes, AS numbers and tags, and
    to change addresses; for `-from netbox` and the run without `-apply`,
    permission to view them is enough.

## ServiceNow

Amass can read a ServiceNow CMDB as the inventory to reconcile with, and
can put what the CMDB lacks into it. It works as [NetBox](#netbox) does,
with the same three commands, and differs where ServiceNow does.

```yaml
options:
  export:
    servicenow:
      url: "https://example.service-now.com"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export ServiceNow username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export ServiceNow password
```

The credentials are a user's name and password, or an OAuth access token
stored as `ServiceNow apikey` in their place.

| Setting | Meaning | Default |
|---|---|---|
| `url` | The instance's address | none |
| `tables` | The tables read, separated by commas; add `cmdb_ci_spkg` and `cmdb_ci_certificate` to compare versions and expiry | `cmdb_ci` |
| `source` | The discovery source items are sent under | `Amass` |
| `name_class` | The class a host name is created in | `cmdb_ci_dns_name` |
| `address_class` | The class an address is created in | `cmdb_ci_ip_address` |
| `network_class` | The class a network is created in | `cmdb_ci_ip_network` |
| `ticket_table` | The table [tickets](#tickets-in-servicenow) are kept in | `incident` |
| `ticket_close_state` | The state a ticket whose findings are gone is closed with | none: never closed |
| `ticket_close_code` | The resolution code it is closed with | none |

Set a class to `none` to leave that kind out.

### Reconcile with ServiceNow

```bash
amass reconcile -org "Example Corp" -from servicenow
```

This reads each configuration item's name, FQDN, IP address, install
status and company. `cmdb_ci` is the base table of every class, so one
read covers servers and everything else; name other tables in `tables` to
narrow or widen it. An item's name is compared when it is a host name, an
address or a network, and is otherwise only a label. The company is read
as the owner, and an install status of Retired, Absent or Stolen counts as
out of use. It only reads.

### Files for import sets

```bash
amass export inventory -org "Example Corp" -format servicenow -o sn-import
```

This writes one CSV file for each class, named for it, such as
`servicenow-cmdb_ci_dns_name.csv`, with the columns `name`, `ip_address`,
`short_description` and `discovery_source`. Load each as an import set and
map it to its class. Amass does not touch ServiceNow this way.

### Put what the CMDB lacks into it

```bash
amass export inventory -org "Example Corp" -to servicenow
amass export inventory -org "Example Corp" -to servicenow -apply
```

Without `-apply`, Amass reads the CMDB and prints the names, addresses and
networks no record has, and sends nothing. With `-apply` it gives those,
and only those, to ServiceNow's Identification and Reconciliation Engine,
which is how ServiceNow asks for configuration items to be written. What
the CMDB was read to hold is never sent, and nothing is deleted.

!!! warning "ServiceNow decides what becomes a new record"
    The engine applies your instance's own identification and
    reconciliation rules. An item Amass found missing can still match a
    record the read did not show as a match, and the engine then updates
    that record with the name and description sent. The run reports how
    many records were created and how many were matched. Before the first
    `-apply`, add the discovery source (`Amass`, or the one you name in
    `source`) to the instance's list of discovery sources, and check that
    the classes above exist in your instance and have identification rules.

## Jira Service Management Assets

Amass can read a Jira Service Management Assets workspace (the cloud
product) as the inventory to reconcile with, and can create there the
objects it lacks. Assets has no layout of its own: each site defines its
object types and their attributes. So you say, for each kind of asset you
keep there, which object type holds it and which attribute names it.

```yaml
options:
  export:
    jira-assets:
      url: "https://api.atlassian.com/jsm/assets/workspace/<id>/v1"
      name_type: "23"
      address_type: "24"
      address_attribute: "IP Address"
      status_attribute: "Status"
      owner_attribute: "Owner"
      version_attribute: "Version"
      expires_attribute: "Valid to"
      source_attribute: "Source"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira-Assets username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira-Assets apikey
```

The credentials are the Atlassian account's email address, stored as
`username`, and an API token of that account, stored as `apikey`.

| Setting | Meaning |
|---|---|
| `url` | The workspace's API address, which holds the workspace ID |
| `<kind>_type` | The number of the object type that holds a kind |
| `<kind>_attribute` | The attribute that names it there; `Name` when not set |
| `status_attribute` | The attribute read as an object's status |
| `owner_attribute` | The attribute read as its owner |
| `version_attribute` | The attribute read as a product's version |
| `expires_attribute` | The attribute read as when a certificate expires |
| `source_attribute` | A text attribute set on what Amass creates |
| `source` | What it is set to; `OWASP Amass` when not set |

`<kind>` is any of the [kinds](#the-inventory-for-an-asset-inventory), such
as `name_type` or `certificate_attribute`. A kind with no object type is
neither read nor created, and the run names the kinds left out. An object
type's number is in its address in Assets, and in its configuration.

```bash
amass reconcile -org "Example Corp" -from jira-assets
amass export inventory -org "Example Corp" -to jira-assets
amass export inventory -org "Example Corp" -to jira-assets -apply
```

`-from jira-assets` reads the objects of each mapped object type and
compares them as it compares a file. `-to jira-assets` prints the assets
the workspace has no object for and changes nothing; with `-apply` it
creates an object for each, named by the mapped attribute. It changes no
existing object and deletes none.

There are no import files of its own: Assets' importer reads the plain
inventory file and maps its columns on its own screen.

```bash
amass export inventory -org "Example Corp" -format csv -o amass-assets.csv
```

## DNS provider accounts

Amass can read the DNS zones of an Amazon Route 53, Cloudflare, Azure or
Google Cloud account, and compare the names published there with what it
found. It only reads the account: nothing in it is created or changed.

```bash
amass reconcile -d example.com -from route53
amass reconcile -d example.com -from cloudflare
amass reconcile -d example.com -from azure-dns
amass reconcile -d example.com -from google-dns
```

Each zone is compared as a domain, and every name a record is published
under as a name, with the addresses its A and AAAA records give it. So
`not_seen` names a name your account publishes that Amass never found,
and `unknown_to_inventory` a name Amass found under the subject that no
zone publishes: a name at another provider, or one left behind. What a
record points at by name, such as a CNAME's target or an MX host, is
another party's name and is not compared.

Some records are compared by name alone:

- a Route 53 or Azure alias, since its addresses are the resource's;
- a Cloudflare record that is proxied, since Cloudflare answers for it
  with its own addresses and its origin is not published.

Private zones in Route 53, Azure and Google Cloud answer only inside a
network, so they are left out, and the summary says how many.

### Set up the accounts

Give Amass credentials that can only read:

| Account | Credentials |
|---|---|
| `route53` | An IAM user or role allowed `route53:ListHostedZones` and `route53:ListResourceRecordSets` |
| `cloudflare` | An API token with Zone Read and DNS Read |
| `azure-dns` | An application (service principal) with the DNS Zone Reader role |
| `google-dns` | A service account with the DNS Reader role, and its JSON key |

```bash
amass secrets set -set export Route53 apikey
amass secrets set -set export Route53 secret
amass secrets set -set export Cloudflare apikey
amass secrets set -set export AzureDNS username
amass secrets set -set export AzureDNS secret
amass secrets set -set export GoogleDNS secret < reader-key.json
```

Each reads the value from standard input: the access key ID and the
secret access key, the API token, the application's client ID and client
secret, and the service account's JSON key.

When no Route 53 key is stored, Amass reads `AWS_ACCESS_KEY_ID`,
`AWS_SECRET_ACCESS_KEY` and `AWS_SESSION_TOKEN`, as the AWS tools do, so
the temporary credentials of a signed-in session work too. When no
Google key is stored, Amass reads the key file
`GOOGLE_APPLICATION_CREDENTIALS` names; it must be a service account's.

Azure needs the directory and the subscription the zones are in, and
Google Cloud reads the key's own project unless you name another. Each
reads every zone it can see; to read only some, name them in `zones`:

```yaml
options:
  export:
    route53:
      zones: "example.com, example.org"
    cloudflare:
      zones: "example.com"
    azure-dns:
      tenant: "00000000-0000-0000-0000-000000000000"
      subscription: "00000000-0000-0000-0000-000000000000"
    google-dns:
      project: "example-dns"
```

## Cloud accounts' public addresses

Amass can read the public IP addresses of an AWS, Azure or Google Cloud
account, and compare them with what it found. It only reads the account.

```bash
amass reconcile -org "Example Corp" -from aws-ips
amass reconcile -org "Example Corp" -from azure-ips
amass reconcile -org "Example Corp" -from google-ips
```

| Account | What is read |
|---|---|
| `aws-ips` | Elastic IPs, and the public addresses of network interfaces (instances, load balancers, NAT gateways), in every enabled region |
| `azure-ips` | Public IP addresses and public IP prefixes |
| `google-ips` | Reserved external addresses, and those of instances and external load balancers, in every region |

Every address an account lists is the subject's, wherever it is: one
Amass never found is `not_seen`, never outside the subject. The account
lists only its own addresses, so `unknown_to_inventory` also names the
subject's addresses elsewhere, such as in its own networks or another
provider's. The summary says how many addresses are held and attached to
nothing, which cost money and could be released.

Each signs in as the same provider's zones do, with the same secrets:
`Route53` for AWS, `AzureDNS` for Azure and `GoogleDNS` for Google Cloud
(see [DNS provider accounts](#dns-provider-accounts)). The credentials
need a little more to read addresses:

| Account | Also allowed |
|---|---|
| `aws-ips` | `ec2:DescribeRegions`, `ec2:DescribeAddresses` and `ec2:DescribeNetworkInterfaces` |
| `azure-ips` | The Reader role on the subscription |
| `google-ips` | The Compute Viewer role |

```yaml
options:
  export:
    aws-ips:
      regions: "us-east-1, eu-west-1"
    azure-ips:
      tenant: "00000000-0000-0000-0000-000000000000"
      subscription: "00000000-0000-0000-0000-000000000000"
    google-ips:
      project: "example-dns"
```

`regions` is optional, and AWS reads every enabled region without it.
Azure needs its `tenant` and `subscription`, and Google Cloud reads the
key's own project unless you name another.

### Names left pointing at released addresses

A DNS record that still points at an address the account has released is
dangerous: the provider gives the address to its next customer, who then
receives the name's traffic and can get certificates for it. With any of
the three accounts, `amass reconcile` also reports each address that:

- one of the subject's names points at with its own A or AAAA record,
- is in the provider's published ranges for its customers' addresses,
- and is not held by the account.

Each comes out as `unknown_to_inventory` with the reason
`dangling_address`, the names in `amass` and the provider, region and
service in `inventory`. Amass downloads the provider's published list for
the run; if it cannot, the summary says the check was not made and the
rest of the comparison stands. Addresses a CDN or another shared front
answers from are never held by an account, so they are left out.

If the subject has more than one account at the provider, an address
another account holds is reported too: read each account, and treat a
`dangling_address` as one to confirm.

## A STIX bundle, for a threat intelligence platform

```bash
amass export stix -org "Example Corp" -o example-corp.json
amass export stix -d example.com -include assets -tlp green
```

`stix` writes the subject's assets and what was found about them as one
[STIX 2.1](https://docs.oasis-open.org/cti/stix/v2.1/stix-v2.1.html) bundle,
the form threat intelligence platforms import.

| Amass | In the bundle |
|---|---|
| Host names, registered domains | `domain-name` |
| Addresses and networks | `ipv4-addr`, `ipv6-addr` |
| AS numbers | `autonomous-system` |
| Web addresses | `url` |
| Certificates, by serial number | `x509-certificate` |
| Software | `software` |
| Cloud accounts and tenants, by ID | `user-account` |
| Services and storage buckets | `infrastructure` |
| Organizations | `identity` |
| A known vulnerability | `vulnerability` |
| Every finding | `note`, about the asset it names |
| ATT&CK techniques of an attack step | `attack-pattern` |

The objects are related as Amass relates the assets:

| Relationship | Meaning |
|---|---|
| name `resolves-to` address | Where a name points |
| address or network `belongs-to` AS | The AS that announces it |
| service `consists-of` host | The name or address it listens on |
| service `consists-of` software | What a vulnerable service runs |
| software or service `has` vulnerability | A known vulnerability |
| technique `targets` vulnerability | How an attacker would use it |
| asset `related-to` organization | Who the asset is attributed to |

One `report`, named for the subject, gathers every object. Each object is
made by an `identity` named OWASP Amass.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject the bundle is about |
| `-include all`, `assets` or `findings` | What the bundle holds; `all` when not given |
| `-tlp <mark>` | The sharing mark: `white` (or `clear`), `green`, `amber`, `amber+strict`, `red` or `none` |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-to taxii` | Add the objects to a TAXII server's collection (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

What to know before you import one:

- **The sharing mark.** Every object carries a
  [Traffic Light Protocol](https://www.first.org/tlp/) mark, which a platform
  uses to decide who may see it. It is `TLP:AMBER` unless `-tlp` names
  another, because a bundle says where an organization is weak. `-tlp none`
  leaves the bundle unmarked. `clear` is written as `TLP:WHITE`, the mark the
  STIX standard defines for it. `amber+strict`, which keeps a bundle inside
  the recipient's own organization, is a mark of the newer Traffic Light
  Protocol: it is written as OASIS publishes it for STIX, and a platform
  that has not caught up may not read it.
- **No people.** Only organizations become identities. A person, a contact,
  a phone number or a street address is never written, and a finding about
  one is a note about the subject that does not name it.
- **The same thing is the same object.** An object's ID is derived from
  what it names, so a second export updates what a platform holds and does
  not add a copy. An address or a domain has the ID every STIX producer
  derives for it, so it joins what the platform already knows of it.
- **What a name points at.** An address a name resolves to that the
  subject does not hold (a provider's) is in the bundle with its AS, and
  is not attributed to the subject.
- **A partial bundle looks whole.** When a limit stops a lens early, the
  command says so on standard error.

A certificate is written by its serial number alone, and software by its
name as Amass stores it. A finding's severity, the attack step that uses
it and its fix are in the note's text.

### Add the bundle to a TAXII server

`-to taxii` adds the bundle's objects to a collection of a
[TAXII 2.1](https://docs.oasis-open.org/cti/taxii/v2.1/taxii-v2.1.html)
server, which is how many threat intelligence platforms take STIX without
a file.
Say where the server is in the
[configuration file](../configuration/index.md):

```yaml
options:
  export:
    taxii:
      url: "https://taxii.example.com/taxii2/root/"
      collection: "00000000-0000-0000-0000-000000000000"
```

`url` is the server's API root and `collection` the ID of the collection
the objects go into. Store a token, or a user name and a password:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export TAXII apikey
```

A token is sent as a bearer token. Without one, `TAXII username` and
`TAXII password` are sent as HTTP Basic credentials. The address must be
`https`.

```bash
amass export stix -org "Example Corp" -to taxii
```

The objects are sent in as many requests as the server's size limit asks
for. What is printed is what the server said became of them: how many it
stored, how many it still has pending and how many it refused, with the
reason for the first few refusals. It only adds objects: it reads none back
and deletes none. Add `-o <file>` to keep a copy of what was sent.

### Push the bundle into OpenCTI

`-to opencti` gives the bundle to an
[OpenCTI](https://github.com/OpenCTI-Platform/opencti) platform the way
its own connectors do: Amass registers as an external
import connector named OWASP Amass, then pushes the objects to the
platform's queue, a thousand at a time, and OpenCTI's workers ingest them.
Say where the platform is:

```yaml
options:
  export:
    opencti:
      url: "https://opencti.example.com"
```

Store the API token of a user allowed to use connectors, such as one with
the Connector role:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export OpenCTI apikey
```

```bash
amass export stix -org "Example Corp" -to opencti
```

Every object's ID is the same from one run to the next, so running it
again updates what OpenCTI holds rather than adding it twice. The objects
are ingested after the command returns, so it prints them as pending;
follow them in OpenCTI under the OWASP Amass connector. Amass registers
with one ID shared by every Amass; name another in `connector_id` to tell
several apart. It only adds: it reads nothing back and deletes nothing.

## A MISP event, for threat intelligence sharing

```bash
amass export misp -org "Example Corp" -o event.json
amass export misp -org "Example Corp" -to misp
```

`misp` writes the subject's assets and findings as one
[MISP](https://www.misp-project.org/) event. What it carries is the
organization's own attack surface, not indicators of compromise, so no
attribute is ever marked for detection (`to_ids` is off on every one) and
Amass never publishes the event.

| Asset | MISP attribute |
|---|---|
| A name | `hostname` |
| A domain | `domain` |
| An address or a network | `ip-dst` |
| An autonomous system | `AS` |
| A web address | `url` |
| Software, a certificate, a bucket | `text` |

A service is a `hostname|port` attribute, or an `ip-dst|port` one when its
host is an address. A finding is a `text` attribute, and a vulnerability it
rests on a `vulnerability` attribute with its CVE. People, accounts and
organizations are not written. `-include assets` or `-include findings`
writes one part alone, and `-tlp` tags the event `tlp:amber` unless you name
another mark (`none` for no tag).

### Put the event into MISP

Say where MISP is, and who the event reaches:

```yaml
options:
  export:
    misp:
      url: "https://misp.example.com"
      distribution: "0"
```

| `distribution` | Who the event reaches |
|---|---|
| `0` | Your organisation only (when not set) |
| `1` | This community |
| `2` | Connected communities |
| `3` | All communities |
| `4` | The sharing group whose ID `sharing_group` gives |

Store the API key of a user allowed to add and edit events:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export MISP apikey
```

The first run creates the subject's event and every run after updates
it: the event and each attribute keep the same ID, so what is new is
added and what MISP holds is kept. Nothing is removed. The command prints
the event's ID and how many attributes it carries; publish it from MISP
when you choose to share it. Add `-o <file>` to keep a copy of what was
sent.

## A SARIF log, for vulnerability management

```bash
amass export sarif -org "Example Corp" -o example-corp.sarif
```

`sarif` writes the findings, the same ones `amass export findings` writes,
as one [SARIF 2.1.0][sarif] log, the form vulnerability management tools
import findings in.

[sarif]: https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html

| In the log | What it is |
|---|---|
| A result | One finding about one asset |
| Its rule | The kind of finding, such as `exposure/remote_access`, or the CVE it rests on |
| Its level | `error` for high, `warning` for medium, `note` for low and info |
| Its message | What was found and the asset, in a line a tool can use as a title |
| Its location | The asset: a web address as it is, a name or address, or a service as `tcp://host:port` |
| Its fingerprint | The same in every export of the same finding about the same asset |

A rule says what the finding means: the attack step that uses it, its
ATT&CK tactic and techniques, and the fix. The run names the subject.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are written |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-to defectdojo` | Import the log into DefectDojo (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

What to know before you import one:

- **SARIF was made for source code.** A tool that shows findings on lines
  of files, as GitHub code scanning does, has nowhere to show a finding
  about a host. The log is for tools that take a finding as it is.
- **No score is made up.** A result has a numeric severity only when it
  rests on a vulnerability with a CVSS score. Otherwise it has the level
  alone, from how likely the attack rules rate an attacker to use it.
- **Vulnerable software is located where it runs.** A result about
  software names the software and is located at the host or service.
- **No people.** A finding about a person, a contact or a phone number is
  a result with no location that does not name it.

### Import the log into DefectDojo

`-to defectdojo` gives the log to [DefectDojo](https://www.defectdojo.com/),
which keeps the findings from one export to the next. Say where it is, and
which product and engagement hold the findings, in the
[configuration file](../configuration/index.md):

```yaml
options:
  export:
    defectdojo:
      url: "https://defectdojo.example.com"
      product: "Attack Surface"
      engagement: "Amass"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export DefectDojo apikey
amass export sarif -org "Example Corp" -to defectdojo
```

Each subject has a test of its own in the engagement, named for it:
`OWASP Amass: Example Corp`. The first export makes the test; each
later one is imported again into it, so DefectDojo updates the findings it
has and adds the new ones. What is printed is the test and what the import
changed.

An import adds and updates findings and does nothing else unless you allow
it:

| Setting | Meaning |
|---|---|
| `url` | Where DefectDojo is; it must be `https` |
| `product`, `engagement` | The names of the product and the engagement; both must exist |
| `close` | `"true"` lets an import close the findings Amass no longer reports |
| `create` | `"true"` lets an import make a product or an engagement that is missing |
| `product_type` | The type a product it makes is filed under |
| `environment` | The DefectDojo environment the test is given |

Things to know:

- **Low arrives as Info.** DefectDojo reads a SARIF `note` as Info, so a
  finding Amass rates low is Info there, as one it rates info is. High and
  medium arrive as High and Medium. A finding with a CVSS score takes
  DefectDojo's own severity for that score.
- **Closing is a decision.** With `close`, a finding missing from one
  export is closed. A lens that a limit stopped early reports fewer
  findings, so use `close` only where exports run to the end.
- **Nothing is sent when there is nothing.** An export with no findings
  is not imported: it would close everything where `close` is on.
- **A CVE is a vulnerability ID.** A result whose rule is a CVE gets that
  CVE as its vulnerability ID in DefectDojo.

## Alerts, for a channel or a pager

```bash
amass export alerts -org "Example Corp" -to slack
amass export alerts -org "Example Corp" -to slack -apply
```

`alerts` tells people of the findings they have not been told of before.
The first command above only prints what it would send. The second sends
it. Run it after each enumeration and a channel hears of what is new and
nothing twice.

| Destination | What is sent |
|---|---|
| `slack` | A message listing the new findings, through an incoming webhook |
| `teams` | A card listing the new findings, through a Workflows webhook |
| `pagerduty` | One event for each new finding, which PagerDuty turns into an alert |
| `webhook` | Signed JSON for an automation platform (a SOAR such as Tines, Torq or Shuffle) to act on |

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are sent |
| `-to <destination>` | `slack`, `teams`, `pagerduty` or `webhook`, or several separated by commas |
| `-apply` | Send. Without it, what would be sent is printed and nothing is sent |
| `-min-severity <severity>` | The least severe finding sent: `high` (when not given), `medium`, `low` or `info` |
| `-proposals` | Send the proposals newly awaiting review in place of a subject's findings |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

Store the destination's secret before the first `-apply`:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Slack secret
```

| Destination | Its secret |
|---|---|
| `slack` | `Slack secret`: the incoming webhook's address |
| `teams` | `Teams secret`: the Workflows webhook's address |
| `pagerduty` | `PagerDuty apikey`: the integration's routing key (Events API v2) |
| `webhook` | `Webhook secret`: the webhook's address; and `Webhook apikey`: the key requests are signed with, at least 16 characters |

A webhook's address lets anyone who has it post to the channel, so it is
stored as a secret and never written in the configuration file. Slack and
Teams have no settings at all. PagerDuty has two, both optional:

```yaml
options:
  export:
    pagerduty:
      url: "https://events.eu.pagerduty.com/v2/enqueue"
      resolve: "true"
```

`url` is for an account outside the US region. `resolve` lets a finding
that is gone resolve its alert; without it nothing is ever resolved.

### A signed webhook, for automation

`-to webhook` posts JSON to a webhook of your own, such as a Tines, Torq or
Shuffle workflow's, fifty findings a request:

```json
{
  "schema": "amass.alert/1",
  "event": "findings",
  "subject": "example.com",
  "sent_at": "2026-12-15T12:00:00Z",
  "findings": [
    {"fingerprint": "…", "severity": "high", "headline": "…",
     "title": "…", "asset": "…", "rule": "…", "fix": "…"}
  ]
}
```

A finding that is gone is told as an event `resolved`, with the
fingerprints of what went in `resolved`, so that a workflow can close what
it opened. Each request is signed, so that the workflow can tell it came
from Amass and was not replayed:

| Header | What it holds |
|---|---|
| `X-Amass-Timestamp` | When the request was made, in Unix seconds |
| `X-Amass-Signature` | `sha256=` and the hex of HMAC-SHA256, keyed with `Webhook apikey`, of the timestamp, a dot and the body |
| `X-Amass-Event` | `findings` or `resolved` |
| `X-Amass-Delivery` | The same for the same findings of the same subject, to drop a repeat |

Compute the signature over the body exactly as it arrived, compare it in
constant time, and refuse a timestamp more than a few minutes old.

How it avoids repeats, and what else to know:

- **It remembers what it sent.** What each destination was told about
  each subject is kept in `alerts.json`, beside the review journal in the
  output directory. Only you can read it, and it holds fingerprints, not
  findings. Delete it and everything is sent once more.
- **A hundred a run.** One run sends at most 100 findings, so a first run
  against a large subject does not flood a channel. The rest go with the
  next run, and the command says how many wait.
- **What is gone is forgotten.** A finding that was sent and is no longer
  reported is dropped from the memory, so it is sent again if it comes
  back. When a limit stops a lens early, nothing is taken to be gone.
- **Several destinations at once.** `-to slack,pagerduty` tells each of
  them. Each is told only what it was not told before, and remembered on
  its own, so a destination added later is sent everything once. When
  one fails, the others are still told, and the command names the one
  that failed.
- **Teams needs a Workflows webhook.** The older connector webhooks, which
  Microsoft has retired, took another format.
- **No people.** A finding about a person says how many, never who.
- **What was collected cannot write markup.** Text from the systems Amass
  observed is escaped, so it cannot mention a channel or make a link.

### New proposals

```bash
amass export alerts -proposals -to slack -apply
```

With `-proposals`, alerts tell of the proposals newly awaiting a person's
decision, most pressing first, as `amass review proposals -pending` ranks
them. No `-d` or `-org` is needed. Each proposal's severity says how pressing
it is:

| Severity | Proposals |
|---|---|
| `high` | Merges and identity corrections, which settle which organization is which |
| `medium` | Proposals that bring assets in, and proposals with a score of 0.8 or more |
| `low` | The other proposals |
| `info` | Merges the enumeration applies itself when it ends |

`-min-severity` defaults to `low` here, so the merges an enumeration applies
itself aren't sent. With PagerDuty and `resolve` on, a proposal decided
since it was sent resolves its alert. What each destination was told of
proposals is remembered apart from any subject's findings.

## Tickets, in Jira, ServiceNow, GitHub or GitLab

```bash
amass export tickets -org "Example Corp" -to jira
amass export tickets -org "Example Corp" -to jira -apply
```

`tickets` keeps one ticket for each kind of finding, and one for each
known vulnerability, listing the assets it affects. The first command
above only prints what it would do. The second does it: it creates the
tickets that are missing, and adds a comment to a ticket whose affected
assets changed.

It never edits a ticket or moves it, and it closes one only when you ask
for that: see [Closing tickets](#closing-tickets). What a person wrote in
a ticket, and what state they gave it, stay theirs.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings get tickets |
| `-to <system>` | `jira`, `servicenow`, `github` or `gitlab` |
| `-apply` | Create and comment. Without it, what would be done is printed |
| `-min-severity <severity>` | The least severe finding ticketed: `high` (when not given), `medium`, `low` or `info` |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

A ticket says what was found and for whom, its severity, the attack step
that uses it, the fix, and the affected assets. Software is listed with
where it runs. A finding about a person is counted, never named.

### Tickets in Jira

```yaml
options:
  export:
    jira:
      url: "https://example.atlassian.net"
      project: "SEC"
      issue_type: "Task"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira apikey
```

`project` is the project's key. `issue_type` is `Task` when not given. The
credentials are the Atlassian account's email address, stored as `username`,
and an API token of that account, stored as `apikey`.

For a Jira Data Center site, add `deployment: "datacenter"`:

```yaml
options:
  export:
    jira:
      url: "https://jira.example.com"
      project: "SEC"
      deployment: "datacenter"
```

Store a personal access token as `apikey`. Or, without a token, store a
username as `username` and its password as `password`. When a token is
stored, it is used. The issues and comments are written in the site's
wiki markup, with every character that markup could read as formatting,
a link or a mention written so that it shows as it is.

Each issue carries two labels: `amass`, and a key that is the ticket's
own. Amass finds a ticket by that key, so removing the label makes it
create the ticket again.

### Tickets in ServiceNow

Tickets use the instance and the credentials already set for
[ServiceNow](#servicenow), and one more setting:

```yaml
options:
  export:
    servicenow:
      url: "https://example.service-now.com"
      ticket_table: "incident"
```

```bash
amass export tickets -org "Example Corp" -to servicenow -apply
```

`ticket_table` is `incident` when not given. Each record carries the
ticket's key as its correlation ID, which is how Amass finds it again, and
changes are added as work notes. With `amass export tickets`,
`-to servicenow` means these tickets; with `amass export inventory` it
means the CMDB.

### Issues in GitHub or GitLab

```yaml
options:
  export:
    github:
      repository: "acme/security"
    gitlab:
      project: "acme/security"
```

```bash
amass export tickets -org "Example Corp" -to github -apply
amass export tickets -org "Example Corp" -to gitlab -apply
```

`repository` is the GitHub repository's owner and name, and `project` the
GitLab project's path or its number. Name `url` for GitHub Enterprise
Server (`https://<host>/api/v3`) or a GitLab instance of your own. Store a
token that can write issues: `GitHub apikey`, or `GitLab apikey` with the
`api` scope.

Each issue is labeled `amass` and with the ticket's key, which is how
Amass finds it again, open or closed; changes are added as comments. What
an issue says is escaped, so a name or a banner from the systems Amass
observed cannot mention someone, link anywhere or refer to another issue.

### Closing tickets

By default Amass never closes a ticket. To have it close a ticket whose
findings are gone, name how the system closes one:

```yaml
options:
  export:
    jira:
      close_transition: "Done"
    servicenow:
      ticket_close_state: "7"
      ticket_close_code: "Resolved"
    github:
      close: "true"
    gitlab:
      close: "true"
```

- **Jira:** `close_transition` is the transition that closes an issue,
  matched by its name or by the status it goes to. Amass looks the
  transition up first. An issue whose workflow does not offer it is left
  as it was, and the command names the transitions it does offer. It
  then comments and takes the transition. A workflow that asks for a
  field on that transition, such as a resolution, refuses it, and the
  command says what Jira answered.
- **ServiceNow:** `ticket_close_state` is the value of the record's
  `state` field that closes it: `7` is Closed and `6` is Resolved for an
  incident. `ticket_close_code` is the resolution code, when the instance
  asks for one. The work note is also written as the resolution notes,
  in the same change.
- **GitHub and GitLab:** `close: "true"` has Amass comment and close the
  issue, on GitHub as completed.

A ticket made while closing is on says that Amass closes it when it no
longer reports what it is about. A preview says which tickets it would
close. A ticket that is closed already only gets the comment.

### What to know about tickets

- **One ticket for a kind of finding.** Twenty hosts with remote access
  open are one ticket that lists twenty hosts, not twenty tickets.
- **A change is a comment.** When the affected assets change, the ticket
  gets a comment with the list as it is now. The description is left as
  it was written.
- **Gone is a comment too.** When Amass no longer reports a ticket's
  findings, it says so once in a comment, and leaves closing to you
  unless you [asked it to close](#closing-tickets). When a limit stops a
  lens early, nothing is taken to be gone.
- **A closed ticket stays closed.** If Amass still reports what a closed
  ticket is about, the command says so and does not reopen it or make
  another.
- **Fifty a run.** One run creates at most 50 tickets; the rest are
  created by the next run.
- **It asks the system first.** A ticket is created only when the system
  has none with its key, so a second machine does not make it again. What
  each ticket last said is remembered in `alerts.json`, as for
  [alerts](#alerts-for-a-channel-or-a-pager); a preview reads the system
  too, so it needs the credentials.

## Target lists, for other tools

```bash
amass export targets -d example.com > names.txt
amass export targets -d example.com -include addresses,networks -o hosts.txt
amass export targets -org "Example Corporation" -include services -since 7d
```

`amass export targets` writes what the subject holds as plain text, one
target to a line, so that a scanner, a web testing tool or a script reads
it as it is. It writes names unless `-include` asks for something else:

| `-include`  | A line                          | What is listed                |
|-------------|---------------------------------|-------------------------------|
| `names`     | `www.example.com`               | The subject's host names      |
| `addresses` | `192.0.2.10`                    | Its addresses, see below      |
| `networks`  | `192.0.2.0/24`                  | Its networks                  |
| `urls`      | `https://www.example.com/login` | Its web addresses             |
| `services`  | `www.example.com:443`           | Its TCP services, `host:port` |

Several kinds are separated by commas and written in the order you name
them, each sorted. A list never holds a person, a mail address or an
account.

- **Addresses include a provider's.** A name often points at an address
  the subject does not hold: a content delivery network's, a cloud
  provider's, a shared host's. Those are listed with the subject's own.
  `-own` leaves them out, so that the list holds only addresses the
  subject holds.
- **Services are recent ones.** A service is listed when it was last seen
  in the past 30 days. `-since` changes that (`7d`, `72h`, a date), and
  `-since all` lists every service stored. A service that is not TCP is
  left out. A line says the port was open when Amass last saw it, not
  that it is open now.
- **What was written is said apart.** How many targets of each kind were
  written, and how many were left out and why, go to standard error, so
  that the list holds targets and nothing else.
- **`-o` writes a file only you can read.** A target list says where an
  organization can be reached.

The command only reads the Asset Database and writes a list. It scans
nothing and connects to nothing.

!!! warning "A list is not permission"
    Amass cannot know what you are allowed to test. Before you aim a tool
    with a list, hold the list to what you were given permission for,
    with a scope file.

### The engagement's scope file

A scope file says what a test may touch, what it may not, and between
which dates. With `-scope`, a list holds only what the file allows:

```bash
amass export targets -d example.com -scope scope.yaml -include addresses
```

```yaml
name: Q1 external test
from: 2026-12-01
until: 2026-12-19
in:
  - example.com
  - "*.example.com"
  - 192.0.2.0/24
  - AS64496
out:
  - dev.example.com
  - 192.0.2.128/25
```

Every key is optional, though a file that says nothing is refused. An
entry of `in` or `out` is one of these:

| Entry                   | What it covers                                          |
|-------------------------|---------------------------------------------------------|
| `example.com`           | That one name, and no name under it                     |
| `*.example.com`         | Every name under it, and not `example.com` itself       |
| `192.0.2.10`            | One address, IPv4 or IPv6                               |
| `192.0.2.10-192.0.2.20` | The addresses from the first to the last, both included |
| `192.0.2.0/24`          | A network                                               |
| `AS64496`               | The addresses and networks that system announces        |

- **Out always wins.** A name an `out` entry names is left out, and so is
  a name that points at an address an `out` entry covers, whatever `in`
  says. A network is left out when any part of it is out.
- **In is exact.** When the file has `in` entries, a name is listed only
  when one names it, and an address only when one covers it. A name that
  is in does not bring the addresses it points at: a provider's address
  is listed only when the file covers it, by address, network or
  autonomous system.
- **No `in` entries means everything else.** A file with only `out`
  entries lists everything they do not cover.
- **A web address and a service follow their host.** Each is listed when
  its host name or address is.
- **The dates are enforced.** `from` and `until` are dates, read as whole
  days of the local time zone, or RFC 3339 times. Before `from` or after
  `until`, the command writes nothing and says which date stopped it.
- **A mistake is refused.** A key the file does not have, such as a
  misspelled `out`, stops the command: it is never read as no list.

With a scope, the summary on standard error names the engagement and
counts what was left out:

```text
Targets for example.com: addresses 12
Held to the scope of Q1 external test
Left out: 3 out of scope, 9 not in the scope file
```

To hold every run to one file without naming it each time, name it in the
configuration; `-scope` then names another file for one run:

```yaml
options:
  export:
    scope: "scope.yaml"
```

A path that is not absolute is beside the configuration file. This is not
the configuration's `scope` section, which says what an enumeration may
investigate. Only `amass export targets`, `nmap`, `burp`, `zap`,
`navigator` and `bloodhound` read the scope file; the other exports are
not changed by it.

### Nmap XML, for the tools that import it

```bash
amass export nmap -d example.com -o example.xml
amass export nmap -d example.com -scope scope.yaml -own -since 7d
```

Tools that keep a test's hosts and services, and many reporting tools,
import Nmap's XML output. `amass export nmap` writes the subject's TCP
services in that format: each address as a host, the names that point at
it, and its open ports with the kind of service and the software
identified, when Amass knows them.

- **Nothing is scanned.** A port is written as open because it was open
  when Amass last saw it, in the past 30 days unless `-since` says
  otherwise. Scan again before you rely on it.
- **A service is listed under an address.** The format has no host
  without one. A service seen through a name is listed under each
  address the name points at, since which of them answered is not
  stored. A service on a name with no known address is left out and
  counted.
- **A provider's addresses are included.** A name that points at a
  content delivery network puts that network's address in the file.
  `-own` keeps only the addresses the subject holds, and a scope file
  keeps only those it covers.
- **The file says who wrote it.** The format allows no scanner to be
  named but `nmap`. A comment in the file's first lines, its `args` and
  its summary say that Amass wrote it and that nothing was scanned.

A sample of what the command writes validates against Nmap's own
definition of the format. A tool that reads the file shows its hosts as
coming from an Nmap run.

### A Burp scope and a ZAP context

```bash
amass export burp -d example.com -scope scope.yaml -o burp-scope.json
amass export zap -d example.com -scope scope.yaml -o example.context
```

`amass export burp` writes the subject's names as the target scope of a
Burp Suite project, a settings file to load from Burp's settings.
`amass export zap` writes them as a ZAP context file to import.

- **One rule for each name.** A rule matches that host and no other, on
  any protocol, port and path. A name Amass does not hold is not in
  scope: a subdomain you meet while browsing stays out until you export
  again.
- **`-include names,addresses` adds addresses.** Each is a rule of its
  own. `-own` leaves out a provider's.
- **The scope file's `out` entries are exclude rules.** A name, every
  name under one and an address are written for both tools, and an IPv4
  network for Burp. A tool has no rule for the rest, such as an
  autonomous system; the command says how many. What they put out is
  not included either way, since only allowed names are written.
- **Loading changes only the scope.** The Burp file holds a project's
  target scope and nothing else, with advanced scope control on. The
  ZAP context is named `OWASP Amass:` and the subject; ZAP refuses a
  second context of the same name, so remove the old one first.

These two files follow what each tool saves itself. They have not been
loaded into Burp or ZAP by the Amass project's tests, so check the scope
a tool shows after loading one.

### Wordlists, for the tools that guess

```bash
amass export wordlist -d example.com -o labels.txt
amass export wordlist -d example.com -include paths -o paths.txt
```

`amass export wordlist` writes the words a subject already uses, a word
to a line, the most used first. Give them to a tool that guesses names
or pages, alone or with a general wordlist of your own.

| `-include` | The words                                      | For        |
|------------|------------------------------------------------|------------|
| `labels`   | The labels of its names before its domains: `vpn`, `dev`, `portal` | Guessing more names |
| `paths`    | The segments of the paths of its web addresses: `admin`, `api`, `v2` | Guessing more pages |

- **Labels are the default.** `-include labels,paths` writes both, the
  labels first.
- **Only the subject's own words are written.** Nothing is added or
  combined: a word appears once, however often it is used.
- **What is not a word is left out:** a number alone, a long run of
  hexadecimal digits such as an ID, a word with a space, and a word
  longer than 64 characters.
- **No word that may name a person is written.** A segment after
  `/users/`, `/people/`, `/author/`, `/profile/`, `/team/` and the like,
  or one that begins with `~` or holds an `@`, is left out and counted.
- **A scope applies.** With `-scope`, a name or a web address the scope
  does not allow gives no words.

## An ATT&CK Navigator layer

```bash
amass export navigator -d example.com -o example-layer.json
amass export navigator -org "Example Corporation" -scope scope.yaml
```

Every finding carries the MITRE ATT&CK techniques of the attack step that
uses it. `amass export navigator` writes them as a layer for the
[ATT&CK Navigator](https://mitre-attack.github.io/attack-navigator/): open
the Navigator, choose to open an existing layer, and upload the file.

- **A technique is there because of a finding.** The layer holds the
  techniques that what Amass found opens up, and no others. Nothing was
  attacked: it shows what an attacker could do, not what one did.
- **The score is the most severe finding.** 4 is high, 3 medium, 2 low
  and 1 info, and the colours run from yellow to red. The legend says
  so.
- **The comment says why.** Each kind of finding has a line with its
  severity and how many assets it is about, the first ten named. People
  are counted and never named.
- **Entries name no tactic.** The Navigator shows each technique under
  every tactic it belongs to in the version of ATT&CK it has loaded.
  ATT&CK renames tactics and moves techniques between versions, and an
  entry under a tactic its technique has left would not be shown.
- **A retired technique is not shown.** If ATT&CK has withdrawn a
  technique since Amass's rules were written, the Navigator leaves its
  entry out.
- **A scope applies to findings.** With `-scope`, a finding about a host
  the scope does not allow is left out and counted. A finding about no
  host, such as a count of people, is kept.

The layer is written in layer format 4.5 for the enterprise matrix.

## A BloodHound graph

```bash
amass export bloodhound -d example.com -o example-graph.json
amass export bloodhound -d example.com -include assets -scope scope.yaml
```

BloodHound ingests graphs from sources other than Active Directory.
`amass export bloodhound` writes the subject's outside as one: upload the
file where you upload collected data.

| Node                     | What it is                                  |
|--------------------------|---------------------------------------------|
| `Amass_Subject`          | The domain or organization asked about      |
| `Amass_Name`             | A host name; `held` says whether it is its own |
| `Amass_Address`          | An address; `held` says whether it is its own |
| `Amass_Network`          | A network the subject holds                 |
| `Amass_AutonomousSystem` | The system that announces a network or an address |
| `Amass_Service`          | A TCP service, as `host:port`               |
| `Amass_Finding`          | Something found, with its severity and fix  |

| Edge                | From, to                                         |
|---------------------|--------------------------------------------------|
| `Amass_Holds`       | The subject, to what it holds                    |
| `Amass_ResolvesTo`  | A name, to an address it points at               |
| `Amass_InNetwork`   | An address, to the subject's network it is in    |
| `Amass_AnnouncedBy` | A network or an address, to its autonomous system |
| `Amass_Exposes`     | A name or an address, to a service on it         |
| `Amass_Affects`     | A finding, to the service, host or subject it is about |
| `Amass_HasFinding`  | The service, host or subject, to its finding     |

- **Paths need the extension definition.** Without it, BloodHound shows
  the nodes and answers Cypher queries about them, such as
  `MATCH p=(:Amass_Finding)-[:Amass_Affects]->() RETURN p`, but does not
  find paths through them. See below.
- **Every node carries the kind `Amass`.** BloodHound registers it as the
  source of the data, so `MATCH (n:Amass) RETURN n` finds everything this
  export gave it, and BloodHound's database management can remove it.
- **`-include` narrows it.** `assets` leaves the findings out;
  `findings` holds the findings and only the assets they are about. With
  neither, the graph holds both.
- **A provider's address is in the graph, marked.** An address a name
  points at that the subject does not hold has `held` set to false and
  no `Amass_Holds` edge. `-own` leaves such addresses out, and a finding
  about one is then on the subject.
- **A finding can bring another party's name.** A finding about a name
  the subject does not hold, such as a look-alike domain, puts that name
  in the graph with `held` set to false and no `Amass_Holds` edge. To
  see only the subject's own, ask for `held` true:
  `MATCH (n:Amass_Name) WHERE n.held = true RETURN n`.
- **Services are recent ones**, as in a target list: seen in the past 30
  days unless `-since` says otherwise.
- **A scope applies to nodes and findings.** With `-scope`, a name, an
  address, a network or a service the scope does not allow is no node,
  and a finding about one is left out.
- **Node IDs are hashes.** BloodHound allows no colon in an ID, and an
  address or a service has them. The same asset has the same ID in
  every export.
- **No person is a node.** Findings about people carry a count.

A sample of what the command writes validates against the schemas in
BloodHound's own source. It has not been uploaded to a BloodHound by the
Amass project's tests, so look at what arrives after your first upload.

### Find paths: the extension definition

```bash
amass export bloodhound -definition -o amass-extension.json
```

BloodHound finds paths through a graph once an extension definition for
it is installed. `-definition` writes Amass's; it is the same for every
subject, so it takes no `-d` or `-org` and reads no database. An
administrator installs it once, on BloodHound's OpenGraph Management
page, before or after the graphs are uploaded. A BloodHound that manages
extensions is needed: BloodHound Community Edition 9 or later.

- **A path follows four edges:** `Amass_Holds`, `Amass_ResolvesTo`,
  `Amass_Exposes` and `Amass_HasFinding`. So a path runs from the
  subject to a name, to an address, to a service on it, and to a finding
  there. `Amass_InNetwork`, `Amass_AnnouncedBy` and `Amass_Affects` say
  where something is or what a finding is about, and a path does not
  follow them.
- **Each kind of node has a panel** showing its severity and fix, or
  whether the subject holds it and when Amass last saw it.
- **It adds saved queries** under OWASP Amass: high-severity findings,
  the paths from the subject to them, known exploited vulnerabilities,
  exposed services, and the names and addresses the subject does not
  hold.
- **`Amass_HasFinding` is written into the graph file only.** Nothing is
  added to the Asset Database.

## Findings, for a pentest report

```bash
amass export sysreptor -d example.com -o findings.json
amass export sysreptor -d example.com -min-severity medium
amass export sysreptor -d example.com -to sysreptor
amass export sysreptor -d example.com -to sysreptor -apply
```

`amass export sysreptor` writes the findings as
[SysReptor](https://docs.sysreptor.com/) takes them. A report says a
problem once, so there is one finding for each kind of finding and each
known vulnerability, listing every asset it affects, and not one for each
asset.

| Field                 | What Amass writes                             |
|-----------------------|-----------------------------------------------|
| `title`               | What was found; a vulnerability's ID comes first |
| `severity`            | `high`, `medium`, `low` or `info`             |
| `summary`             | The subject, that it was seen from outside and not tested, and how many assets |
| `description`         | The detail, the attack step, the ATT&CK tactic and techniques, and the finding's key |
| `recommendation`      | The fix                                       |
| `affected_components` | The assets, up to 200 by name                 |
| `references`          | The CVE's record and the ATT&CK techniques    |

- **Every finding is written** unless `-min-severity` leaves out the less
  severe.
- **No CVSS vector is written.** Amass has none and does not make one up.
  A SysReptor design that rates findings by CVSS shows these as
  informational until a tester scores them; a design that rates by
  severity shows the severity above.
- **The severity is not a measured risk.** It is how likely the attack
  rules rate an attacker to use the finding. Nothing was tested.
- **A scope applies.** With `-scope`, a finding about a host the scope
  does not allow is left out and counted.
- **People are counted, never named.**

The file is the list SysReptor's own command line reads:

```bash
amass export sysreptor -d example.com | reptor finding
```

### Add the findings to a SysReptor project

`-to sysreptor` adds the findings to a project itself. Say where
SysReptor is and which project, in the
[configuration file](../configuration/index.md). The project's ID is the
last part of the project's address in SysReptor.

```yaml
options:
  export:
    sysreptor:
      url: "https://sysreptor.example.com"
      project: "00000000-0000-0000-0000-000000000000"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export SysReptor apikey
amass export sysreptor -d example.com -to sysreptor
amass export sysreptor -d example.com -to sysreptor -apply
```

The secret is an API token of a user who is a member of the project.

- **Without `-apply` nothing is added.** The run reads the project and
  prints what it would add.
- **It only adds.** A finding the project already holds is left as it
  is, whatever a tester made of it. Nothing is updated, moved or deleted.
- **A finding is known by its key.** The last line of its description is
  `Amass key: amass-...`. Keep that line: a finding without it is added
  again by the next run.
- **When what is affected changes, you are told.** If a finding in the
  project lists other affected components than Amass reports now, the
  run says so and changes nothing. Update the finding yourself.
- **A field the design lacks is dropped.** SysReptor keeps the fields the
  project's design has.

What is written follows the fields of SysReptor's command line and API.
It has not been loaded into a SysReptor by the Amass project's tests, so
look at the first findings you add.

### A CSV for Faraday

```bash
amass export faraday -d example.com -o findings.csv
amass export faraday -d example.com -min-severity medium
```

[Faraday](https://faradaysec.com/) keeps a vulnerability on the host or
the service it is about. So `amass export faraday` writes a row for each
finding, on its host, and not one for each kind of finding: Faraday
groups vulnerabilities of the same name itself. Import the file where you
add vulnerabilities in Faraday.

| Column                            | What Amass writes                  |
|-----------------------------------|------------------------------------|
| `target`, `hostnames`             | The host, as the finding names it: a name or an address |
| `port`, `protocol`, `service_name` | The service, when the finding is about one; its name is `unknown` |
| `name`                            | What was found; a vulnerability's ID comes first |
| `desc`                            | The detail, the attack step, the ATT&CK tactic and techniques, and that it was not tested |
| `severity`                        | `high`, `med`, `low` or `info`     |
| `resolution`                      | The fix                            |
| `refs`, `cve`                     | The CVE and its record, and the ATT&CK techniques |
| `external_id`                     | The finding's ID in Amass, the same in every export |
| `status`, `confirmed`, `tags`     | `open`, `False` and `amass`        |

- **A finding about no host is left out and counted.** Faraday has no
  place for one, such as a count of people. The SysReptor file and
  `amass export findings` carry those.
- **Nothing is marked confirmed, and no CVSS score is written.** Amass
  tests nothing and has no score.
- **`-min-severity` and `-scope` apply**, as for SysReptor.
- **People are counted, never named.**

Faraday's own importer reads a sample of this file into exactly the
hosts, services and vulnerabilities that `-to faraday` sends. No Faraday
server took part in the Amass project's tests, so look at the first
import.

### Send the findings to a Faraday workspace

`-to faraday` sends the same hosts, services and vulnerabilities to a
workspace over Faraday's API, as Faraday's own command line does. Say
where Faraday is and which workspace, in the
[configuration file](../configuration/index.md):

```yaml
options:
  export:
    faraday:
      url: "https://faraday.example.com"
      workspace: "q1_external"
```

```bash
read -r V && printf '%s' "$V" | \
  amass secrets set -set export Faraday username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Faraday password
amass export faraday -d example.com -to faraday
amass export faraday -d example.com -to faraday -apply
```

- **Without `-apply` nothing is sent.** The run signs in, checks that
  the workspace is there, and prints what it would send.
- **Faraday takes it as an import**, as it takes any tool's report. It
  creates the hosts, services and vulnerabilities it does not hold.
- **A vulnerability it already holds is kept**, with what an import
  always does to one: its last detection is refreshed, one that was
  closed is opened again unless it is marked a false positive, and its
  custom fields are replaced. Nothing is closed and nothing is deleted.
- **Faraday knows a vulnerability by its name, its description and its
  host or service.** If you change the name or the description in
  Faraday, the next run creates it again.
- **The import runs in the background.** The run prints the number
  Faraday gave it, not what it created.
- **The account signs in with a user name and a password.** Faraday's
  API has no long-lived key, so both are stored, encrypted, as secrets.
  An account that needs a second factor cannot be used.

## Charts, for a report or a ticket { #charts }

```bash
amass export chart -d example.com -kind ports -o ports.svg
amass export chart -org "Acme Holdings" -kind concentration -o reliance.png -scheme light
```

`amass export chart` draws what the lenses find as a picture to keep, attach
to a ticket or put in a report: PNG, SVG or PDF, by the file's extension, in
the explorer's colour schemes (`-scheme dark`, the control room and the
default, `graphite` or `light`). Without `-o` it writes a PNG to standard
output. Your assistant draws the same charts with the `chart` tool and shows
the picture, and the explorer draws them too, from its Chart menu. The
explorer also draws two charts only it shows: the ports each host offers
services on (`hosts`), and when each certificate expires (`expiry`).

In the explorer, a chart points into the graph. Click a bar, a cell, a
dot, a tile of the treemap or a node of the hosting flow, or a row's label:

- What stands for one asset is selected in the drawing, with its details
  on the right.
- What stands for several is lit in the drawing, with the rest dimmed, and
  listed on the right. Each one in the list opens its details.
- Assets that aren't drawn yet are brought in with their relations to what
  is drawn, at most 50 for one click. The list says how many were left out.
  A service linked to nothing drawn comes with the address or name it runs
  on, so it's never drawn on its own.

Selecting an asset in the drawing also lights the marks that count it in
the open chart. A bar of reliance on one provider stands for no assets, so
clicking it does nothing.

| `-kind` | What it draws |
| :--- | :--- |
| `types` | The assets it controls, by type, in the explorer's type colours |
| `ports` | Its services by port |
| `products` | The software its services run |
| `certs` | Certificate findings: expired, expiring, weak and the rest |
| `issuers` | The certificate authorities its certificates come from |
| `concentration` | Its largest provider's share for DNS, registration, certificates, hosting and mail |
| `changes` | Assets first stored, and not seen, in the changes window, by type |

A chart of counts shows the 15 largest. A chart drawn from part of what the
lens would read says so under its title.

## Send the records to a SIEM

`-to` sends the records to Splunk, Elastic or Microsoft Sentinel itself, with
no forwarder in between:

```bash
amass export findings -d example.com -to splunk
amass export changes -d example.com -since 7d -to splunk
```

The records are sent, not printed; what is printed is how many the system
took. Add `-o` to keep a file of them as well. They are sent 200 at a time,
and a refusal stops the run and says how many were taken before it.

Each system is set up in two places. Where it is goes in the
[configuration file](../configuration/index.md), under `options`:

```yaml
options:
  export:
    splunk:
      url: "https://splunk.example.com:8088"
      index: "security"
    elastic:
      url: "https://elastic.example.com:9200"
      index: "amass-findings"
    sentinel:
      endpoint: "https://example.eastus-1.ingest.monitor.azure.com"
      rule: "dcr-00000000000000000000000000000000"
      stream: "Custom-AmassFindings_CL"
      tenant: "00000000-0000-0000-0000-000000000000"
      client_id: "00000000-0000-0000-0000-000000000000"
```

Its token or key never goes in that file: Amass refuses a configuration that
holds one. It is kept encrypted in the Asset Database, in a credential set
named `export`, apart from the
[data source keys](../configuration/data_sources.md) an enumeration is given:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set -set export Splunk apikey
```

| System | Settings | Secret |
|---|---|---|
| `splunk` | url; optional index, sourcetype | `Splunk apikey` |
| `elastic` | url; optional index | `Elastic apikey` |
| `sentinel` | endpoint, rule, stream, tenant, client_id | `Sentinel secret` |

Each other kind of record is kept apart from findings, with settings of its
own. For changes:

| System | Changes go to | Setting to change it |
|---|---|---|
| `splunk` | the same index, source type `amass:change` | `changes_sourcetype` |
| `elastic` | the index `amass-changes` | `changes_index` |
| `sentinel` | nowhere until a stream is named | `changes_stream` |

Sentinel needs `changes_stream` because a stream feeds one table, and the
records have different columns. Differences and assets work the same way,
with `differences_` and `assets_` in place of `changes_`
(`amass:difference`, `amass-differences`, `differences_stream`, and
`amass:asset`, `amass-assets`, `assets_stream`).

- **Splunk** takes the records at its HTTP Event Collector. `url` is the
  collector's address and the secret is the collector's token. The source
  type is `amass:finding` unless you name another.
- **Elastic** takes them through its bulk API into the index or data stream
  named, `amass-findings` when none is. The secret is an API key, in the
  encoded form Elastic shows when it makes one. Each document also carries
  `@timestamp`.
- **Microsoft Sentinel** takes them through the Azure Monitor Logs Ingestion
  API. You need a data collection rule with a stream for a custom table, and
  an application registered in Microsoft Entra ID that holds the Monitoring
  Metrics Publisher role on that rule. `endpoint` is the rule's logs ingestion
  endpoint (or a data collection endpoint), `rule` its immutable ID, `stream`
  the stream's name, `tenant` and `client_id` the application's; the secret is
  the application's client secret. Each row also carries `TimeGenerated`.
  In a cloud other than Azure's public one, also set `authority` (where the
  application signs in) and `scope` (the token's audience followed by
  `/.default`), as Microsoft documents them for that cloud.

An address must begin with `https://`, so that a token is never sent
unprotected; only an address on the same machine may be plain `http://`.
Without the encrypted store, the secret can be given in the environment
instead, as `AMASS_SECRET_SPLUNK_APIKEY`, `AMASS_SECRET_ELASTIC_APIKEY` or
`AMASS_SECRET_SENTINEL_SECRET`.

!!! warning "Keep the output private"
    The records say where an organization is weak. A file written with `-o`
    can be read only by you; treat what you forward the same way.

## Through an assistant

An assistant connected to the [MCP server](../ai/index.md) can ask for the
same records with the `export_findings`, `export_changes` and
`export_inventory` tools, to list or count them or to put them in a ticket
or a report, and for the bundle with `export_stix`. Each gives 100 records
or objects unless the assistant asks for more (at most 500) and says how
many there are in all. `export_findings` gives the most severe first, and
`min_severity` leaves out the less severe; `export_changes` takes
`since_days`; `export_inventory` takes a `kind`, such as `certificate` or
`service`, and counts what is held of every kind. `export_stix` takes
`include` and `tlp` as the command does: a bundle it had to cut short is
not whole, and it says so. There is no tool for `sarif`: `export_findings`
gives an assistant the same findings. There is none for `alerts` or
`tickets` either: telling people is yours to do.

An assistant can also ask for what aims other tools at a subject:

| Tool                | What it gives                                   |
|---------------------|-------------------------------------------------|
| `export_targets`    | A target list, or with `format` an Nmap XML file, a Burp scope or a ZAP context |
| `export_navigator`  | The ATT&CK Navigator layer                      |
| `export_bloodhound` | The BloodHound graph                            |
| `export_report`     | The findings for a report tool; `tool` is `sysreptor` or `faraday` |
| `export_wordlist`   | A wordlist; `include` is `labels`, `paths` or both |

Each answers with a short summary and then the file, exactly as the
command of the same name writes it. `export_targets` and
`export_bloodhound` take `include`, `own` and `since_days` as the
commands take `-include`, `-own` and `-since`; `any_age` keeps every
service, as `-since all` does. `export_report` takes `min_severity`. It
gives the file only: giving findings to SysReptor or Faraday stays with
you, `-to` and `-apply`.

- **The scope file holds these tools too.** They are held to the scope
  file named in the configuration, as the commands are, and an
  engagement outside its dates is refused. The scope is read again for
  every answer, so a change to the file takes effect at once.
- **An assistant cannot choose the scope.** The tools take no scope
  file: only the one you configured counts.
- **With no scope file, nothing limits the answer.** The summary says
  so, and the assistant is told to tell you.
- **A file too large for an answer is not given in part.** The summary
  says how to ask for less, or to run the command yourself.

The tools only read: they cannot send records to a SIEM, add a bundle to a
TAXII server, scan a target or send anything anywhere else. That stays
with `amass export` and `-to`, which you run. There is no tool for
`amass reconcile`, which compares with a file on your own disk, or a
system or an account read with your own credentials.

With the Compose stack, the `export` service writes to standard output, or
sends with `-to` once the system is in `config/config.yaml` and its secret is
stored:

```bash
docker compose run --rm export findings -d example.com > findings.jsonl
docker compose run --rm -T secrets set -set export Splunk apikey < hec.token
docker compose run --rm export findings -d example.com -to splunk
```

A bundle or a SARIF log is written the same way, and sent once `taxii` or
`defectdojo` is in `config/config.yaml` and its secret is stored:

```bash
docker compose run --rm export stix -d example.com > example.json
docker compose run --rm -T secrets set -set export TAXII apikey < taxii.token
docker compose run --rm export stix -d example.com -to taxii
docker compose run --rm export sarif -d example.com > example.sarif
docker compose run --rm -T secrets set -set export Slack secret < slack.hook
docker compose run --rm export alerts -d example.com -to slack -apply
```

With the stack, what alerts were sent is remembered in its `data`
directory.

A target list, an Nmap file, a Burp scope, a ZAP context, a Navigator
layer and a BloodHound graph are written to standard output. Run them with
`-T`, so that the summary on standard error stays out of the file:

```bash
docker compose run --rm -T export targets -d example.com > names.txt
docker compose run --rm -T export nmap -d example.com > example.xml
docker compose run --rm -T export burp -d example.com > burp-scope.json
docker compose run --rm -T export navigator -d example.com > layer.json
docker compose run --rm -T export bloodhound -d example.com > graph.json
docker compose run --rm -T export wordlist -d example.com > labels.txt
docker compose run --rm -T export sysreptor -d example.com > findings.json
```

Findings are added to a SysReptor project once `sysreptor` is in
`config/config.yaml` and its token is stored:

```bash
docker compose run --rm -T secrets set -set export SysReptor apikey < sr.token
docker compose run --rm export sysreptor -d example.com -to sysreptor -apply
```

For Faraday, write the CSV, or send it once `faraday` is in
`config/config.yaml` and its account is stored:

```bash
docker compose run --rm -T export faraday -d example.com > findings.csv
docker compose run --rm -T secrets set -set export Faraday username < fd.user
docker compose run --rm -T secrets set -set export Faraday password < fd.pass
docker compose run --rm export faraday -d example.com -to faraday -apply
```

The `export-files` service writes into the stack's `output` folder
instead, for the tools on the same machine: `-o` names the file there.
[Amass on Kali Linux](../guides/kali.md) shows it with Kali's tools:

```bash
docker compose run --rm export-files nmap -d example.com -o example.xml
```

Put the scope file in the stack's `config` directory, beside
`config.yaml`, and name it there as `scope: "scope.yaml"`, or for one run
with `-scope /.config/amass/scope.yaml`.

For `reconcile`, put the inventory file in the stack's `data` directory,
which the service reads as `/amass-data`:

```bash
docker compose run --rm export reconcile -d example.com \
  -inventory /amass-data/cmdb.csv
```
