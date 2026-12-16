# Cloud and DNS accounts

Compare what was found with the zones in your DNS provider accounts and
the public addresses of your cloud accounts.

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

See [Exports](../export.md) for the other systems Amass works with.
