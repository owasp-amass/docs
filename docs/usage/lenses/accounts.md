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
    and aren't attributed to the organization by the rules.

  With a main model configured, a lead whose profile has a word in common
  with the organization (its name, its addresses, its domains) is judged by
  the model. With automatic attribution, the model decides an
  organization's lead on its own when it's at or above the attribution bar:
  relevant verifies the lead and links it to the organization, unrelated
  rejects it. Either is recorded in the review journal as an automatic
  decision you can undo (see below). Every less certain judgment, and every
  judgment of a person's lead, is shown beside the lead for you to weigh. A
  lead with nothing in common is shown as judged unrelated by rule, without
  asking. At most 30 leads are judged in an enumeration.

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
- `amass review accounts -d <domain>` records review proposals for the
  accounts derived from profile URLs, and for the organization's leads, with
  the model's judgment beside each. Approving a lead (`amass review approve
  -proposal <id>`) links it to the organization as a verified account;
  `amass review retract` makes it a lead again, and rejecting it leaves it a
  lead. The model's own decisions are listed the same way, under its name:
  retract a link it made to make the lead a lead again, approve a lead it
  rejected to link it, or retract its rejection to decide the lead yourself.
  Once you have decided a lead, or taken it back for review, no later run
  decides it for you. Verified profiles are already observations, and
  people's leads aren't proposed.
- Handles tie an organization to its presence on third-party platforms — useful
  for attribution and for spotting impersonation accounts.

## See also

- [`web`](web.md) · [`identifiers`](identifiers.md)

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
