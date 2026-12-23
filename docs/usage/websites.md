# :material-web: Reading web sites

In an [active](enum.md#active-collection) enumeration, Amass reads the web sites
in scope: a few files that sites publish for machines, then the pages
themselves. It visits only hosts in scope and keeps to each site's `robots.txt`.

## Files a site publishes

In active mode, Amass also reads a few files from each live web host in scope.
From robots.txt it records the sitemaps the file names and the paths it asks
crawlers to skip; those paths are stored, never visited. It reads the sitemaps
on hosts in scope, follows a sitemap index one level, and records up to 200
pages per host (images and other static files are skipped), so host names in
scope that only a sitemap mentions are found. When a host redirects a request
for one of its files, Amass follows the redirect only to another host in
scope, so a domain that serves its files from www is still read; a redirect
to anyone else's host is not followed, and the file counts as missing.
The app-association files a site publishes for Android and Apple apps
(assetlinks.json and apple-app-site-association) name the mobile apps allowed to
open its links. Another domain that declares the same app, named in the
organization's own namespace (such as edu.example.app for example.edu), can join
the scope. One that declares another shared app, such as a learning platform's
that every customer declares, or an app from the same developer account only
goes to review, and a name that is an alias of a SaaS platform's host is not
read as the organization's. A site that assetlinks.json lets use the sign-ins
saved for the organization's site, which a site only allows for sites with the
same accounts, can join the scope too. The domains a site's cross-domain policy
files (crossdomain.xml and clientaccesspolicy.xml) let load its content are
recorded like the origins its CORS headers allow, and only go to review.

Amass also reads a site's web app manifest, whose name it keeps and whose
related Google Play apps join the app evidence above; the Matrix well-known
files, whose chat homeserver host is recorded and, when in scope, collected;
the NodeInfo document of a fediverse server, whose software and version are
listed with the service; and humans.txt, whose credited names become people
when they read as people's names, and whose email addresses and links are kept
as the site's contacts.

A host whose DNS name is an alias of an Atlassian Statuspage page (a CNAME to
the page's code at `stspg-customer.com`) is read for the page's components:
each name the page reports the status of is kept on the host's home page URL
as a `status_component` property. The list is kept only when the page it
describes is the one the CNAME names. It doesn't say which components are
other companies' services, so no vendor is drawn from it. The page code itself
is kept as the domain's Statuspage account, so another domain that serves the
same page is evidence of the same owner. The [`web`](lenses/web.md) lens lists each
status page's components, and so do the page's details in the Explorer.

## The built-in crawler

Amass crawls each live web host in scope with its own crawler. How it behaves:

- **It keeps to `robots.txt`.** It reads the file first and never visits a page
  the file asks crawlers to skip. It follows a redirect of the file to another
  host in scope. When the file is missing or redirects out of scope, there are
  no rules. When the file can't be read (a server error or no answer), the
  crawler visits nothing.
- **It is bounded.** It starts from the home page and the pages the site's
  sitemaps list, and follows the site's own links: at most 200 pages and five
  minutes a host, spaced like the other requests to that host.
- **It stays in scope.** Links to other organizations' sites are stored and never
  visited. Host names in scope that a site links to are crawled too, a few per
  site, so a site whose service an earlier run found still gets read.
- **It reads a page again only when it is due.** Each page keeps its own
  freshness (the `URL->File` TTL in the
  [transformations](../configuration/transformations.md)). A page read within it
  is not fetched again, and the crawl goes on through the links stored for it.
- **It reads a repeated site once.** A host whose first page names another host
  as its canonical address, or repeats a page already crawled in the run, is read
  no further and noted as the same site. Later runs skip it while that note is
  fresh.
- **It tries a silent host again.** A host that doesn't answer is not marked
  crawled, so the next run asks again. The same holds for the files above.

A `Service->Crawler` transformation with `active: false` turns the crawler off.

### What it stores

- Each page, with its title, its links and the software it names as its
  generator. Each script a page loads is stored apart from its links.
- The status and response headers of every answer, redirects and errors too,
  without the headers that change every time (dates, request IDs, cookie values),
  so a change in what the site sends shows up.
- A note on a page that has a password form.
- The email addresses a page gives at a domain in scope, and the phone numbers of
  its `tel:` links. They are handed on like any other the engine finds.
- Host names in scope, which are then collected, and documents on hosts in scope,
  which the [document collector](../ai/documents.md) reads.
- A cookie's name and attributes, never its value.

A title is cut at 200 bytes, an address longer than 2,048 bytes is neither
fetched nor stored, and at most 64 response headers of at most 8,192 bytes each
are kept.

### Lists of subprocessors

A crawled page that lists the organization's subprocessors, the third parties
that process personal data on its behalf, is read for them. Amass treats a page
as such a list when its title or its address says "subprocessor" (or
"sub-processor"), and reads the tables on it. In each table, the column whose
heading names subprocessors, or else vendors, entities, companies, providers or
names, gives one third party a row. Each is stored as an Organization the page's
URL names (`URL --subprocessor--> Organization`), at most 100 from a page. A
list written as anything but a table, such as cards on a trust-center page, is
not read. Both crawlers do this, the built-in crawler and the CROWler. The
[`vendors`](lenses/vendors.md) lens lists them apart, as vendors the
organization declares, and in the Explorer the page's details list the
subprocessors it names and each one's details list the pages that name it.

### A heavier crawler

The built-in crawler reads HTML and nothing more.
[The CROWler](crowler.md) reads pages in a real browser, and Amass uses it when
your configuration names one.

## Software as assets

Amass stores the software it identifies as assets of the service that runs
it. The Service is linked by `product_used` to the Product, such as `nginx`,
and also to the ProductRelease, such as `nginx 1.24.0`, when the version is
known. The Product is linked to its releases and to its maker.

| Where the software is named | Stored when |
| --- | --- |
| A service's response headers or banner | The service is probed |
| A crawled page's response headers | The page is crawled |
| A crawled page's generator tag | The page is crawled |
| A library running in a page | The CROWler reads the page |

Things to know:

- A ProductRelease never stands alone. Its Product is stored with it, or
  found if another service already runs the same software, so every service
  running nginx leads to the one nginx Product.
- A Product is stored under its CPE name, so software is stored only when
  Amass's vulnerability catalog has a CPE name for it. That covers the
  server software Amass checks for CVEs, the libraries above, and most of
  the consoles it knows by their page title, such as Jenkins, Grafana and
  GitLab.
- Some of what Amass identifies is part of a larger product, and the
  vulnerability data names only the larger one. Amass then stores the
  larger product, without a version, and the services lens still lists what
  it saw. The table below has them.
- The Explorer shows a Product by its name, and its "Software its services
  run" chart counts the stored software of each service, the libraries its
  pages ran included.
- A page keeps what it said: its `generator` and `library` properties stay
  on the page's URL, so you can see which pages named the software.

What is stored as a larger product:

| Amass identifies | Stored as | When |
| --- | --- | --- |
| A GlobalProtect portal | PAN-OS | Its page title names it |
| Outlook on the web | Microsoft Exchange Server | Its page title names it |
| The RabbitMQ management UI | RabbitMQ | Its page title names it |
| A FortiGate | FortiOS | Its page title names it |
| ASP.NET | .NET Framework | An `X-AspNet-Version` header or an `ASP.NET_SessionId` cookie |
| BIG-IP | BIG-IP Local Traffic Manager | It sets a `BIGipServer` cookie |
| Nagios | Nagios XI or Nagios Core | Its page title says which |
| Plesk | Plesk Obsidian | Its page title says so |
| UniFi | UniFi Network Application | Its page title says UniFi Network |

What the evidence doesn't settle isn't stored:

- `X-Powered-By: ASP.NET` alone stores nothing. The web server sends that
  header by default, whatever the site runs.
- A title that says only Nagios, Plesk, UniFi or BIG-IP names several
  products in the vulnerability data, and so does every SonicWall title.
  These are still listed by the services lens.
