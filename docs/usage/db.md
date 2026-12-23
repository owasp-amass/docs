# :material-broom: Database hygiene

`amass db` scans the whole [Asset Database](../asset_db/index.md) for records
that should be corrected and records each as a **proposal** — it never changes
the database itself. A person applies or rejects the proposals with
[`amass review`](review.md). Unlike a [lens](lenses.md), these commands are not
read-only views of one subject; they walk the entire database.

```bash
amass db dup-orgs         # organizations stored more than once
amass db identity         # legal identities that contradict the evidence
amass db people-as-orgs   # people stored as organizations
amass db orgs-as-people   # organizations stored as people
```

| Command | What it records |
| :--- | :--- |
| `amass db dup-orgs` | Duplicated organizations (merge proposals) |
| `amass db identity` | Contradicted legal identities (correction proposals) |
| `amass db dup-people` | Duplicated people (merge proposals) |
| `amass db people-as-orgs` | A person stored as an organization (removal of the organization) |
| `amass db orgs-as-people` | An organization stored as a person (conversion) |
| `amass db org-units` | An organization that is a unit of another (relation proposals) |
| `amass db doc-relations -d <domain>` | Relationships a subject's [documents](../ai/documents.md) state |

Each scan writes to the review journal; nothing is applied until a reviewer
approves it. See [Review](review.md) for how to list, approve, reject and undo
proposals, and why a matching name alone is never enough to merge two
organizations.

These scans are also reachable through [`amass ai`](../ai/index.md) in plain
language — the model picks the right one and summarizes what it found.

## How the database is read

`amass db query-stats` shows how the Asset Database has been read, to check
that its indexes serve the queries made of it. It changes nothing.

```bash
amass db query-stats
amass db query-stats -format json
```

- **Tables** are listed by the rows read in whole-table scans. A table of
  10,000 rows or more read whole more often than through an index is marked.
  Postgres reads a smaller table whole by choice, since that is cheaper.
- **Indexes** are listed from the least used, with their sizes.
- **Queries** that took the most time are listed when Postgres records them
  (`pg_stat_statements`), with their values made parameters. The Asset
  Database image loads it, and the Compose stack creates it at start.

A table's rows are Postgres's own estimate, which a restart keeps. The
scan counts and query times start again from zero when Postgres restarts,
so read them after some work has run.

Only a Postgres database keeps these statistics. The MCP operator tool
`query_stats` gives the same report.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
