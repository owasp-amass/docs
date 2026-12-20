# :material-cellphone: apps

The mobile apps of a domain or organization: the Apple and Android apps its
sites declare, and the apps a store lists it as making, with each app's name,
maker and latest release. Part of [`amass lens`](../lenses.md).

```bash
amass lens apps -d example.com
amass lens apps -org "Example Corp"
```

## What you get

One line per app, Android apps first, then Apple apps:

- **The app's ID**: an Apple app ID (team ID and bundle ID) or an Android
  package name.
- **What a store lists**, when Amass looked the app up: its name, its maker
  and its latest stored release, with the release date.
- **The sites that declare it**: the hosts whose app-association files
  (`apple-app-site-association`, `assetlinks.json`) or web app manifest name
  the app.

An app only a store lists, with no site declaring it, is reported too, as
long as the store names the subject as its maker.

## Example

An illustration, not a real run:

```text
Mobile apps of example.com and example corp: 2 app(s) (14 reads).

  Android app com.example.app; declared by www.example.com
  Apple app ABCDE12345.com.example.app: Example, by Example Corp; latest release Example 4.2 (2026-11-02); declared by www.example.com

These are stored apps and store listings, not a live lookup.
```

## Reading it

- **An app its sites declare** is one the organization says is its own: the
  association file lets the app open the site's links, which only the site's
  owner can set up.
- **The store's details** come from the Apple App Store lookup, which reads an
  app the sites declare. Android apps aren't looked up in a store, so they
  show only their package name.
- These are **stored assets, not a live lookup**: a release newer than the
  last run isn't shown.

## See also

- [`web`](web.md) · [`identifiers`](identifiers.md) ·
  [`vendors`](vendors.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
