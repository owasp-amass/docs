# :material-spider: The CROWler

Amass's own crawler reads a page's HTML as the site sends it.
[The CROWler](https://github.com/pzaino/thecrowler) opens each page in a real
browser, so it also finds what a site builds with JavaScript. It is heavier, so
it is optional:

```bash
./scripts/up --crowler
```

The first start downloads version 2.3.3 of it, which takes a few minutes, and
adds seven containers, four of them browsers. Each browser uses a processor core
and up to about 2 GB of memory while it crawls. `CROWLER_BROWSERS` in `.env` sets
another number, from 1 to 8.

`./scripts/up --no-crowler` stops it.

## What it changes

Active enumerations hand the CROWler the live sites in scope, and Amass's own
crawler reads any site the CROWler cannot. Passive enumerations crawl nothing.
Its requests leave from your computer, as the engine's do, and nothing of it can
be reached from outside.

`up` turns it on by adding this to `config/config.yaml`, unless a `crowler`
section is there already:

```yaml
options:
  crowler:
    url: "http://crowler-api:8080"
    allow_http: true
    wait: 25m                 # how long one site may take
    images: /crowler-images   # where Amass finds its screenshots
```

Remove the section to stop using it. [The CROWler](../usage/crowler.md) explains
what Amass takes from it, and how to use one that runs elsewhere.

## Screenshots

The CROWler takes a picture of each site's start page. The
[graph explorer](../usage/viz.md) shows it with that page's details. Without the
`images` line, no screenshot is kept.

Screenshots older than 30 days are removed at each start. `CROWLER_IMAGE_DAYS` in
`.env` sets another number of days, and `0` keeps them all.

## Versions of page libraries

On each page, the CROWler reads which version of jQuery, Bootstrap, AngularJS and
CKEditor is running. Amass then treats it as software of the host, and the
[vulns](../usage/lenses/vulnerable.md) lens checks it. See
[how it is read](../usage/crowler.md#library-versions-from-the-running-page).

## Remove its data

Its database and screenshots are Docker volumes, removed while the stack is
stopped. They hold nothing you need:
Amass stores what it uses.

```bash
./scripts/down
docker volume rm amass_crowler-db amass_crowler-images
```
