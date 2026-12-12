# :material-broom: Database hygiene

`amass db` scans the whole [Asset Database](../asset_db/index.md) for records
that should be corrected and records each as a **proposal** — it never changes
the database itself. A person applies or rejects the proposals with
[`amass review`](review.md). Unlike a [lens](lenses.md), these commands are not
read-only views of one subject; they walk the entire database.

```bash
amass db dup-orgs     # organizations stored more than once
amass db identity       # legal identities that contradict the evidence
amass db orgs-as-people   # organizations that are really a person
amass db people-as-orgs      # people that are really an organization
```

| Command | What it records |
| :--- | :--- |
| `amass db dup-orgs` | Duplicated organizations (merge proposals) |
| `amass db identity` | Contradicted legal identities (correction proposals) |
| `amass db orgs-as-people` | An organization that is really a person (removal) |
| `amass db people-as-orgs` | A person that is really an organization (conversion) |

Each scan writes to the review journal; nothing is applied until a reviewer
approves it. See [Review](review.md) for how to list, approve, reject and undo
proposals, and why a matching name alone is never enough to merge two
organizations.

These scans are also reachable through [`amass ai`](../ai/index.md) in plain
language — the model picks the right one and summarizes what it found.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
