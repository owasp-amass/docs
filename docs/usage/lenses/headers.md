# :material-shield-lock-outline: headers

The HTTP security headers of a domain or organization's web services — HSTS,
CSP, clickjacking and MIME-sniffing protection, cookie flags and redirects —
and which are missing or weak. Part of [`amass lens`](../lenses.md).

```bash
amass lens headers -d owasp.org
amass lens headers -org "Example Corp"
```

## What you get

One line per web service: either "all checked hardening headers present" or the
specific headers it is missing. The checked set covers Content-Security-Policy,
Strict-Transport-Security (HSTS), X-Content-Type-Options and X-Frame-Options,
plus cookie flags.

When the built-in crawler read a host's site (active mode), a **Crawled
pages** section follows, one line per host: how many answers were read, the
software the answers' headers and the pages' generator tags name, the paths
whose answers set a cookie
without the Secure or HttpOnly flag, and any sign-in page (a page with a
password form) missing HSTS, a Content-Security-Policy or clickjacking
protection. A host with no web service headers stored is judged from its
crawled home page instead, marked "(home page, from the crawl)".

## Example

Run against `owasp.org` (excerpt):

```text
HTTP security headers of owasp.org and open web application security project.

  admin.owasp.org: all checked hardening headers present
  auth.owasp.org:  missing Content-Security-Policy, X-Content-Type-Options
  asvs.owasp.org:  missing Content-Security-Policy, Strict-Transport-Security,
                   X-Content-Type-Options, X-Frame-Options
  … 
```

## Reading it

- **"all checked hardening headers present"** is the clean result — that
  service sets the full set.
- **A missing-list** names exactly what to add. Missing
  `Strict-Transport-Security` means no HSTS (downgrade risk); missing
  `Content-Security-Policy` weakens XSS defenses; missing `X-Frame-Options`
  allows clickjacking; missing `X-Content-Type-Options` allows MIME sniffing.
- **"redirects to"** marks a service that answered with a redirect to another
  host or scheme instead of a page. The address is shown with the names of its
  query parameters and `xxxxx` in place of their values, since a redirect to a
  sign-in page carries request and state tokens. Amass records that redirect
  without following it, so only its HSTS and cookies are judged; a redirect
  within the same site (to /login, say) is followed and the page behind it is
  judged. A plain-HTTP service that serves its page instead of redirecting to
  HTTPS is reported (`no_https_redirect`), as is a redirect that leaves the
  organization's domains (`redirects_off_site`), which can mark a retired site
  or a domain that now points elsewhere.
- **"name(s) served by"** groups the names that are aliases (CNAMEs) of a SaaS
  platform's name, such as a translation service's, since that platform's
  server answers for all of them: their gaps are shown once, for the platform.
- **A sign-in page missing headers** (`login_page_unhardened`) matters more
  than the same gap on a brochure page: it is where passwords are typed. A
  page is listed once per path, however many query strings it was crawled
  with.
- **Outside scripts without an integrity hash**
  (`unpinned_third_party_script`) are code another party serves that the page
  runs whatever it becomes: a script tag with an `integrity` attribute
  (Subresource Integrity) is refused by the browser if the file changes. A
  script counts once, whatever its address carries after the `?`.
- **Forms that post off-site** (`form_posts_off_site`) send what is typed
  into them outside the organization's domains, often to a payment, survey or
  mailing-list vendor, and sometimes to a site nobody remembers. **Forms that
  submit over plain HTTP** (`form_over_plain_http`) send it where anyone on
  the network path can read and change it. Query values in a form's action
  are hidden.
- **Software on crawled pages** often names what the service probes did not
  see, such as a CMS or framework version on a deeper path; the
  [`services`](services.md) and [`vulns`](vulnerable.md) lenses list and
  check it too.
- A static site behind a CDN often misses several and that may be acceptable;
  an application or login host missing them is worth fixing. Cross-reference
  [`exposure`](exposure.md) to prioritize the sensitive hosts.

## See also

- [`services`](services.md) · [`web`](web.md) · [`exposure`](exposure.md)

---

*© 2027 Jeff Foley — Licensed under Apache 2.0.*
