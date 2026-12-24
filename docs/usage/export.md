# :material-export: Exports

`amass export` writes what Amass found, what changed, what the subject holds
and how that differs from your own inventory, as records another system
reads, as one STIX bundle, a MISP event or a SARIF log. It also tells a
channel or a pager of what is new, keeps tickets, and writes what other
tools are aimed with: target lists, Nmap XML, a Burp scope, a ZAP context,
wordlists, an ATT&CK Navigator layer and a BloodHound graph, and the
findings for a pentest report in SysReptor or Faraday, and draws charts of
it. It only reads the [Asset Database](../asset_db/index.md): nothing is
collected, and nothing there is changed.

## The systems Amass works with

| System | What Amass does | Command | Page |
|---|---|---|---|
| Splunk, Elastic, Microsoft Sentinel | Sends findings, changes, differences and assets | `amass export findings -to splunk` | [SIEMs](export/siem.md) |
| An inventory or a CMDB, as a file | Compares what was found with it | `amass reconcile -inventory` | [Inventory](export/inventory.md) |
| Nuclei, Nessus, Greenbone or OpenVAS results | Shows what a scan did not cover | `amass reconcile -scan` | [Inventory](export/inventory.md#what-a-scan-covered) |
| NetBox, ServiceNow, Jira Service Management Assets | Compares with it, writes files for its import, adds what it lacks | `amass reconcile -from netbox` | [CMDBs](export/cmdb.md) |
| Route 53, Cloudflare, Azure DNS, Google Cloud DNS | Compares with the account's zones | `amass reconcile -from route53` | [Cloud](export/cloud.md) |
| AWS, Azure, Google Cloud | Compares with the account's public addresses, and finds names left pointing at released ones | `amass reconcile -from aws-ips` | [Cloud](export/cloud.md#cloud-accounts-public-addresses) |
| A TAXII server, OpenCTI | Adds a STIX bundle | `amass export stix -to opencti` | [Threat intelligence](export/threat-intel.md) |
| MISP | Puts in an event | `amass export misp -to misp` | [Threat intelligence](export/threat-intel.md#a-misp-event-for-threat-intelligence-sharing) |
| DefectDojo | Imports the findings as a SARIF log | `amass export sarif -to defectdojo` | [Vulnerabilities](export/vulnerabilities.md) |
| Slack, Microsoft Teams, PagerDuty | Tells people of new findings | `amass export alerts -to slack` | [Alerts](export/alerts.md) |
| Splunk SOAR | Opens a container for each new finding, and closes it when the finding is gone | `amass export alerts -to soar` | [Alerts](export/alerts.md#splunk-soar) |
| Another SOAR or automation platform | Sends new findings as signed JSON | `amass export alerts -to webhook` | [Alerts](export/alerts.md#a-signed-webhook-for-automation) |
| Jira, ServiceNow, GitHub, GitLab | Opens, updates and closes a ticket for each finding | `amass export tickets -to jira` | [Tickets](export/tickets.md) |
| Scanners, Burp Suite, ZAP | Writes target lists, a scan file, a scope or a context | `amass export targets` | [Testing tools](export/tools.md) |
| ATT&CK Navigator, BloodHound | Writes a layer, or a graph | `amass export navigator` | [Testing tools](export/tools.md#an-attck-navigator-layer) |
| SysReptor, Faraday | Adds the findings to a project or a workspace | `amass export sysreptor -to sysreptor` | [Reports](export/reports.md) |

Each system is named in the [configuration file](../configuration/index.md)
under `options.export`, and its token or key is kept encrypted in the Asset
Database, never in that file:
[SIEMs](export/siem.md#send-the-records-to-a-siem) shows how.
`amass export check` says which are set up and answer.

## Check what is set up

```bash
amass export check
amass export check -to misp,github
```

`check` makes each system the exports send to or read from as the export
would, from the configuration and the stored secrets, and says what it
found:

| State | Meaning |
|---|---|
| `ok` | It answers, and takes the credentials |
| `ready` | It is set up; it was not contacted, since the only way to reach it is to send to it (a chat channel, PagerDuty, a webhook, a SIEM's collector) |
| `unreachable` | It is set up, and did not answer or refused the credentials: what it said is shown |
| `problem` | A setting is wrong or a secret is missing |
| `not set up` | It has no settings or secrets (shown for a system `-to` names) |

To ask a system, `check` makes one read that changes nothing, such as
asking MISP its version or GitHub for the repository. It sends nothing and
changes nothing. A system with no settings and no secrets is only counted,
unless `-to` names it, and then `check` says what it lacks. AWS and Google
Cloud accounts are also set up by the credentials their own tools read
from the environment, so `check` asks them when those are there.

The command fails when a system that is set up, or named, is not usable,
so a script or a CI job can run it before an export. `-format jsonl`
writes one JSON object a system.

!!! warning "Keep the output private"
    The records say where an organization is weak. A file written with `-o`
    can be read only by you; treat what you forward the same way.

## Deliver everything after a run

`amass export run` does every delivery you list in the configuration, one
after another, so that one line after an enumeration, in a cron job or a
CI step, sends everything where it goes:

```yaml
options:
  export:
    run:
      findings: [splunk]
      changes: [splunk]
      tickets: [jira]
      alerts: [slack, soar]
```

```bash
amass export run -d example.com
amass export run -d example.com -apply
```

The first command is a preview: nothing is sent anywhere, and it shows
what each delivery would do. The second delivers. Each system is set up as
it is for the export alone, with its settings under `options.export` and
its secret stored; [`amass export check`](#check-what-is-set-up) says
which are ready.

- **The order is fixed.** Findings, changes and the inventory go first,
  then STIX bundles, MISP events and SARIF logs, then the findings for
  SysReptor or Faraday, then tickets, and alerts last.
- **A failure stops nothing else.** A delivery that fails is named, the
  others are done, and the run ends with an error that lists each one
  that failed, so a scheduler sees it.
- **The run's flags are the exports' own.** `-since` is for the changes,
  `-min-severity` for the tickets, the alerts and the report tools, and
  the limits for every export. `-to`, `-o` and the reconcile flags are for
  the exports run alone.

The exports it runs are `findings`, `changes`, `inventory`, `stix`, `misp`,
`sarif`, `sysreptor`, `faraday`, `tickets` and `alerts`. Each goes to a
system or a list of them; alerts go to every destination listed at once,
each remembering what it was told.

### After every enumeration

```bash
amass export run -watch -apply
```

`-watch` keeps the command running. Each time an enumeration finishes, it
does the deliveries for each domain the enumeration was asked about, as
`amass export run -d <domain> -apply` would. It finds enumerations in the
[collection runs](../asset_db/collection_runs.md) Amass records in the
database, so it sees those started from the command line and those started
by an assistant alike.

- **Only finished enumerations count.** One that was stopped with work
  left is passed over.
- **It starts from now.** The first time it runs, it delivers only for
  enumerations that finish after that. It keeps its place in
  `export-run.json` beside the review journal, so a restart neither
  repeats a delivery nor misses one.
- **A failure is said, not retried.** A delivery that fails is named in
  its output, and the watcher goes on; trying again would send twice what
  went.
- **Without `-apply` it previews**, as `amass export run` does.
- **Each domain's deliveries have `-timeout`**, eight minutes unless you
  give another.

With the Compose stack, the `deliver` service runs it with `-apply`. It is
in its own profile, so nothing starts it until you do:

```bash
docker compose --profile deliver up -d deliver
docker compose logs -f deliver
```

## Through an assistant

An assistant connected to the [MCP server](../ai/index.md) can ask for the
same records with the `export_findings`, `export_changes` and
`export_inventory` tools, to list or count them or to put them in a ticket
or a report, and for the bundle with `export_stix`. Each gives 100 records
or objects unless the assistant asks for more (at most 500) and says how
many there are in all. `export_findings` gives the most severe first, and
`min_severity` leaves out the less severe; `export_changes` takes
`since_days`; `export_inventory` takes a `kind`, such as `certificate` or
`service`, and counts what is held of every kind. `export_stix` takes
`include` and `tlp` as the command does: a bundle it had to cut short is
not whole, and it says so. There is no tool for `sarif`: `export_findings`
gives an assistant the same findings. There is none for `alerts` or
`tickets` either: telling people is yours to do.

An assistant can also ask for what aims other tools at a subject:

| Tool                | What it gives                                   |
|---------------------|-------------------------------------------------|
| `export_targets`    | A target list, or with `format` an Nmap XML file, a Burp scope or a ZAP context |
| `export_navigator`  | The ATT&CK Navigator layer                      |
| `export_bloodhound` | The BloodHound graph                            |
| `export_report`     | The findings for a report tool; `tool` is `sysreptor` or `faraday` |
| `export_wordlist`   | A wordlist; `include` is `labels`, `paths` or both |

Each answers with a short summary and then the file, exactly as the
command of the same name writes it. `export_targets` and
`export_bloodhound` take `include`, `held_only` and `since_days` as the
commands take `-include`, `-held-only` and `-since`; `any_age` keeps every
service, as `-since all` does. `export_report` takes `min_severity`, and
`summary_only` for the findings counted by severity and kind without the
file. It gives the file only: giving findings to SysReptor or Faraday
stays with you, `-to` and `-apply`.

- **The scope file holds these tools too.** They are held to the scope
  file named in the configuration, as the commands are, and an
  engagement outside its dates is refused. The scope is read again for
  every answer, so a change to the file takes effect at once.
- **An assistant cannot choose the scope.** The tools take no scope
  file: only the one you configured counts.
- **With no scope file, nothing limits the answer.** The summary says
  so, and the assistant is told to tell you.
- **A file too large for an answer is not given in part.** The summary
  says how to ask for less, or to run the command yourself.
- **A provider's addresses are pointed out.** Without `held_only`, a list
  holds the addresses of the cloud, CDN or hosting providers the names
  point at; the summary's notes say how many, that only their holder may
  have them scanned, and that `held_only` leaves them out. `amass export`
  prints the same note.

The tools only read: they cannot send records to a SIEM, add a bundle to a
TAXII server, scan a target or send anything anywhere else. That stays
with `amass export` and `-to`, which you run. There is no tool for
`amass reconcile`, which compares with a file on your own disk, or a
system or an account read with your own credentials.

On the operator's connection, the `export_check` tool tells an assistant
what [`amass export check`](#check-what-is-set-up) tells you: which
systems are set up and answer. It contacts them as the command does, with
requests that only read, and never gives the assistant a credential.

## With the Compose stack

With the Compose stack, the `export` service writes to standard output, or
sends with `-to` once the system is in `config/config.yaml` and its secret is
stored:

```bash
docker compose run --rm export findings -d example.com > findings.jsonl
docker compose run --rm -T secrets set -set export Splunk apikey < hec.token
docker compose run --rm export findings -d example.com -to splunk
```

A bundle or a SARIF log is written the same way, and sent once `taxii` or
`defectdojo` is in `config/config.yaml` and its secret is stored:

```bash
docker compose run --rm export stix -d example.com > example.json
docker compose run --rm -T secrets set -set export TAXII apikey < taxii.token
docker compose run --rm export stix -d example.com -to taxii
docker compose run --rm export sarif -d example.com > example.sarif
docker compose run --rm -T secrets set -set export Slack secret < slack.hook
docker compose run --rm export alerts -d example.com -to slack -apply
```

With the stack, what alerts were sent is remembered in its `data`
directory.

A target list, an Nmap file, a Burp scope, a ZAP context, a Navigator
layer and a BloodHound graph are written to standard output. Run them with
`-T`, so that the summary on standard error stays out of the file:

```bash
docker compose run --rm -T export targets -d example.com > names.txt
docker compose run --rm -T export nmap -d example.com > example.xml
docker compose run --rm -T export burp -d example.com > burp-scope.json
docker compose run --rm -T export navigator -d example.com > layer.json
docker compose run --rm -T export bloodhound -d example.com > graph.json
docker compose run --rm -T export wordlist -d example.com > labels.txt
docker compose run --rm -T export sysreptor -d example.com > findings.json
```

Findings are added to a SysReptor project once `sysreptor` is in
`config/config.yaml` and its token is stored:

```bash
docker compose run --rm -T secrets set -set export SysReptor apikey < sr.token
docker compose run --rm export sysreptor -d example.com -to sysreptor -apply
```

For Faraday, write the CSV, or send it once `faraday` is in
`config/config.yaml` and its account is stored:

```bash
docker compose run --rm -T export faraday -d example.com > findings.csv
docker compose run --rm -T secrets set -set export Faraday username < fd.user
docker compose run --rm -T secrets set -set export Faraday password < fd.pass
docker compose run --rm export faraday -d example.com -to faraday -apply
```

The `export-files` service writes into the stack's `output` folder
instead, for the tools on the same machine: `-o` names the file there.
[Amass on Kali Linux](../guides/kali.md) shows it with Kali's tools:

```bash
docker compose run --rm export-files nmap -d example.com -o example.xml
```

Put the scope file in the stack's `config` directory, beside
`config.yaml`, and name it there as `scope: "scope.yaml"`, or for one run
with `-scope /.config/amass/scope.yaml`.

For `reconcile`, put the inventory file in the stack's `data` directory,
which the service reads as `/amass-data`:

```bash
docker compose run --rm export reconcile -d example.com \
  -inventory /amass-data/cmdb.csv
```
