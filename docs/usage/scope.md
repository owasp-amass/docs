# :material-arrow-expand-horizontal: How the scope grows

An enumeration's scope is the domains, addresses, networks and autonomous
systems it may collect. You name where it starts, and Amass can add what belongs
to the same organization. This page says what it looks at, and when it adds
something without asking you.

You stay in control:

- The [expansion policy](../configuration/guiding.md) sets how far a run may
  grow. The `policy-strict.yaml` example keeps it to exactly what you named.
- Whatever Amass is less sure of waits in [review](review.md).
- Active probes run only on what is in scope, with one exception: to tell a
  look-alike domain from one of yours, an active run reads the look-alike's
  home page and icon from the look-alike itself. A passive run reads a web
  archive's copy instead.

## When a domain is added without you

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
  organization's reverse DNS names one of its hosts. A domain delegated to the
  organization's own name servers is added the same way.
- A public source is no second party to the domain itself. Whoever writes a
  domain's records can edit a knowledge base or open a profile on a platform,
  so a registration with a public source's word waits for you. A public
  source does second the organization: a website a knowledge base names is
  added when the organization's own homepage links to it.
- A profile proved to be the organization's speaks for the organization. A
  profile counts as proved when its handle is a domain the platform verified,
  or when one of the organization's own pages links to it. The websites such
  a profile lists are then the organization's word, so one that the domain's
  own registration also ties to the organization is added. A profile that is
  not proved is kept as a lead, and none of its links are read.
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
described below.

The evidence about the organization's own name servers, mail hosts and pages is
measured against the domains in the run's scope, which grow as domains are
added. A domain is not taken as the organization's own because its
registration says so.

## Finding the other domains

Where this section says that a domain can join the scope, its evidence is
strong. Whether strong evidence is enough by itself depends on who is speaking,
as [above](#when-a-domain-is-added-without-you).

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

### See what ties a domain to the organization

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

### Reverse DNS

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

### DNS and mail records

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

Sharing the servers of a known DNS company that gives many customers the same
ones, such as GoDaddy, says nothing about who is behind a domain, so Amass
ignores it. A smaller hosting company is recognized another way: when Amass
added a domain by itself and no person has approved it, sharing that domain's
name servers, mail servers or SOA record is never enough to propose another
one. Otherwise the company that hosts a chapter's or a project's site would be
proposed, with its other customers.

### Certificates of a brand's logo

Amass also reads each domain's BIMI record, which brands its mail with a logo.
The record can point to a mark certificate, which a certificate authority
issues only after verifying the organization and, for a registered mark, its
trademark. A mark certificate that lists the domain is stored with the
domain's other certificates, so its verified organization name counts as
certificate evidence. The trademark registration and the organization's Legal
Entity Identifier (LEI) from the certificate are recorded on its subject's
contact record.

### Software packages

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

### Advertising files

An active run reads each domain's ads.txt and app-ads.txt, where a publisher
lists the advertising accounts allowed to sell its ad space. An account listed
as DIRECT is the publisher's own, so another domain that lists the same DIRECT
account can join the scope. Amass also reads each ad system's sellers.json,
which names the business behind an account: accounts of sales houses are
ignored, and a different business domain listed there only goes to review. So
does the owner's business domain an organization's ads.txt names (OWNERDOMAIN),
and another site whose ads.txt names the organization's domain as its owner's.

## A second look at a domain left for review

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

## What is never added

### Names nobody can register

A name that nobody can register is never treated as a domain of the
organization, wherever Amass found it: the names of an internal network, such
as `printer.example.local` or a host name with no public ending, appear in
reverse DNS and in certificates like any other name, and are left out.

### Registrations outside the scope

A registration is written by whoever registered the asset, who can put any
organization and any address in it. The registration of a domain, a network or
an autonomous system in scope is the scope's word about itself: the
organization and the street address it names join the scope. A registration
outside the scope that names your organization is its writer's word. The
domain or network it registers is weighed like any other candidate, and
nothing else it names joins the scope until that domain or network does. The
same holds at a street address the enumeration added: only a registration in
scope ties an organization to it. A street address you gave as the target is
your word, so every organization registered there joins the scope.

### Privacy services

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

### Look-alikes

A domain whose name is one typing mistake from one of the organization's own,
and that only its own records tie to the organization, is never added
automatically: it is more likely an impersonation than a sibling. It is left
for review with the reason "possible impersonation", and a signal from the
organization's side or from an independent party clears it.

## Networks and autonomous systems

A registry records who holds a network or an autonomous system, and a
registration that names your organization can add it to the scope. Companies
share names, though, and Amass keeps one organization for each name, so a
namesake's registration names your organization too. During an enumeration, a
registration counts as yours only when it shares more than the name with a
registration in scope: the same registry contact, a street address, a phone
number, or mail at one of your domains. One that shares only the name is
listed for your review, and the prefixes its autonomous system announces
aren't counted. When you name the organization itself as the target, the name
is your word, and every registration of that name counts.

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

## Who owns what is not yours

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

## See also

- [Guiding an enumeration](../configuration/guiding.md): the policies and their
  settings
- [Review](review.md): decide what waits for you
- [`related`](lenses/related.md) and
  [`related-nets`](lenses/related-nets.md): what the evidence ties to an
  organization
