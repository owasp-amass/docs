# :simple-owasp: URL

The `URL` asset type is part of the [OWASP](https://owasp.org)
[Open Asset Model](https://github.com/owasp-amass/open-asset-model) (OAM) and
represents a fully qualified web resource identifier. This asset captures
essential information about a Uniform Resource Locator, including its structure,
classification, and the context in which it was discovered or used.

URLs are a central component in external-attack surface assessments, as they
often map directly to web applications, APIs, or other internet-facing services.
Modeling URLs as first-class assets enables automated analysis, correlation with
certificates, subdomain enumeration, and vulnerability scanning workflows.

Each `URL` asset includes the following attributes:

- **Raw URL** - The raw and unprocessed URL originally collected.
- **Scheme** – The protocol used (e.g., `http`, `https`).
- **Username** - The username used in HTTP basic authentication.
- **Password** - The password used in HTTP basic authentication.
- **Host** – The domain or IP address portion (e.g., `example.com`).
- **Port** – Optional—explicit port if non-standard (e.g., `8080`).
- **Path** – The resource path on the host (e.g., `/login`).
- **Options** – Extra options used while connecting.
- **Fragment** – Optional—anchor reference within the resource (e.g., `#section`).

By representing URLs with a dedicated asset structure, OAM supports detailed
analysis of web-facing infrastructure—like identifying TLS mismatches, linking
subdomains to specific applications, flagging hosts with dynamic or query-based
endpoints, and auditing for insecure or deprecated schemes.

This asset type plays a key role in workflows such as subdomain takeover
detection, API fingerprinting, redirect chain mapping, and vulnerability
assessment pipelines.

## :octicons-browser-24: URL Attributes

| Attributes       | Type   | Required | Description |
|------------------|--------|----------|-------------|
| `url`            | string | :material-check-decagram: | The raw and unprocessed URL originally collected |
| `scheme`         | string | :material-check-decagram: | Protocol used in the URL (e.g., `http`, `https`) |
| `username`       | string | :material-checkbox-blank-circle-outline: | The username used in HTTP basic authentication |
| `password`       | string | :material-checkbox-blank-circle-outline: | The password used in HTTP basic authentication |
| `host`           | string | :material-check-decagram: | Domain name or IP address (e.g., `example.com`) |
| `port`           | number | :material-checkbox-blank-circle-outline: | Optional non-standard port (e.g., `8443`) |
| `path`           | string | :material-checkbox-blank-circle-outline: | The URL path component (e.g., `/admin`) |
| `options`        | string | :material-checkbox-blank-circle-outline: | Extra options used while connecting |
| `fragment`       | string | :material-checkbox-blank-circle-outline: | Optional fragment identifier (e.g., `#section`) |

## :octicons-browser-24: URL Properties

| Property Type       | Property Name       | Description   |
| :-----------------: | :-----------------: | :------------ |
| [`SimpleProperty`](../properties/simple_property.md) | `last_monitored` | Tracks when a data source was last queried regarding this URL |
| [`SourceProperty`](../properties/source_property.md) | Source Plugin Name | Indicates that the specified data source discovered this URL |
| [`HTTPResponseProperty`](../properties/http_response_property.md) | `http_response` | The status and response headers a web server answered a request for this URL with |

## :octicons-browser-24: URL Outgoing Relations

```mermaid
graph TD
url["URL"]
fqdn["FQDN (e.g. example.com)"]
domain@{ shape: braces, label: "domain" }
url --o domain
domain --> fqdn

ipaddr["IPAddress"]
address@{ shape: braces, label: "ip_address" }
url --o address
address --> ipaddr

service["Service"]
port@{ shape: braces, label: "port" }
url --o port
port --> service

file["File"]
filerel@{ shape: braces, label: "file" }
url --o filerel
filerel --> file

fp["Identifier (e.g. analytics ID)"]
fpRel@{ shape: braces, label: "fingerprint" }
url --o fpRel
fpRel --> fp

cr["ContactRecord"]
crRel@{ shape: braces, label: "contact" }
url --o crRel
crRel --> cr

linked["URL (sitemap, page or path)"]
smRel@{ shape: braces, label: "sitemap" }
url --o smRel
smRel --> linked
pageRel@{ shape: braces, label: "page" }
url --o pageRel
pageRel --> linked
disRel@{ shape: braces, label: "disallowed" }
url --o disRel
disRel --> linked

origin["FQDN (allowed origin)"]
aoRel@{ shape: braces, label: "allowed_origin" }
url --o aoRel
aoRel --> origin

delegate["FQDN (delegated host)"]
dlRel@{ shape: braces, label: "delegate" }
url --o dlRel
dlRel --> delegate

signin["FQDN (sign-in site)"]
scRel@{ shape: braces, label: "shares_credentials" }
url --o scRel
scRel --> signin

target["URL (redirect target)"]
rdRel@{ shape: braces, label: "redirects_to" }
url --o rdRel
rdRel --> target

vendor["Organization (subprocessor)"]
spRel@{ shape: braces, label: "subprocessor" }
url --o spRel
spRel --> vendor
```

---

| Relation Type       | Relation Label     | Target Assets    | Description   |
| :-----------------: | :----------------: | :--------------: | :------------ |
| [`SimpleRelation`](../relations/simple_relation.md) | `domain` | [`FQDN`](./fqdn.md) | Links the URL to the domain name equal to the `host` attribute |
| [`SimpleRelation`](../relations/simple_relation.md) | `ip_address` | [`IPAddress`](./ip_address.md) | Links the URL to the IP address equal to the `host` attribute |
| [`PortRelation`](../relations/port_relation.md) | `port` | [`Service`](./service.md) | Represents the port that served up content for this URL |
| [`SimpleRelation`](../relations/simple_relation.md) | `file` | [`File`](./file.md) | Links the URL to the file that was served up at this location |
| [`SimpleRelation`](../relations/simple_relation.md) | `fingerprint` | [`Identifier`](./identifier.md) | A fingerprint (e.g. an analytics identifier) of the page at this URL |
| [`SimpleRelation`](../relations/simple_relation.md) | `contact` | [`ContactRecord`](./contact_record.md) | Contact information the page or file at this URL publishes, such as the contacts and links a `security.txt` lists or the owner domain and contact an `ads.txt` names |
| [`SimpleRelation`](../relations/simple_relation.md) | `sitemap` | [`URL`](./url.md) | A sitemap the `robots.txt` at this URL names, or one the sitemap index at this URL lists |
| [`SimpleRelation`](../relations/simple_relation.md) | `page` | [`URL`](./url.md) | A page the sitemap at this URL lists |
| [`SimpleRelation`](../relations/simple_relation.md) | `disallowed` | [`URL`](./url.md) | A path the `robots.txt` at this URL asks crawlers not to visit, on the same origin |
| [`SimpleRelation`](../relations/simple_relation.md) | `allowed_origin` | [`FQDN`](./fqdn.md) | A domain the cross-domain policy file at this URL (`crossdomain.xml`, `clientaccesspolicy.xml`) lets load the site's content |
| [`SimpleRelation`](../relations/simple_relation.md) | `delegate` | [`FQDN`](./fqdn.md) | A host the well-known file at this URL delegates a service to, such as the Matrix homeserver a domain's `/.well-known/matrix` files name |
| [`SimpleRelation`](../relations/simple_relation.md) | `shares_credentials` | [`FQDN`](./fqdn.md) | A site the Digital Asset Links file at this URL (`/.well-known/assetlinks.json`) lets use the host's saved sign-in credentials |
| [`SimpleRelation`](../relations/simple_relation.md) | `redirects_to` | [`URL`](./url.md) | Where the page at this URL sends clients instead of answering: the target of its 3xx redirect (`Location` header) |
| [`SimpleRelation`](../relations/simple_relation.md) | `discloses` | [`Identifier`](./identifier.md) | A credential or cloud identifier found in what it published: an exposed secret (its kind and a hash, never the value) or an AWS access key ID or account ID |
| [`SimpleRelation`](../relations/simple_relation.md) | `subprocessor` | [`Organization`](./organization.md) | A third party the page at this URL names as processing data on its publisher's behalf: a vendor its subprocessor list names, or a service its status page shows as a third-party component |

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
