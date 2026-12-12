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
| `-to <system>` | Send to `splunk`, `elastic` or `sentinel` (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

JSON Lines is one JSON object on each line, which Splunk, Elastic and
Microsoft Sentinel forwarders read as they are. CSV has a header row.

### Send the findings to a SIEM

`-to` sends the records to Splunk, Elastic or Microsoft Sentinel itself, with
no forwarder in between:

```bash
amass export findings -d example.com -to splunk
```

The records are sent, not printed; what is printed is how many the system
took. Add `-o` to keep a file of them as well. They are sent 200 at a time,
and a refusal stops the run and says how many were taken before it.

Each system is set up in two places. Where it is goes in the
[configuration file](../configuration/index.md), under `options`:

```yaml
options:
  export:
    splunk:
      url: "https://splunk.example.com:8088"
      index: "security"
    elastic:
      url: "https://elastic.example.com:9200"
      index: "amass-findings"
    sentinel:
      endpoint: "https://example.eastus-1.ingest.monitor.azure.com"
      rule: "dcr-00000000000000000000000000000000"
      stream: "Custom-AmassFindings_CL"
      tenant: "00000000-0000-0000-0000-000000000000"
      client_id: "00000000-0000-0000-0000-000000000000"
```

Its token or key never goes in that file: Amass refuses a configuration that
holds one. It is kept encrypted in the Asset Database, in a credential set
named `export`, apart from the
[data source keys](../configuration/data_sources.md) an enumeration is given:

```bash
read -rs KEY && printf '%s' "$KEY" | amass secrets set -set export Splunk apikey
```

| System | Settings | Secret |
|---|---|---|
| `splunk` | url; optional index, sourcetype | `Splunk apikey` |
| `elastic` | url; optional index | `Elastic apikey` |
| `sentinel` | endpoint, rule, stream, tenant, client_id | `Sentinel secret` |

- **Splunk** takes the records at its HTTP Event Collector. `url` is the
  collector's address and the secret is the collector's token. The source
  type is `amass:finding` unless you name another.
- **Elastic** takes them through its bulk API into the index or data stream
  named, `amass-findings` when none is. The secret is an API key, in the
  encoded form Elastic shows when it makes one. Each document also carries
  `@timestamp`.
- **Microsoft Sentinel** takes them through the Azure Monitor Logs Ingestion
  API. You need a data collection rule with a stream for a custom table, and
  an application registered in Microsoft Entra ID that holds the Monitoring
  Metrics Publisher role on that rule. `endpoint` is the rule's logs ingestion
  endpoint (or a data collection endpoint), `rule` its immutable ID, `stream`
  the stream's name, `tenant` and `client_id` the application's; the secret is
  the application's client secret. Each row also carries `TimeGenerated`.
  In a cloud other than Azure's public one, also set `authority` (where the
  application signs in) and `scope` (the token's audience followed by
  `/.default`), as Microsoft documents them for that cloud.

An address must begin with `https://`, so that a token is never sent
unprotected; only an address on the same machine may be plain `http://`.
Without the encrypted store, the secret can be given in the environment
instead, as `AMASS_SECRET_SPLUNK_APIKEY`, `AMASS_SECRET_ELASTIC_APIKEY` or
`AMASS_SECRET_SENTINEL_SECRET`.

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

### Through an assistant

An assistant connected to the [MCP server](../ai/index.md) can ask for the
same records with the `export_findings` tool, to list or count findings or
to put them in a ticket or a report. It gives the most severe first, 100
unless the assistant asks for more (at most 500), and says how many there
are in all. `min_severity` leaves out the less severe. The tool only reads:
it cannot send findings to a SIEM or anywhere else. That stays with
`amass export findings -to`, which you run.

With the Compose stack, the `export` service writes to standard output, or
sends with `-to` once the system is in `config/config.yaml` and its secret is
stored:

```bash
docker compose run --rm export findings -d example.com > findings.jsonl
docker compose run --rm -T secrets set -set export Splunk apikey < hec.token
docker compose run --rm export findings -d example.com -to splunk
```
