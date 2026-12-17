# :simple-owasp: Data Sources

Data sources are plugins that query external services
to discover assets. They include API integrations, web
scrapers, and WHOIS/RDAP lookups. Each data source
registers one or more Handlers that are triggered when
specific asset types are processed by the engine.

Data sources that need credentials read them from the
environment or from the Asset Database's encrypted store,
never from a configuration file. A data source's TTL is
its [transformation's](../configuration/transformations.md)
`ttl`.

## :material-key: Configuring Credentials

Store a key encrypted in the Asset Database, where every
engine that shares the database uses it (the value is read
from standard input):

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set Shodan apikey
```

For sources requiring a username and API key, store each
field:

```bash
printf '%s' "$USER" | amass secrets set PassiveTotal username
printf '%s' "$KEY" | amass secrets set PassiveTotal apikey
```

Or give the engine the environment variables
`AMASS_SECRET_<SOURCE>_<FIELD>`, such as
`AMASS_SECRET_SHODAN_APIKEY`. `amass enum -list-sources`
shows which data sources need credentials and the fields
each reads. See
[Data Sources Configuration](../configuration/data_sources.md)
for the secrets key and the rest of `amass secrets`.

## :material-map-marker-outline: Where a street address is

Keyless data sources give each street address Amass finds its position
on the map, stored as a GeoLocation the address links to. They run on their
own; there's nothing to set up.

- **Census-Geocoder** asks the US Census Bureau's geocoder about addresses
  in the United States, Puerto Rico and the US island areas.
- **Nominatim** asks OpenStreetMap's geocoder about addresses elsewhere. Its
  server is shared by everyone, so the engine asks it at most once a second
  and about each address only once. To ask your own Nominatim server instead,
  set `nominatim_url` under `options` (see
  [Configuration](../configuration/index.md)).
- **Overture-Addresses** places an address neither of them placed, at the
  one Overture address point with its house number and street. It asks
  Nominatim once where the address's postal code (or else its city) is, to
  know which part of Overture's address files to read. That area is never
  stored, and an area too wide to read at once is skipped.

An address is given a position only when the geocoder finds it at its own
house number, in one place. An address it finds more than once, or only at
another number, is left without one.

It works the other way too: a precise position is given the street address
Nominatim finds there. A precise position is one a photo records (the GPS
position in a picture inside a PDF or Office file) with an uncertainty of
50 m or less. The address is kept only when it has a house number within
50 m of the position. An organization's headquarters position from
Wikidata counts too, when Wikidata gives its precision as 50 m or better;
without a precision it may be a city's, and isn't used. A position from an
IP address is never used. When
Nominatim finds no address, a **Photon** server of your own is asked, if
you set `photon_url` under `options`. When neither finds one, **OpenCage**
is asked, if you give it a key (`amass secrets set OpenCage apikey`).
OpenCage takes its key only in the request's URL, so Amass never logs that
URL, and asks OpenCage not to record the request. OpenCage's free trial is
for testing only. Last, **Overture-Addresses** takes the nearest of Overture
Maps' address points with a house number within 50 m. It reads only the
parts of Overture's address files near the position, as it does for
places, and needs nothing set up. Overture's addresses come from many open
address datasets and cover some countries fully, others in part or not yet.

!!! note
    A photo's position can be a private home, such as a staff member's photo
    in a published document. Its address is stored like any other, so treat
    those addresses with care when you share what Amass found.

## :material-ip-network-outline: Where an IP address is

Two keyless data sources place each IP address of the run's footprint in a
city, stored as a GeoLocation the address links to, with an uncertainty of
25 km. Each source's position is kept, so where they disagree you see both.
They run on their own; there's nothing to set up.

- **DB-IP** looks the address up in DB-IP's free IP to City Lite database.
  The engine downloads the database (about 130 MB) into the Amass output
  directory the first time it needs it and the next month's once it's out.
  Addresses are looked up in the file, so none is sent anywhere.
  [IP Geolocation by DB-IP](https://db-ip.com), under the Creative Commons
  Attribution 4.0 licence.
- **RIPE-IPmap** asks the RIPE NCC's IPmap service, at most once a second.
  On every run it asks only the engines that read what is already known.
  On an active run (`-active`) it also asks the engines that have RIPE
  Atlas probes ping the address, and only about an address your scope
  names itself.

An address placed only in a country, without a city, is left without a
position. A position from an IP address is never taken for a street
address's.

Two more sources state only a country, as a check on the others:

- **Geofeed** reads the geofeed (RFC 8805) a network's registration names,
  the owner's own statement of where its addresses are. The RDAP data source
  keeps the feed's address with the registration. A feed's line counts only
  for the network whose registration names the feed. Each feed is fetched at
  most once a day. It's keyless.
- **IPinfo** asks IPinfo Lite, IPinfo's free API, for the country. It needs a
  free token, stored as its `apikey` as shown above
  (`amass secrets set IPinfo apikey`).

Each source's country is kept with the address. When they name different
countries, the address's details in the explorer and the `get_asset` tool
say so: "The sources disagree: DB-IP and RIPE-IPmap say US; the network's
own geofeed says DE."

## :material-office-building-marker-outline: Facilities and headquarters

Two data sources give positions straight from the record, with no
geocoder involved:

- **PeeringDB** lists the facilities (data centres and colocation sites)
  each network is present at. For an autonomous system the run reaches,
  Amass stores up to 50 of them, each with its street address, the
  position PeeringDB gives it, and the organization operating it. A
  facility's operator is a provider the network uses, not its owner.
- **Wikidata** gives an organization's headquarters: the street address at
  the position Wikidata records, or the position alone when Wikidata names
  no street address. Wikidata's precision becomes the position's
  uncertainty.

## :material-storefront-outline: What is at a street address

Once an address has a position, **Overture-Places** looks for the places
Overture Maps lists at it: businesses and other places, from Overture's open
map of places. It's keyless and there's nothing to set up.

- A place is matched by the address it lists: its country, house number,
  street and unit. A place nearby at another address isn't matched. An
  address without a unit matches only places without one, so the tenants of
  a large building aren't each taken for the building.
- Only places that are named, not closed for good, and that list a website
  are kept. Each is stored as an organization at the address.
- The websites a place lists are weighed only as supporting evidence. Their
  domains are left as candidates for you to review. They're never brought
  into scope by this alone.

Overture publishes its places as large files. Amass reads only the small
parts of them that cover the address, and keeps each file's index on disk
until the next monthly release. Overture's places are under the Open Database
License (ODbL); credit Overture Maps Foundation when you share them.

## :material-domain: Organizations registered at a street address

Two registers name the organizations whose registered address is a street
address Amass finds. An organization is kept only when its address has the
same house number, street and unit. One registered at a nearby address isn't
kept.

- **IRS-EO-BMF** reads the IRS's monthly file of US tax-exempt
  organizations. It downloads the file of the address's state once a month
  and keeps it on disk. Each organization is stored with its EIN. It's
  keyless; there's nothing to set up.
- **Companies-House** searches the UK's register of companies for the
  active companies at the address's postcode. Each company is stored with
  its company number. It needs a free API key from Companies House's
  developer hub:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set Companies-House apikey
```

An address that more than ten organizations use, such as an accountant's or
a registered agent's, is reported as shared. Neither source stores any
organization for it.

## :material-tune: How long results are reused

Each data source's TTL is set in its transformation, in
minutes:

```yaml
transformations:
  FQDN->Shodan:
    ttl: 10080
```

## :material-table: Available Data Sources

These data sources require credentials. The TTL column is
a suggested transformation `ttl` in minutes.

| Source | Cred Type | TTL |
| :--- | :--- | :---: |
| 360PassiveDNS | API Key | 3600 |
| ASNLookup | API Key | 1440 |
| Ahrefs | API Key | 4320 |
| AlienVault | API Key | 1440 |
| BeVigil | API Key | 1440 |
| BigDataCloud | API Key | 1440 |
| BinaryEdge | API Key | 10080 |
| BufferOver | API Key | 1440 |
| BuiltWith | API Key | 10080 |
| C99 | API Key (multi-acct) | 4320 |
| CertCentral | User + API Key | 1440 |
| Chaos | API Key | 4320 |
| CIRCL | User + Password | 1440 |
| Companies-House | API Key | 1440 |
| DNSDB | API Key | 4320 |
| DNSRepo | API Key | 1440 |
| Detectify | API Key | 1440 |
| FOFA | User + API Key | 10080 |
| FullHunt | API Key | 1440 |
| GitHub | API Key | 4320 |
| GitLab | API Key | 4320 |
| HackerTarget | API Key | 1440 |
| Hunter | API Key | 1440 |
| IntelX | API Key | 1440 |
| IPdata | API Key | 1440 |
| IPinfo | API Key | 1440 |
| LeakIX | API Key | 1440 |
| Netlas | API Key | 1440 |
| PassiveTotal | User + API Key | 10080 |
| PentestTools | API Key | 10080 |
| PublicWWW | API Key | 10080 |
| SecurityTrails | API Key | 1440 |
| Shodan | API Key | 10080 |
| URLScan | API Key | 1440 |
| VirusTotal | API Key | 10080 |
| WhoisXMLAPI | API Key | 1440 |
| Yandex | User + API Key | 1440 |
| ZETAlytics | API Key | 1440 |
| ZoomEye | User + Password | 1440 |

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
