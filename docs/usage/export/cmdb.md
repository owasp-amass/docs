# NetBox, ServiceNow and Jira Assets

Reconcile with NetBox, ServiceNow or Jira Service Management Assets,
write files for their import, and put into them what they lack.

## NetBox

Amass can read a NetBox instance as the inventory to reconcile with, and
can put what it holds into NetBox. NetBox has a place for addresses,
networks and autonomous systems. It keeps a host name only as the DNS name
of an address, so a name goes in with the address it points at; the other
kinds, apps among them, are not written.

Say where NetBox is in the [configuration file](../../configuration/index.md),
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
| `ticket_table` | The table [tickets](tickets.md#tickets-in-servicenow) are kept in | `incident` |
| `ticket_close_state` | The state a ticket whose findings are gone is closed with | none: never closed |
| `ticket_close_code` | The resolution code it is closed with | none |

Set a class to `none` to leave that kind out. The other kinds, apps among
them, are compared but never created.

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

`<kind>` is any of the
[kinds](inventory.md#the-inventory-for-an-asset-inventory), such as
`name_type` or `certificate_attribute`. A kind with no object type is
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

See [Exports](../export.md) for the other systems Amass works with.
