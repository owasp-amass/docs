# :simple-owasp: CloudResource

The **CloudResource** asset type in the [OWASP](https://owasp.org)
[Open Asset Model](https://github.com/owasp-amass/open-asset-model) (OAM)
represents a resource addressed by name at a cloud provider, rather than a
service listening on a host port: a storage bucket at Amazon S3, Google Cloud
Storage or Azure Blob, and equally a function URL, a container registry, a
queue or a key vault.

- **Definition:** A `CloudResource` is identified by its service and its name
  there (e.g., `s3:example-public`), with the provider that operates the
  service and the latest observation of whether the resource exists and is
  public.

- **Purpose:** Cloud resources hold some of an organization's most sensitive
  exposed data, and one that a DNS name still points to after it was deleted
  can be claimed by anyone, which is a subdomain takeover. Modeling them as
  assets connects the names an organization controls to what they reach.

- **Design Choice:** One type covers every kind of cloud resource, and
  `service` says which kind it is, so a new kind needs no new asset type. The
  same resource may be reached through several host names; its identity is the
  service and its name there, not any one endpoint. `exists` and `public` hold
  the latest observation, since a resource can be deleted or made private; a
  later sighting replaces them.

!!! note "What Amass collects today"
    Amass stores the storage buckets that the footprint's names resolve to.
    The other kinds are ones the model has room for.

## :material-cloud-outline: CloudResource Attributes

| Attributes       | Type      | Required   | Description  |
| :--------------: | :-------: | :--------: | :----------- |
| `unique_id` | string | :material-check-decagram: | `"<service>:<name>"`, e.g. `s3:example-public` |
| `name` | string | :material-check-decagram: | The resource's name at the service, such as a bucket's name |
| `provider` | string | :material-check-decagram: | The cloud provider, e.g. `Amazon Web Services`, `Google Cloud`, `Microsoft Azure` |
| `service` | string | :material-checkbox-blank-circle-outline: | The provider's service: `s3`, `gcs` or `azure-blob` for a storage bucket |
| `exists` | boolean | :material-check-decagram: | Whether the resource was found at the provider; `false` means it is claimable |
| `public` | boolean | :material-check-decagram: | Whether anyone may read or list it |

## :material-cloud-outline: CloudResource Properties

| Property Type       | Property Name       | Description   |
| :-----------------: | :-----------------: | :------------ |
| [`SimpleProperty`](../properties/simple_property.md) | `last_monitored` | Tracks when a data source was last queried regarding this CloudResource |
| [`SourceProperty`](../properties/source_property.md) | Source Plugin Name | Indicates that the specified data source discovered this CloudResource |

## :material-cloud-outline: CloudResource Outgoing Relations

```mermaid
graph TD
resource["CloudResource (e.g. s3:example-public)"]
org["Organization (e.g. Amazon Web Services)"]
provider@{ shape: braces, label: "provider" }
resource --o provider
provider --> org
```

---

| Relation Type       | Relation Label     | Target Assets    | Description   |
| :-----------------: | :----------------: | :--------------: | :------------ |
| [`SimpleRelation`](../relations/simple_relation.md) | `provider` | [`Organization`](./organization.md) | The cloud provider that operates the service |

A cloud resource is reached from the [`FQDN`](./fqdn.md) that resolves to it,
through the `cloud_resource` relation.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
