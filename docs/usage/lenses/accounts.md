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
  - **verified:** somebody other than the profile's writer vouches for it.
    The platform proved the domain as the handle, the platform verified the
    domain the profile names (GitHub's verified badge), or a page of one of
    your hosts links to the profile. The lens shows who vouched, and marks
    the accounts of people in the footprint.
  - **lead:** nobody else vouches for it. Two people can hold one handle, and
    whoever holds it writes the profile, so a profile that names your
    website, an address at your domain or your organization's name is still
    a lead: an impostor's profile says the same. The lens shows what the
    profile says of itself. Leads are listed apart, don't count toward the
    platform totals, and aren't attributed to the organization by the rules.
    Nothing more is read from a code-host organization that is a lead: its
    repositories, members and websites wait until it's verified.

  With a main model configured, a lead whose profile has a word in common
  with the organization (its name, its addresses, its domains) is judged by
  the model. The model reads what the profile says of itself, so "relevant"
  is advice, shown beside the lead for you to weigh, however sure the model
  is. With automatic attribution, an "unrelated" at or above the attribution
  bar rejects an organization's lead, recorded in the review journal as an
  automatic decision you can undo (see below). A lead with nothing in common
  is shown as judged unrelated by rule, without asking. At most 30 leads are
  judged in an enumeration.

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
- Check a lead before acting on it. A link back to the organization on the
  profile isn't enough, since its writer chose it: look for a link to the
  profile from the organization's own site. An active enumeration that reads
  the site finds such links and verifies the profile by itself.
- `amass lens accounts -d <domain>` records review proposals for the
  accounts derived from profile URLs, and for the organization's leads, with
  the model's judgment beside each. Approving a lead (`amass review approve
  <id>`) links it to the organization as a verified account;
  `amass review retract` makes it a lead again, and rejecting it leaves it a
  lead. The model's rejections are listed the same way, under its name:
  approve a lead it rejected to link it, or retract its rejection to decide
  the lead yourself.
  Once you have decided a lead, or taken it back for review, no later run
  decides it for you. Verified profiles are already observations, and
  people's leads aren't proposed.
- Handles tie an organization to its presence on third-party platforms — useful
  for attribution and for spotting impersonation accounts.

## See also

- [`web`](web.md) · [`ids`](identifiers.md)

---

*© 2027 Jeff Foley — Licensed under Apache 2.0.*
