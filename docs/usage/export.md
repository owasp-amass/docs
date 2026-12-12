# :material-export: Exports

`amass export` writes what Amass found as records another system reads. It
only reads the [Asset Database](../asset_db/index.md): nothing is collected
and nothing is changed.

## Findings, for a SIEM

```bash
amass export findings -d example.com
amass export findings -org "Example Corp" -format csv -o findings.csv
```

`findings` writes one record for each asset a finding is about: an exposed
remote-access service, a name that can be taken over, software with a known
vulnerability, a mail domain anyone can spoof. These are the findings the
[lenses](lenses.md) report and the [attack paths](lenses/attack-paths.md)
are planned from.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are written |
| `-format jsonl` or `csv` | JSON Lines (when none is named) or CSV |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

JSON Lines is one JSON object on each line, which Splunk, Elastic and
Microsoft Sentinel forwarders read as they are. CSV has a header row.

### The record

| Field | Meaning |
|---|---|
| `schema` | The record's version, `amass.finding/1` |
| `time` | When the record was written (UTC) |
| `subject`, `subject_type` | The domain or organization asked about |
| `lens`, `kind` | What was found, in the lens's own names |
| `title` | The kind in words |
| `severity` | `high`, `medium` or `low`; `info` when no attack step uses it |
| `asset`, `asset_type` | What the finding is about |
| `asset_id` | Its ID in the Asset Database, when it is stored there |
| `via` | What it is reached through: a product's host, a service's address |
| `count` | How many more the record stands for, when it names no asset |
| `detail` | More about the finding |
| `vulnerability`, `cvss` | The CVE and its score, for vulnerable software |
| `known_exploited` | `true` when the CVE is in CISA's catalog of exploited ones |
| `software` | The software and version the vulnerability is in |
| `attack_step` | The attack step that uses the finding |
| `tactic`, `techniques` | Its MITRE ATT&CK tactic and technique IDs |
| `fix` | What breaks that step |

The severity is how likely the attack rules rate an attacker to use the
finding, not a measured risk to your organization. A lens names a few assets
of many; the rest are counted in one more record with no asset.

A field keeps its name and meaning from one release to the next. A new field
may be added, last in the CSV; the version changes only when a field is
renamed, removed or changes its meaning.

!!! warning "Keep the output private"
    The records say where an organization is weak. A file written with `-o`
    can be read only by you; treat what you forward the same way.

With the Compose stack, the `export` service writes to standard output:

```bash
docker compose run --rm export findings -d example.com > findings.jsonl
```
