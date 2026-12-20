# :material-sword-cross: attack

What an attacker could do with what Amass found, step by step: attack paths
that chain the other lenses' findings from a way in to an outcome, each step
with its MITRE ATT&CK techniques, what it rests on and the fix that breaks
it. Part of [`amass lens`](../lenses.md).

```bash
amass lens attack -d example.com
amass lens attack -org "Example Corp"
amass lens attack -d example.com -path 2
amass lens attack -d example.com -format json
```

It is a plan only. Nothing is tested, probed or contacted, it gives no
exploit detail, and the people a path could reach are counted, never named.

## What you get

The paths, most likely first, and the fixes that break the most of them.
A path is made of steps, and each step is one rule applied to what the
lenses found:

- **Ways in:** claimable aliases ([dangling](dangling.md)), expired domains
  still in use, mail anyone can send ([email](email.md)), lookalikes held by
  someone else ([lookalikes](lookalikes.md)), exposed remote access,
  management systems and logins ([exposure](exposure.md)), software with
  known vulnerabilities ([vulnerable](vulnerable.md)), leaked credentials,
  exposed files, and DNS that tells too much.
- **Moving on:** leaked credentials meeting an exposed login, weak login
  pages ([headers](headers.md)), and certificates users learn to click past
  ([certificates](certificates.md)).
- **Outcomes:** phishing the organization's people ([contacts](contacts.md)),
  data in open buckets or exposed databases, losing control of its domains,
  a foothold inside its own network ([network](network.md)), and the data
  its declared subprocessors hold ([vendors](vendors.md)).

There are twenty-one rules. Each has its ATT&CK techniques, the lens finding
kinds it reads, how likely each makes the step, its fix, and when it can be
wrong. Techniques are cited as ATT&CK version 20.1 names them. A step has
one tactic, and can use techniques of other tactics: forged mail is a step
of Initial Access that uses Phishing and, from the Stealth tactic, Email
Spoofing. An export that says which tactics a technique belongs to, such
as a STIX bundle, gives the technique's own.

## Example

An illustrative run:

```text
Attack paths of example.com: 5 paths from 9 findings.
A plan only: nothing was tested, probed or contacted. People are counted, never named.
Lenses that stopped early (their findings are partial): exposure

1. [high] Data in an open bucket: someone reads data the organization holds
   1. Data in an open bucket (high) · T1530 Data from Cloud Storage
      Storage buckets of the organization are publicly readable: example-files.
      Fix: Make the buckets listed private, and serve what must be public through a CDN.

2. [high] Mail anyone can send → Phishing the organization's people: someone deceives
   staff, students or customers in the organization's name
   1. Mail anyone can send (high) · T1566 Phishing; T1684.002 Social Engineering: Email Spoofing; ...
      example.com sends mail without a policy that makes receivers reject forgeries: ...
      Fix: Publish SPF and DKIM for every sending service, then move DMARC to p=quarantine or p=reject.
   2. Phishing the organization's people (high) · T1566.001 Phishing: Spearphishing Attachment; ...
      The database knows 40 people and mailboxes of the organization: ...
      Fix: Break the step before this one (mail policy, the lookalike, the claimable name), ...

Fixes that break the most paths:
- Mail anyone can send (breaks 1): Publish SPF and DKIM for every sending service, ...

Show one path in full with -path <number>.
```

## Reading it

- **A path is as likely as its weakest step.** Paths are ranked by
  likelihood, then by how much their outcome matters. High means a finding
  was confirmed (such as a takeover check matching a service's "unclaimed"
  page). Low means it is only possible.
- **A way in that leads nowhere is still listed,** ending at what it gives
  (such as knowing more of the organization's layout), so nothing found is
  lost.
- **`-path <number>`** shows one path in full: what each step rests on, its
  findings, and when it can be wrong.
- **Vulnerable software is named with where it runs,** such as
  `nginx 1.18.0 · 2 CVEs, 1 known exploited on www.example.com:443`. The
  graph explorer draws it the same way: the host, the service listening on
  it, and the product the service runs (the stored product when there is
  one), so each can be opened. Clicking the step lists every vulnerability
  it rests on, known exploited first, each with its score and a link to
  NVD: those matched by version from the data file, and those stored in the
  database by another tool or a contribution (marked as stored).
- **The fixes come first for a defender.** Each fix removes one step, and
  the list starts with the fixes that break the most paths.
- **A lens that could not be read, or stopped early,** is named at the top:
  the plan is then partial.

The graph explorer draws the same paths (see
[Investigate with AI](../../guides/investigating-with-ai.md)), and an
assistant can ask for them through the MCP server's `plan_attack_paths` tool.
