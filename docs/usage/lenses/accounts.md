# :material-account-multiple-outline: accounts

The platform accounts (code hosts, social media and the like) a domain or
organization has: those computed from the profile URLs stored for it, and the
profiles the collectors stored. Part of
[`amass lens`](../lenses.md).

```bash
amass lens accounts -d owasp.org
amass lens accounts -org "Example Corp"
```

## What you get

Each account, with its platform, handle and profile page, comes from two
places:

- **Profile URLs** in the database: a `github.com/<org>` link becomes a GitHub
  account, and so on.
- **Stored profiles:** during an enumeration, Amass checks public platforms
  (Keybase, Mastodon, Bluesky, Docker Hub, Codeberg, DEV, Telegram, Linktree,
  GitHub, GitLab) for handles taken from the footprint. These are the
  organization's handles and domain names, the local parts of its email
  addresses, and usernames found in its documents. Each profile it finds is
  stored as one of two kinds:
  - **verified:** the profile names one of the footprint's websites or email
    addresses, or the platform proved the domain as the handle. The lens shows
    what tied it, and marks the accounts of people in the footprint.
  - **lead:** the profile only shares the handle. Two people can hold one
    handle, so leads are listed apart, don't count toward the platform totals,
    and are never attributed to the organization.

When nothing has been collected, the lens reports none.

## Example

Run against `owasp.org`:

```text
Platform accounts of owasp.org and open web application security project:
0 account(s) on 0 platform(s).

No platform account is recognizable from the stored URLs.
```

A populated result groups accounts by platform (GitHub, LinkedIn, X, Mastodon,
and so on), each with the handle and the URL it was derived from. OWASP's
public profiles exist on the web, but none had been collected as stored URLs in
this run — enumerating the project's pages, or its `web` surface more deeply,
would surface them.

## Reading it

- Accounts derived from **profile URLs** grow with the web collection
  ([`web`](web.md)). Stored profiles grow with the email addresses and
  documents collected.
- Check a lead before acting on it, for example by looking for a link back to
  the organization on the profile.
- Only accounts derived from profile URLs become review proposals
  (`amass review accounts`). Stored profiles are already observations.
- Handles tie an organization to its presence on third-party platforms — useful
  for attribution and for spotting impersonation accounts.

## See also

- [`web`](web.md) · [`identifiers`](identifiers.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
