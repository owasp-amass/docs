# :material-tools: The MCP tools

The MCP server lets an AI assistant work with the Asset Database. It offers the
read-only tools to every connection, and the operator tools only to one you gave
the operator token. [AI assistants](../docker/assistants.md) says how to connect.

You never call these by name: you ask, and the assistant picks one.

## Ask and look up

| Tool | What it gives |
| --- | --- |
| `investigate` | An answer computed from the stored data, with numbered evidence. Every [lens](../usage/lenses.md) is one of its answers |
| `verify_citations` | Whether a text says only what that evidence supports |
| `resolve_asset`, `resolve_organization` | The stored asset or organization a name means |
| `get_asset` | One asset with its details, such as where the sources place an address |
| `list_assets` | Assets of one type |
| `walk_relations` | What an asset is tied to, a few steps out |
| `get_evidence`, `get_relation_evidence` | Which sources reported an asset or a relation |
| `describe_address` | What is at a street address, and who lists it |
| `describe_oam_schema`, `list_asset_fields` | The types, relations and fields of the [Open Asset Model](../open_asset_model/index.md) |

## Draw and plan

| Tool | What it gives |
| --- | --- |
| `visualize` | A drawing, with a link to the [graph explorer](../usage/viz.md) |
| `diagram_neighbors` | A small diagram of what surrounds one asset |
| `chart` | A [chart](../usage/export/reports.md#charts) of a subject's numbers |
| `plan_attack_paths` | What an attacker could do with the findings, step by step: see [attack](../usage/lenses/attack-paths.md). It only plans |

## Export

Each gives what the [export](../usage/export.md) of the same name writes, and
sends nothing anywhere: `export_findings`, `export_changes`, `export_inventory`,
`export_stix`, `export_targets`, `export_wordlist`, `export_navigator`,
`export_bloodhound` and `export_report`.

`export_targets` and `export_wordlist` keep to the
[engagement's scope file](../usage/export/tools.md#the-engagements-scope-file)
when you have one.

## Configure

| Tool | What it does |
| --- | --- |
| `describe_config` | Gives the settings, and the current ones with credentials masked |
| `validate_config` | Checks a draft and shows the difference |

## Operator tools

Those that collect, write or contact another system ask you first.

| Tool | What it does |
| --- | --- |
| `plan_enumeration`, `start_enumeration` | Plans an enumeration, and starts it once you approve |
| `enumeration_status`, `enumeration_scope` | Says how a run is doing, and what it covers |
| `stop_enumeration` | Ends a run; what it found is kept |
| `watch_target`, `list_watches`, `stop_watch` | Repeats a run on a schedule, lists these, and ends one |
| `list_proposals`, `review_proposal` | Lists what waits for you, and applies your decision |
| `wait_for_proposals` | Says when a running enumeration has something for you |
| `contribute` | Adds what the assistant found by other means, with its sources |
| `read_documents` | Has the [document model](documents.md) read a subject's documents |
| `apply_config` | Writes a checked configuration draft |
| `list_data_sources`, `add_data_source_key` | Says which sources lack keys, and gives you a local page to enter one |
| `export_check` | Says which systems the exports send to are set up and answer |
| `query_stats` | Shows [how the database is read](../usage/db.md#how-the-database-is-read) |

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
