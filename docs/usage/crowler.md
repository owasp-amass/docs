# :material-spider: The CROWler

The [built-in crawler](websites.md#the-built-in-crawler) reads a page's HTML and
nothing more, so it misses what a site builds with JavaScript.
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
- A site whose robots.txt Amass can't read isn't handed over. The CROWler
  then reads the file for itself, in its browser. If the browser can't get
  it, the CROWler crawls the site without its rules.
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
- The browser reads a site whatever its certificate, as the built-in crawler
  does: a site with an expired or self-signed certificate is still one to
  find. Amass asks for this of the sites it hands over and of no others
  (`accept_insecure_certs`).
- When the browser can't reach a site at all, the CROWler ends the crawl
  with the reason, and the site goes back to the built-in crawler.
- A crawl that a time limit stops, the CROWler's own or `wait`, keeps the
  pages it read until then. The engine's log line for the site then says why
  the crawl stopped.
- Amass then removes the source again. It never touches a source it didn't
  add: a site your CROWler already holds is left to the built-in crawler.

Amass needs version 2.3.4 of the CROWler or later. The log says so when yours is
older, and the built-in crawler reads the sites.

To run one beside Amass with Docker Compose, use
[`./scripts/up --crowler`](../docker/crowler.md), which sets everything below.

## What the CROWler must keep

What Amass stores of a page depends on what the CROWler keeps of it. Two
settings in the CROWler's own configuration matter:

| CROWler setting | What it keeps | Without it |
| --- | --- | --- |
| `crawler.collect_html` | Each page as the browser built it | Pages are stored with their titles and links only |
| `crawler.collect_events` | The browser's network log, which holds the answer each page came with, its headers and what the page asked for | Pages are stored with their titles and links only |

Turn both on. The engine's log says once in an enumeration what the CROWler
doesn't give. A page's answer (its status and headers) is stored only when
the CROWler gives the answer's status, and the log says so when it doesn't.
Set `crawler.collect_content` to `false` as well unless you need it. With it
on, the CROWler keeps one copy of pages whose text is the same, whatever
their HTML.

## When the built-in crawler takes over

The built-in crawler is always the fallback. It crawls a site whenever the
section can't be used, the account isn't stored, the CROWler isn't ready or
doesn't take the site, the crawl ends in an error or reads no page, or the site
sent the browser a challenge. The engine's log says which.

Two things differ from the built-in crawler. The CROWler paces its own
browser, so Amass's pacing of probes doesn't apply to it. And its requests
come from the CROWler's address, which is another machine's when you run the
CROWler elsewhere.

## Settings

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
Its `crawler.max_links` setting caps how many pages it reads of a site. Set it
to `0` to let `crawler.processing_timeout` alone bound a site. The CROWler waits
3 seconds at least for a page and between pages, whatever its `delay` and
`interval` settings say.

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

## Library versions from the running page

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
site, as it does all the
[software it identifies](websites.md#software-as-assets). The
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

The Compose deployment gives the CROWler the rules and the plugin. For a
CROWler of your own, copy two files from the
[Compose repository](https://github.com/owasp-amass/amass-docker-compose):
`crowler/rules/amass-libraries-ruleset.json` into a directory your CROWler's
`rulesets` setting loads, and `crowler/plugins/amass_library_version.js`
into one its `plugins` setting loads. Give the plugins path as a file
pattern, such as `./plugins/*.js`: the CROWler loads nothing from a path
that names a directory. The engine's log line for each site counts the
libraries stored (`libraries=`).

## Screenshots of a site's start page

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

### How a screenshot travels from the CROWler to the Explorer

This is the whole path, for anyone running the CROWler or Amass on other
machines or changing how they share storage. What is said of the CROWler
was read in its code and seen in a live run of version 2.3.2.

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
