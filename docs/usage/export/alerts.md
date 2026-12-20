# Alerts

Tell a channel, a pager or an automation platform of what is new.

## Alerts, for a channel or a pager

```bash
amass export alerts -org "Example Corp" -to slack
amass export alerts -org "Example Corp" -to slack -apply
```

`alerts` tells people of the findings they have not been told of before.
The first command above only prints what it would send. The second sends
it. Run it after each enumeration and a channel hears of what is new and
nothing twice.

| Destination | What is sent |
|---|---|
| `slack` | A message listing the new findings, through an incoming webhook |
| `teams` | A card listing the new findings, through a Workflows webhook |
| `pagerduty` | One event for each new finding, which PagerDuty turns into an alert |
| `soar` | One container for each new finding in Splunk SOAR, holding an artifact for its asset |
| `webhook` | Signed JSON for an automation platform (a SOAR such as Tines, Torq or Shuffle) to act on |

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are sent |
| `-to <destination>` | `slack`, `teams`, `pagerduty`, `soar` or `webhook`, or several separated by commas |
| `-apply` | Send. Without it, what would be sent is printed and nothing is sent |
| `-min-severity <severity>` | The least severe finding sent: `high` (when not given), `medium`, `low` or `info` |
| `-kinds <kind,kind>` | Send only the findings of these kinds, whatever their severity unless `-min-severity` is given too |
| `-proposals` | Send the proposals newly awaiting review in place of a subject's findings |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

Store the destination's secret before the first `-apply`:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Slack secret
```

| Destination | Its secret |
|---|---|
| `slack` | `Slack secret`: the incoming webhook's address |
| `teams` | `Teams secret`: the Workflows webhook's address |
| `pagerduty` | `PagerDuty apikey`: the integration's routing key (Events API v2) |
| `soar` | `SOAR apikey`: an automation user's token |
| `webhook` | `Webhook secret`: the webhook's address; and `Webhook apikey`: the key requests are signed with, at least 16 characters |

A webhook's address lets anyone who has it post to the channel, so it is
stored as a secret and never written in the configuration file. Slack and
Teams have no settings at all. PagerDuty has two, both optional:

```yaml
options:
  export:
    pagerduty:
      url: "https://events.eu.pagerduty.com/v2/enqueue"
      resolve: "true"
```

`url` is for an account outside the US region. `resolve` lets a finding
that is gone resolve its alert; without it nothing is ever resolved.

### Only some kinds of finding

```bash
amass export alerts -org "Example Corp" -to slack \
  -kinds declared_subprocessor -apply
```

`-kinds` sends only the findings of the kinds it names, the `kind` of a
[finding record](siem.md#the-record). The example tells a channel when a
third party appears on one of the organization's own subprocessor lists, and
resolves the alert when it leaves the list. Those findings are rated `low`,
below the default floor, so without `-kinds` they would need
`-min-severity low`, which also sends every other low finding.

### Splunk SOAR

`-to soar` gives each new finding to Splunk SOAR through its REST API, as
a container holding one artifact for the asset the finding is about:

```bash
amass export alerts -org "Example Corp" -to soar -apply
```

```yaml
options:
  export:
    soar:
      url: "https://soar.example.com"
      label: "events"
      resolve: "true"
```

`url` is the SOAR instance. `label` is the label the containers are
given, `events` when it is not set; give one your playbooks run on.
`tenant` is the tenant's number, where tenants are on. `resolve` closes
the container of a finding that is gone; without it nothing is closed.

The secret is the token of an automation user (**Administration** ›
**User Management** › **Users**), which needs to create and edit
containers:

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export SOAR apikey
```

- **A finding is one container.** Its source data identifier is the
  finding's fingerprint, so SOAR refuses a second container for it, and a
  run never makes two, even with the memory of what was sent gone.
- **The artifact names the asset as playbooks look for it.** An address is
  `destinationAddress`, a URL `requestURL` and a host name
  `destinationDnsDomain`, with the port of the service it was found on as
  `destinationPort`. The rule, the vulnerability and the subject are the
  custom strings `cs1`, `cs2` and `cs3`, and the whole finding is in the
  artifact's `data`.
- **Severity** is SOAR's `high`, `medium` or `low`; Amass's `info` is
  `low`.
- [`amass export check -to soar`](../export.md#check-what-is-set-up) asks
  the instance for one container, which shows the token works without
  making one.

### A signed webhook, for automation

`-to webhook` posts JSON to a webhook of your own, such as a Tines, Torq or
Shuffle workflow's, fifty findings a request:

```json
{
  "schema": "amass.alert/1",
  "event": "findings",
  "subject": "example.com",
  "sent_at": "2026-12-15T12:00:00Z",
  "findings": [
    {"fingerprint": "…", "severity": "high", "headline": "…",
     "title": "…", "asset": "…", "rule": "…", "fix": "…"}
  ]
}
```

A finding that is gone is told as an event `resolved`, with the
fingerprints of what went in `resolved`, so that a workflow can close what
it opened. Each request is signed, so that the workflow can tell it came
from Amass and was not replayed:

| Header | What it holds |
|---|---|
| `X-Amass-Timestamp` | When the request was made, in Unix seconds |
| `X-Amass-Signature` | `sha256=` and the hex of HMAC-SHA256, keyed with `Webhook apikey`, of the timestamp, a dot and the body |
| `X-Amass-Event` | `findings` or `resolved` |
| `X-Amass-Delivery` | The same for the same findings of the same subject, to drop a repeat |

Compute the signature over the body exactly as it arrived, compare it in
constant time, and refuse a timestamp more than a few minutes old.

How it avoids repeats, and what else to know:

- **It remembers what it sent.** What each destination was told about
  each subject is kept in `alerts.json`, beside the review journal in the
  output directory. Only you can read it, and it holds fingerprints, not
  findings. Delete it and everything is sent once more.
- **A hundred a run.** One run sends at most 100 findings, so a first run
  against a large subject does not flood a channel. The rest go with the
  next run, and the command says how many wait.
- **What is gone is forgotten.** A finding that was sent and is no longer
  reported is dropped from the memory, so it is sent again if it comes
  back. When a limit stops a lens early, nothing is taken to be gone.
- **Several destinations at once.** `-to slack,pagerduty` tells each of
  them. Each is told only what it was not told before, and remembered on
  its own, so a destination added later is sent everything once. When
  one fails, the others are still told, and the command names the one
  that failed.
- **Teams needs a Workflows webhook.** The older connector webhooks, which
  Microsoft has retired, took another format.
- **No people.** A finding about a person says how many, never who.
- **What was collected cannot write markup.** Text from the systems Amass
  observed is escaped, so it cannot mention a channel or make a link.

### New proposals

```bash
amass export alerts -proposals -to slack -apply
```

With `-proposals`, alerts tell of the proposals newly awaiting a person's
decision, most pressing first, as `amass review proposals -pending` ranks
them. No `-d` or `-org` is needed. Each proposal's severity says how pressing
it is:

| Severity | Proposals |
|---|---|
| `high` | Merges and identity corrections, which settle which organization is which |
| `medium` | Proposals that bring assets in, and proposals with a score of 0.8 or more |
| `low` | The other proposals |
| `info` | Merges the enumeration applies itself when it ends |

`-min-severity` defaults to `low` here, so the merges an enumeration applies
itself aren't sent. With PagerDuty and `resolve` on, a proposal decided
since it was sent resolves its alert. What each destination was told of
proposals is remembered apart from any subject's findings.

See [Exports](../export.md) for the other systems Amass works with.
