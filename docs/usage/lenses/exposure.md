# :material-alert-outline: exposure

What a domain or organization exposes that deserves attention: remote access,
databases, file sharing, container and cluster control APIs, management
interfaces, build systems, monitoring consoles, network devices and VPN
gateways, webmail, hosting control panels and login pages. Part of
[`amass lens`](../lenses.md).

```bash
amass lens exposure -d owasp.org
amass lens exposure -org "Example Corp"
```

## What you get

Findings grouped into classes, each with a short rationale for why it matters
and the services or URLs that fall into it. A known console, such as Jenkins,
Grafana, phpMyAdmin, GlobalProtect or cPanel, is recognized by the title of the
page a probe stored for it and listed under its class with the product's name;
other sign-in pages fall under login pages. So does every page the built-in
crawler read that has a password form, with the software its answer names, such
as `https://example.com/portal (password form; PHP 8.2.12)`: the form is
stronger evidence than a path or title, and a page is listed once per path.
A crawled page's form that submits over plain HTTP is listed under its own
class. Software its maker no longer supports is listed from the crawled pages'
headers as well as from the services. It is a triage view that points you at the
handful of things worth looking at first, drawn from stored probes.

## Example

Run against `owasp.org` (one class omitted — see note):

```text
Exposure of owasp.org and open web application security project:
154 service(s) listening on its names, addresses and URLs, and 1338 stored
URL(s).

Login and administration pages (8): login and administration pages, found by
their path or page title, are targeted by credential stuffing and are often
left unprotected by mistake.
  dev.owasp.org:443  web-service  "Sign in ・ Cloudflare Access"
  labs.training.owasp.org:443  web-service (nginx)  "Sign in - Sourcegraph"
  … 
```

## Reading it

- **The number beside a class is all of it.** When the class names only its
  first examples, the last line says how many more there are, and the
  [`report`](report.md) counts them all.
- **Each class leads with why it matters**, so the output doubles as an
  explanation you can hand to someone else. Login pages behind an SSO gate
  (Cloudflare Access here) are lower risk than an unauthenticated admin panel —
  exposure surfaces them; you judge them.
- Amass also flags a **credentials-in-URL** class (a password written into a
  link). Treat any such value as disclosed and rotate it — for that reason this
  guide does not reproduce the offending URLs.
- **Exposed files and server internals** appear only when the exposure checks
  ran: in active mode with `exposure_checks: true` under `options`. Amass then
  asks each live web host for a short list of well-known paths, such as
  `/.git/HEAD`, `/.env`, `/server-status`, `/actuator`, `/metrics` and
  `/elmah.axd`, once each, and reports a path only when its answer is the file
  or page the check looks for. A credential found in one is stored only as its
  kind and a hash, and appears under leaked credentials.
- **Answered by a front end** holds what one name answered with a plain web
  page on the ports of three or more different services, such as a database,
  a Docker API and etcd at once. A CDN, WAF or load balancer in front of a
  name answers on every port it is asked on, so these are most likely its
  answers, not the services. They are kept out of the database and management
  classes and are not rated; confirm with the owner before acting on them.
- **Software with vulnerabilities known to be exploited** comes first when
  the vulnerability data is installed (`amass vuln-update`): each version CISA
  lists a vulnerability of as exploited, where it runs and those CVEs. The
  [`vulns`](vulnerable.md) lens lists every CVE.
- Exposure is a **summary**; the [`dangling`](dangling.md),
  [`certs`](certificates.md) and [`vulns`](vulnerable.md) lenses go
  deeper on their own areas.

## See also

- [`services`](services.md) · [`headers`](headers.md) · [`dangling`](dangling.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
