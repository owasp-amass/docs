# :material-console: Using the Framework

The `amass` executable is a set of subcommands. Collection fills the
[Asset Database](../asset_db/index.md) with what Amass observes; the other
subcommands read that database and present it. A typical workflow is to
enumerate a target, then read the result through the lenses.

```bash
amass enum -active -d example.com     # collect
amass lens report -d example.com      # read the attack surface
```

```mermaid
flowchart LR
  E["enum<br/>collect"] --> DB[("Asset Database")]
  DB --> L["lens"]
  DB --> R["review"]
  DB --> A["assoc"]
  DB --> AI["ai"]
```

## :material-format-list-bulleted: Subcommands

| Command | What it does |
| :--- | :--- |
| [`enum`](enum.md) | Run an enumeration through the engine |
| [`lens`](lenses.md) | Read-only views of the Asset Database |
| [`review`](review.md) | Apply and undo the changes lenses propose |
| [`export`](export.md) | Write what was found as records other systems read |
| [`reconcile`](export/inventory.md#reconcile-with-your-inventory) | Compare what was found with an inventory, a CMDB or a cloud account |
| [`assoc`](assoc.md) | Walk the database along a path of triples |
| [`viz`](viz.md) | Print a link that opens the graph explorer |
| [`vuln-update`](vuln-update.md) | Refresh vulnerability data |
| [`ai`](../ai/index.md) | Plain-language questions, MCP tools, model review |
| [`engine`](../engine/index.md) | Run the collection engine as a service ([how it works](../engine/index.md)) |

Prefix each with `amass` (`amass enum`, `amass lens`, …).

Run any subcommand with `-h` (or `--help`) to see its full flags.

## :material-tune: Common Options

Most subcommands share these:

| Flag | Meaning |
| :--- | :--- |
| `-config <file>` | Path to the YAML configuration file |
| `-dir <path>` | The Amass data directory (local database and output) |
| `-d <domain>` | A root domain, repeatable and comma-separated |
| `-df <file>` | A file of root domain names |
| `-silent` | Suppress output during execution |
| `-nocolor` | Disable colorized output |

The lenses, review and the AI subcommand also take `-format text` (the
default) or `-format json`.

### Where data is read from and written to

Amass reads the database named in the configuration's `options.database`
(PostgreSQL or Neo4j), and otherwise a local SQLite database under the data
directory. The same configuration is used for collection and for reading,
so point every subcommand at the same `-config`/`-dir` to read what an
enumeration stored. See the [Asset Database](../asset_db/index.md) and
[Configuration](../configuration/index.md) pages.

## :material-radar: Passive and active collection

Collection is **passive** by default: Amass gathers from data sources and
the DNS, and contacts no host in the target's own infrastructure, with one
exception. In a run that may expand its scope, Amass asks the organization's
own name servers one DNS question each about a domain it is weighing: whether
the server answers for that domain's zone (see
[When a domain is added without you](#when-a-domain-is-added-without-you)).
The question goes straight to the name server, over TCP port 53, in passive
and active runs alike.

**Active** collection (`amass enum -active`) adds work that touches the
target directly: zone transfer attempts, certificate name grabs, and
service probes (SSH, the mail and file greetings, HTTP, and JARM) on
in-scope addresses. Active collection paces its probes to each host and
randomizes port order, so a host is not reached by a burst across ports;
see [Enumeration](enum.md#active-collection). Only probe hosts you are
authorized to examine.

## :material-arrow-expand-horizontal: Scope

An enumeration's scope is the domains, IP addresses, CIDRs and ASNs it is
allowed to collect. The scope may **expand** as Amass learns that assets belong
to the target, as far as the configuration's [expansion
policy](../configuration/transformations.md) allows; the `policy-strict.yaml`
example holds the scope to exactly what was given. Active probes run only on
in-scope addresses, so putting an organization's own netblocks or ASNs in scope
lets Amass cover its services.

Amass looks for an organization's other registered domains for as long as a
run that may expand lasts. It asks certificate logs for the certificates
issued to the organization and Wikidata for its official websites, and it
weighs what it knows about the organization again as the run stores more, so
a domain found late can still join the scope: each time a data source that
was asked about the organization has answered, 5 and 20 minutes into the run
and every 45 minutes after that, when the registration of a domain it is
looking at arrives or its zone has been asked about, and once more when the
run has nothing else left to do,
so that a run does not end with evidence it has not weighed. A lookup that
fails is tried again later in the same run, up to three times. The engine's
log says what came of it: a line for each lookup with what it found or why it
failed, a
`horizontal correlation evaluated` line with how many candidate domains the
organization has and how many were added, and a line for each candidate that
was not added, with the reason, or that was left for review.

Only the front page of a site counts as an organization's official website.
A page it lists, such as a college's admissions or athletics page in its
IPEDS record or a page deep in a site, only adds to a domain other evidence
found. A web service that hosts pages for many organizations (a hosted net
price calculator or application portal, listed in
`shared_web_services.json`), or a site more than five organizations list as
their website, never counts.

Amass also reads the reverse DNS of the addresses in the organization's own
registered netblocks. When a name there belongs to another domain, Amass asks
for that name's address: a domain with a host that the organization's reverse
DNS names, and that points back at the same address, can join the scope, since
both the organization and the domain's operator say the host is there. The log
says how each of these checks ended: `reverse DNS confirmed by the name's
address record`, or `reverse DNS not confirmed by the name's address record`
with the reason (the lookup failed, or the name points at another address). A
domain the reverse DNS alone names only goes to review, and so does the domain
of the primary name server that one of the organization's zones names in its
SOA record. A network whose reverse DNS names many unrelated domains, as an
access or hosting provider's does, is ignored.

A name that nobody can register is never treated as a domain of the
organization, wherever Amass found it: the names of an internal network, such
as `printer.example.local` or a host name with no public ending, appear in
reverse DNS and in certificates like any other name, and are left out.

Amass looks once more at a domain it left for review. It asks the registry
for the domain's registration, over RDAP and WHOIS, and a resolver for the
addresses of the domain's name, for the zone's SOA record, name servers and
mail exchangers, and for its SPF record and DMARC policy. It sends nothing to
the domain's own hosts: no
probes, no crawling and no search for names under it. Two things it learns
this way are confirmed by the organization's side, and then count as said by
both:

- When one of the domain's name servers is a server of the organization's, in
  scope, Amass asks that server itself for the domain's SOA record. A server
  that answers with authority holds the zone, which only its operator can
  arrange, so the organization runs the domain's DNS. The log has a line,
  `name server asked about a candidate zone`, with whether it answered.
- When the domain's DMARC record sends its reports to one of the
  organization's domains, Amass asks a resolver whether that domain publishes
  the record that accepts them, as the DMARC standard has a receiver do. A
  wildcard that accepts every sender's reports confirms nothing. The log has a
  line, `DMARC reports accepted by the receiving domain`.

Either confirmation is enough to add the domain. When the registration
names the organization, the domain can join the scope the next time Amass
weighs the organization's evidence. Otherwise the domain stays in review, with
the registration and the addresses stored beside it. A registration that names
the organization is the domain's own word, so it adds the domain only when
another party has spoken as well (see
[When a domain is added without you](#when-a-domain-is-added-without-you)). An
address inside one of
the organization's own registered netblocks raises the domain's confidence in
the review list and in `amass lens related`, which says that the
domain resolves into the organization's network. It never adds the domain by
itself, since a name can be pointed at any address. For each domain looked at
this way the log has a line, `horizontal correlation examines a candidate`,
and a run looks at no more than 25 unless the configuration's
[`examine` option](../configuration/index.md) says otherwise. The lookups
stop for a domain that you or a model reject, and the log says so. A
registration whose registrant is redacted confirms nothing. For a domain whose
registry keeps no registrant, as `.com` and `.net` registries do, Amass also
asks the registrar's RDAP server that the registry's answer points to.

Amass also names the owners of what a run stores that is not yours. When a
run winds down, it looks up the registrations of the third-party domains,
network blocks and autonomous systems it stored that still have none, at most
a few hundred per run, and skips those it looked up in the last 30 days. The
log has a line, `owner pass: registrations looked up`, with the counts. A
lookup that fails is logged, `registration lookup failed`, with the reason,
and is tried again by a later run. A domain whose registry has no RDAP
service, such as `.edu` or `.de`, is asked through WHOIS instead, and the
names of reverse lookups (`in-addr.arpa`) are not asked about. A block
stored as routed, inside a wider block whose registration is on record, is shown
as owned by that registration's holder, and so are the addresses in it, but only
once the registry has answered that it holds nothing narrower. A narrower
registration that names no organization may be a customer's, so the wider
block's holder is then shown only as holding the address space, and the same
goes for a block whose own registration has not been looked up yet.

A registration that hides its owner behind a privacy or proxy service ties
the domain to nobody. Amass stores what the registration says, so a report can
name the service, and uses nothing from that contact, whether it names the
service as an organization or as a person: the service never joins the scope
as an organization, its street address does not either, and no other domain
is tied to yours because the same service registered it. Amass
knows the services by name and by the words such services are named with,
such as "privacy" beside "protect" or "proxy" beside "service". When some
part of Amass still asks to add one, the log has a line,
`privacy service kept out of scope`. An organization you name as the target
yourself is always in scope, whatever it is called, and your own approval in
review still adds one.

A domain whose name is one typing mistake from one of the organization's own,
and that only its own records tie to the organization, is never added
automatically: it is more likely an impersonation than a sibling. It is left
for review with the reason "possible impersonation", and a signal from the
organization's side or from an independent party clears it.

`amass lens related -org "Example Corporation"` lists the domains the
stored evidence ties to an organization, each with its confidence and the
reasons, and says under each one what the rule for adding domains makes of it
([When a domain is added without you](#when-a-domain-is-added-without-you)):
`enough alone`, `enough together` or `waits for review`, with why. The list
includes the
domains you enumerated, since the same evidence ties them to the organization;
name those with `-d`, separated by commas (`-d example.com,example.net`), to
see only the others. The domains you name are also taken as the organization's
own, as a run takes the domains in its scope. Without `-d` the lens takes the
domains whose registration names the organization, and says which it took.

Amass also reads the routing security records of the netblocks in scope, with
no API key: the routing registry (IRR) route objects that name each netblock's
maintainer, and the RPKI authorizations (ROAs) that say which autonomous
systems may announce it. Two data sources do this, each its own plugin:
`RIPEstat` reads a netblock's route objects and ROAs, and `RADb` reads the
other routes each maintainer files. A netblock whose ROA authorizes the organization's
own AS, or whose route objects are kept by a maintainer that files only the
organization's routes, can join the scope. A maintainer that also files
routes for other networks, such as an upstream ISP or a hosting provider,
only sends its netblocks for review.

For an autonomous system in scope, `RIPEstat` also reads the prefixes the
system announces now, and stores each as a netblock the system announces.
An autonomous system is in scope when you name it as a target or when it is
admitted as the organization's own. Each of those netblocks then has its
route objects and ROAs read, as above, which is what lets it join the scope.
Two limits apply:

- The autonomous system of a hosting provider or an ISP that one of your
  names merely resolves into is not in scope, and is not asked about.
- A system that announces more than 100 prefixes has only their number
  stored (`announced_prefixes` on the autonomous system).

An ISP that reassigns a network to a customer often names it after the customer
(EXISP-UTICA-01 for utica.edu), even when the registration hides the customer as
"Private Customer". When one of the organization's own names resolves into such
a network, and a word of the network's name is the first label of that name's
domain, the network can join the scope. On ARIN's registry, Amass also searches
for the other networks named the same way (EXISP-UTICA-*), which join the scope
when their names carry the label too. A name alone, with no address of the
organization's in the first network, never counts.

Where this page says that a domain can join the scope, its evidence is strong.
Whether strong evidence is enough by itself depends on who is speaking: see
[When a domain is added without you](#when-a-domain-is-added-without-you).

Each domain's SOA record names the zone's administrator mailbox. Another
domain whose zone names the same mailbox at one of the organization's own
domains can join the scope; one that shares an outside mailbox, such as a web
agency's, only goes to review. DNS hosts' default mailboxes are ignored. The
address ranges a domain's SPF record allows to send its mail are recorded too,
and go to review, since SPF also lists outside senders such as marketing
services.

Some evidence counts more when it points inside the organization. A domain
served by a name server or mail server in the organization's own domains, or
one that sends all of its mail through the organization, can join the scope.
The same domain sharing an outside server only goes to review. Likewise, the
netblocks announced by the organization's own autonomous system can join the
scope when that AS announces only a few prefixes, as an enterprise or campus
network does; a large network's announcements go to review.

Amass also reads each domain's BIMI record, which brands its mail with a logo.
The record can point to a mark certificate, which a certificate authority
issues only after verifying the organization and, for a registered mark, its
trademark. A mark certificate that lists the domain is stored with the
domain's other certificates, so its verified organization name counts as
certificate evidence. The trademark registration and the organization's Legal
Entity Identifier (LEI) from the certificate are recorded on its subject's
contact record.

Amass reads the software packages an organization publishes on Maven Central and
npm. A Maven group named for one of the organization's domains (`com.example`
for example.com) is one the registry made the publisher prove it controls, so
another domain a package there names as its publisher's site can join the scope.
The other sites packages name, such as homepages and project pages, and every
npm package's links only go to review. Packages are stored as products with
every link they name, including their code repositories. A repository or profile
page on a code host, social network or package registry is treated as the
organization's page, but the site itself (github.com, linkedin.com, npmjs.com)
is never treated as the organization's.

Amass reads each domain's ads.txt and app-ads.txt, where a publisher lists the
advertising accounts allowed to sell its ad space. An account listed as DIRECT
is the publisher's own, so another domain that lists the same DIRECT account can
join the scope. Amass also reads each ad system's sellers.json, which names the
business behind an account: accounts of sales houses are ignored, and a
different business domain listed there only goes to review. So does the owner's
business domain an organization's ads.txt names (OWNERDOMAIN), and another site
whose ads.txt names the organization's domain as its owner's.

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

In active mode, Amass also crawls each live web host in scope with its built-in
crawler. It reads the site's robots.txt first and never visits a page the file
asks crawlers to skip. It follows a robots.txt redirect to another host in
scope; when the file is missing or redirects out of scope, there are no rules,
and when it can't be read (a server error or no answer), it visits nothing. It
then follows the site's own links from the home page and from the pages its
sitemaps list, at most 200 pages and five minutes a host, spaced like the other
requests to that host. Host names in scope that a site links to are crawled
too, a few per site, so a site whose service was found by an earlier run still
gets read. Each page it reads is stored with its title and the links it gives,
so pages, documents and host names that only the site links to are found, and
each script a page loads is stored apart from its links. Documents it finds on
hosts in scope are read by the document collector, and host names in scope that
it finds are collected. A page with a password form is noted on its URL. Every
answer, redirects and errors too, keeps its status and response headers on its
URL, without the headers that change with every answer (dates, request IDs,
cookie values), so a change in what the site sends shows up. Links to other
organizations' sites are stored but never visited. Each page keeps its own
freshness (the `URL->File` TTL in the transformations): a page read within it
is not fetched again, and the crawl continues through the links stored for it,
so a later run fetches only what is new or stale. A host that serves the same
site as another (a catch-all virtual host), because its first page names the
other host as its canonical address or repeats a page already crawled in the
run (the same content, or the same title and links when each copy carries
tokens of its own), is read no further than that page, is noted as the same
site, and is skipped by later runs while that note is fresh. A host that
doesn't answer at all is not marked crawled, so the next run tries it again;
the same holds for the other web files (robots.txt, sitemaps, app-association
and policy files). What a page names as the software that generated it is
stored with it. The email addresses a page gives at a domain in scope, and the
phone numbers of its `tel:` links, are stored with the page and handed on like
any other the engine finds. What a page gives is stored within limits: a title
is cut at 200 bytes, an address longer than 2,048 bytes is neither fetched nor
stored, and at most 64 response headers of at most 8,192 bytes each are kept. A
cookie a server sets is stored as its name and attributes, never its value, for
a crawled page and a probed web service alike. A `Service->Crawler`
transformation with `active: false` turns the crawler off (see
[Transformations](../configuration/transformations.md)).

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

### The CROWler

The built-in crawler reads a page's HTML and nothing more, so it misses what
a site builds with JavaScript.
[The CROWler](https://github.com/pzaino/thecrowler) is a separate crawler
that reads each page in a real browser. When your
configuration names one (`options.crowler`), Amass uses it as the heavier
crawler in active mode:

- The built-in crawler still reads every site's home page itself. That keeps
  an answer no browser shaped, and the check for a host that only repeats
  another host's site.
- The rest of the site goes to the CROWler as a source that stays on that
  host and keeps to its robots.txt. Amass asks after the crawl in the
  background, so the enumeration carries on meanwhile.
- Every site is handed over as soon as Amass finds it. The CROWler queues
  them and crawls as many at once as it has browsers.
- A site whose home page isn't there (it answered 404 or 410) isn't handed
  over: a browser would find the same missing page. A site that answered
  another error is, because a site may turn a plain client away and still
  answer a browser.
- When Amass found that a site has no robots.txt, it says so, and the CROWler
  doesn't fetch the file again. The CROWler ends a crawl whose robots.txt it
  can't read, so this keeps such sites with it.
- The pages the CROWler read are stored as the built-in crawler's are. Amass
  reads each page from the HTML the browser built, just as it reads a page it
  fetched itself: the page's links, scripts, forms, contact details,
  generator and canonical URL.
- Amass also stores what a page asked for while the browser ran it, which no
  HTML holds: the addresses the page's scripts called for data, stored as the
  page's links without their queries, and the scripts the browser loaded.
- Amass then asks those call addresses and the scripts itself, once each,
  as the page asked them: only on hosts in scope, only what the host's
  robots.txt allows, and at most 25 calls and 25 scripts for a site. It
  reads the answers that are JSON, JavaScript or XML for exposed credentials
  and cloud identifiers, stores what it finds as what the address discloses,
  and keeps no answer's body. The built-in crawler does the same for the
  scripts of the pages it reads.
- When the CROWler has Amass's detection rules, Amass stores the client-side
  libraries each page was running, with the version each reported of itself
  in the browser. See
  [library versions](#library-versions-from-the-running-page).
- When the CROWler takes a screenshot of a site's start page, and Amass is
  told where the CROWler writes its images, Amass marks the page with the
  image and the Explorer shows it. See
  [screenshots](#screenshots-of-a-sites-start-page).
- A site's protection may send the browser a challenge in place of a page.
  Amass knows such an answer by its headers and stores nothing of it. The
  site then goes back to the built-in crawler, which asks as a plain client
  and may be answered with the site.
- A crawl that a time limit stops, the CROWler's own or `wait`, keeps the
  pages it read until then. The engine's log line for the site then says why
  the crawl stopped.
- Amass then removes the source again. It never touches a source it didn't
  add: a site your CROWler already holds is left to the built-in crawler.

What Amass stores of a page depends on what the CROWler keeps of it. Two
settings in the CROWler's own configuration matter:

| CROWler setting | What it keeps | Without it |
| --- | --- | --- |
| `crawler.collect_html` | Each page as the browser built it | Pages are stored with their titles and links only |
| `crawler.collect_events` | The browser's network log, which names the page each stored HTML belongs to and holds the answer's headers and what the page asked for | Pages are stored with their titles and links only |

Turn both on. The engine's log says once in an enumeration what the CROWler
doesn't give. A page's answer (its status and headers) is stored only when
the CROWler gives the answer's status, and the log says so when it doesn't.
Set `crawler.collect_content` to `false` as well unless you need it. With it
on, the CROWler keeps one copy of pages whose text is the same, whatever
their HTML.

The built-in crawler is always the fallback. It crawls a site whenever the
section can't be used, the account isn't stored, the CROWler isn't ready or
doesn't take the site, the crawl ends in an error or reads no page, or the
site sent the browser a challenge. The engine's log says which.

Two things differ from the built-in crawler. The CROWler paces its own
browser, so Amass's pacing of probes doesn't apply to it. And its requests
come from the CROWler's address, which is another machine's when you run the
CROWler elsewhere.

`wait` bounds one site's crawl from when the CROWler begins it. The time a
site waits its turn in the CROWler's queue doesn't count. Keep `wait` a
little longer than the CROWler's own time for one site, its
`crawler.processing_timeout` setting.

A run doesn't wait for the CROWler's queue forever. Once the run has had
nothing left but background work for `options.background_hold`, a site the
CROWler hasn't begun goes back to the built-in crawler. A crawl that has
begun is waited for.

How many sites the CROWler crawls at once is its own matter: one for each
browser it has, up to its `crawler.max_sources` setting. Set `sites` only to
cap how many sites a run keeps with the CROWler at once.

The CROWler's `crawler.max_depth` setting decides how deep it reads a site.
Its `crawler.max_links` setting caps a site's pages, but a cap also stops
the crawl of a site with a large menu at the first level of links. Set it to
`0` and let `crawler.processing_timeout` bound a site instead. The CROWler
waits 3 seconds at least for a page and between pages, whatever its `delay`
and `interval` settings say.

```yaml
options:
  crowler:
    url: "https://crowler.example.com:8080"
    wait: 30m
```

```bash
read -rs NAME && printf '%s' "$NAME" | amass secrets set CROWler username
read -rs PASS && printf '%s' "$PASS" | amass secrets set CROWler password
```

The account is one of the CROWler's own users, which its operator creates;
the CROWler's
[integration notes](https://github.com/pzaino/thecrowler-amass-integration)
describe how.

#### Library versions from the running page

A page's HTML often loads a library from a file whose name says nothing of
its version. The running page knows: most libraries report their version in
a property of the page, as jQuery does in `jQuery.fn.jquery`. The CROWler
runs detection rules on every page it reads, and a rule can call a plugin in
the page's browser. Amass's rules do that for these libraries:

| Library | Read from |
| --- | --- |
| jQuery | `jQuery.fn.jquery` |
| Bootstrap | `jQuery.fn.tooltip.Constructor.VERSION`, or `bootstrap.Tooltip.VERSION` |
| AngularJS | `angular.version.full` |
| CKEditor 4 | `CKEDITOR.version` |

The plugin reads the one property a rule names and returns the version when
there is one. It calls no function and changes nothing in the page.

Amass marks the page: each version is a `library` property on the page's
URL, such as `jquery 3.6.0`. It also stores the library as software of the
site, as it does all the [software it identifies](#software-as-assets). The
services lens lists the library with the software the host's crawled pages
name, the vulnerable software lens checks its version against the CVEs that
name it, and a release line its maker no longer supports is said to be so.
Two limits apply:

- AngularJS is identified and reported as unsupported, but its version isn't
  checked for CVEs. The vulnerability data writes releases of the later
  Angular framework under the same product name, so a version range can't
  tell the two apart.
- A page can report a version that isn't true, and a site can bundle a
  library under another name. The stored property is the evidence, not proof.

The Compose deployment installs the rules and the plugin when it builds the
CROWler. For a CROWler of your own, copy two files from the
[Compose repository](https://github.com/owasp-amass/amass-docker-compose):
`crowler/rules/amass-libraries-ruleset.json` into a directory your CROWler's
`rulesets` setting loads, and `crowler/plugins/amass_library_version.js`
into one its `plugins` setting loads. Give the plugins path as a file
pattern, such as `./plugins/*.js`: the CROWler loads nothing from a path
that names a directory. The engine's log line for each site counts the
libraries stored (`libraries=`).

#### Screenshots of a site's start page

The CROWler can save an image of a site's start page, the whole page as its
browser drew it. Amass uses that image when two things are set:

- In the CROWler's own configuration, `crawler.source_screenshot: true`, and
  an `image_storage` of type `local`. Leave `full_site_screenshot` off:
  Amass reads the start page's image only.
- In Amass's configuration, `images` in the `crowler` section: the path, as
  Amass sees it, of the folder the CROWler writes its images to.

The CROWler's API gives no image, so Amass reads the folder itself. Both the
engine and the server that draws the Explorer need to read it, and neither
writes to it. The Compose deployment sets all of this up: the CROWler's
images are on a Docker volume that both mount read-only. For a CROWler on
another machine, share its images folder with the machine Amass runs on,
read-only.

When a site's crawl ends, the engine looks in the folder for the image the
CROWler took of the site. If the image is there, the start page's URL gets a
`screenshot` property naming the file. The engine's log line for the site
says whether it did (`screenshot=true`).

In the Explorer, select the URL: its details show the top of the image, when
it was taken, and a link that opens the whole image in a new tab. A URL
whose image is no longer in the folder is shown without one.

Two things to know:

- The CROWler never deletes an image, and each enumeration takes a new one
  of every site, so the folder grows with use. Removing old images is safe.
  The Compose deployment removes those older than 30 days each time it
  starts the CROWler (`CROWLER_IMAGE_DAYS` in its `.env`).
- The image is of the page as the CROWler's browser was served it. A site
  that shows a browser a consent banner or a sign-in page shows that.

##### How a screenshot travels from the CROWler to the Explorer

This is the whole path, for anyone running the CROWler or Amass on other
machines or changing how they share storage. What is said of the CROWler
was read in its code (version 2.3.2) and seen in a live run.

1. **The CROWler takes it.** With `crawler.source_screenshot: true`, the
   CROWler's engine takes one image of each Source's start page: it scrolls
   the page a screen at a time and joins the parts into one PNG of the
   whole page. `crawler.screenshot_section_wait` is the wait for each screen
   (2 seconds by default) and `crawler.screenshot_max_height` the tallest
   image it takes (0, the default, is no limit). In one live run this
   added 12 to 42 seconds to each small site's crawl.
2. **The CROWler writes it.** Its engine writes the file to its
   `image_storage` path (`./data/images`, which is `/app/data/images` in
   its container), readable by everyone (mode 0644). The name is
   `s<Source number>-<hash>.png`, where the hash is the SHA-256, in hex, of
   the start page's address followed by `-desktop`. The CROWler also keeps
   a row about the image in its database, and its API's
   `/v1/search/screenshot` route returns that row, but no route returns the
   image itself.
3. **Amass finds it.** Amass hands each site to the CROWler as a new
   Source, so every crawl has a new Source number and a new file. When the
   crawl ends, the Amass engine works out the file's name from the Source
   number and the address it handed over (trying it with and without a last
   `/`), and looks for it in the folder `options.crowler.images` names. It
   takes the file only when it is a regular PNG file in that folder (a link
   that leads out of the folder is not followed), no larger than 64 MiB,
   and written no more than a minute before the site was handed over. An
   older file of the same name is another crawl's.
4. **Amass records it.** The start page's URL asset gets a `screenshot`
   property whose value is the file's name, and nothing else. Amass never
   copies, moves, writes or deletes an image.
5. **The Explorer shows it.** The server that draws the Explorer (the
   `mcp` service in Compose) reads `options.crowler.images` from its
   configuration file each time it shows a URL that has the property, so a
   change to the setting needs no restart. A URL's details name the image
   it was most recently marked with that the folder still holds, and the
   page asks the server for it with
   `api/screenshot?id=<asset ID>`: the request names the asset, never a
   file, and the server answers with the file that asset's own property
   names, as `image/png`.
6. **Old images are removed.** The CROWler never removes an image. In
   Compose, each `./scripts/up --crowler` runs `find` in the CROWler's
   engine container to delete the files named `s*-*.png` in its images
   folder (not below it) that are older than `CROWLER_IMAGE_DAYS` days. A
   URL whose image is gone is shown without one.

In the Compose deployment the folder is the Docker volume
`amass_crowler-images`:

| Container | Mounts the volume at | Access |
| --- | --- | --- |
| `crowler-engine` | `/app/data/images` | Read and write |
| `engine` (Amass) | `/crowler-images` | Read only |
| `mcp` (the Explorer's server) | `/crowler-images` | Read only |

The `crowler` section that `./scripts/up --crowler` writes says
`images: /crowler-images`.

To lay this out another way, keep four things true:

- **Every Amass engine that hands sites to the CROWler can read the
  folder**, at the path its configuration names. An engine that can't
  stores no screenshot; its log line for the site says `screenshot=false`.
  This includes every engine that shares the Asset Database and has the
  CROWler configured.
- **The Explorer's server can read the folder** at the path its own
  configuration names. Without it, the property is stored but no image is
  shown.
- **The clocks agree to within a minute.** The file's time comes from the
  machine that writes it, and Amass compares it with its own clock when it
  decides whether the file is this crawl's.
- **The CROWler keeps `image_storage` of type `local`.** Amass reads only a
  folder. The CROWler can also send images to a web server or to S3, but
  Amass doesn't read them from there; to use either, share the place they
  land as a folder, read-only, with the names unchanged.

For a CROWler on another machine, share its images folder over the network
(for example NFS or SMB), read-only, with the machines that run the Amass
engine and the Explorer's server, and set `options.crowler.images` to where
it is mounted there.

### Software as assets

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

### When a domain is added without you

Amass adds a domain to the scope by itself only when who says so is enough,
however strong the evidence looks. Every kind of evidence records who is
speaking: the domain itself in its own records (its registration, its DNS, its
pages), your organization in its own records, an authority that checks before
it records (a certificate authority, an identity provider), a public source
anyone can edit (a knowledge base naming an official website), or both sides
confirming each other.

- Strong evidence from an authority, or confirmed by both sides, is enough
  alone. A certificate that a certificate authority issued to the organization
  for the domain adds it, and so does a host that the organization's reverse
  DNS names and that points back at the same address.
- Any other strong evidence needs a second party to say something too, strong
  or not. A domain whose registration names the organization is added when the
  organization's reverse DNS names one of its hosts, or when a public source
  names it as the organization's website. A domain delegated to the
  organization's own name servers is added the same way.
- One party's word waits for you, however much of it there is. A registrant
  types the registration, a zone's owner writes its records, and anyone can
  edit a public knowledge base, so a domain that only its own records tie to
  the organization goes to review, with a model's opinion beside it when you
  use one. A model never adds such a domain and never rejects one that has
  strong evidence; it advises.

Evidence read from one record counts once. A domain whose MX records name a
mail host of the organization and a second host it shares with the
organization has one set of MX records, not two findings, so its confidence is
that of the stronger finding alone. The same holds for a domain's name servers,
its SPF record, its SOA record, one web page, one app-association file and one
ads.txt file. The confidence is what the expansion policy's own is compared
with, so a domain is no longer lifted over that bar by one record read twice.

Evidence that is no longer there counts for less. In a database you keep
between enumerations, a record stays stored after it has gone from the world:
a delegation that moved when a domain was sold, a mail host that was retired.
Amass notices when it has seen the asset again and not the record, for longer
than that kind of evidence allows (60 days for what it reads from DNS and web
pages, 180 for what registries and public sources say). Strong evidence that
rests on such a record is then counted as supporting: it is still listed,
marked as stale, and can still back up another party's evidence, but it no
longer adds a domain by itself or as the strong part of a pair. A certificate
doesn't age this way. `options.evidence_age` in the
[configuration](../configuration/index.md) changes the windows or turns this
off.

Your own approval in review adds a domain whatever the evidence. The rule is
about domains: netblocks, autonomous systems and organizations are added as
described elsewhere on this page.

The evidence about the organization's own name servers, mail hosts and pages is
measured against the domains in the run's scope, which grow as domains are
added. A domain is not taken as the organization's own because its
registration says so.
