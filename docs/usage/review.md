# :material-clipboard-check: Review

The [`amass db`](db.md) scans find changes that would improve the Asset
Database: two records of one organization that should be merged, a legal
identity that contradicts its own evidence, or an organization stored under a
person's name. A scan never makes such a change itself. It records a
**proposal** in the review journal, and `amass review` is how a person
approves, rejects or undoes it. Every proposal keeps enough to be reversed,
and every decision records who made it.

```bash
amass db dup-orgs                                    # record proposals
amass review proposals -pending                        # what to decide next
amass review approve dup-1a2b -reviewer jeff # apply one
amass review retract dup-1a2b -reviewer jeff # undo it
```

## :material-format-list-checks: Commands

| Command | What it does |
| :--- | :--- |
| `amass review proposals` | List every proposal in the journal and its status |
| `amass review proposals -pending` | List only what awaits a decision, most pressing first |
| `amass review next -reviewer <name>` | Step through what awaits a decision, most pressing first |
| `amass review applied` | List what the AI applied or rejected on its own, with each ID |
| `amass review approve <id> -reviewer <name>` | Apply a proposal |
| `amass review approve <id> -as <kind> -reviewer <name>` | Say whether a name is a `person` or an `organization` |
| `amass review approve <id> -as <answer> -reviewer <name>` | Say how two organizations relate: see [below](#how-two-organizations-relate) |
| `amass review approve <id> -under <organization> -reviewer <name>` | Say which organization a unit is a part of: see [below](#which-organization-a-unit-is-part-of) |
| `amass review reject <id> -reviewer <name>` | Decline a proposal |
| `amass review retract <id> -reviewer <name>` | Undo an applied one, or take back an automatic rejection |
| `amass review signals` | Why each ownership signal counts |
| `amass review signals duplicates` | Why each duplicate signal counts |
| `amass review precision` | How your decisions have judged each signal, beside its weight |
| `amass review import-journal -journal <file>` | Move a journal file into the Asset Database, once |
| `amass review export-journal -output <file>` | Write the Asset Database's journal to a file |

### What to decide next

`amass review proposals -pending` lists only the proposals that still
await a decision. They are numbered, the most pressing first, and each says
why it is placed there and the command that decides it:

1. Merges and identity corrections. They settle which organization is
   which, so the proposals about either organization are decided once.
2. Proposals that bring assets in, the most assets first.
3. The rest, the surest first. A proposal with no score comes after those
   with one.
4. Merges the enumeration applies itself when it ends, unless you decide
   them sooner.

Proposals with the same place are listed oldest first. A proposal whose
assets are no longer in the Asset Database is left out and counted. With
`-format json`, each proposal has its `rank`, `id`, `kind`, `reason` and
`text`. The assistant's `list_proposals` tool and the explorer's review list
use the same order. The assistant's list masks email addresses and phone
numbers; asking it for one proposal shows them. It shows 20 at a time, says
which enumeration each came from, and can be limited to one target or run.

`amass review next -reviewer <name>` takes you through the same list one
proposal at a time. It shows each proposal in full, with what approving and
declining do, and asks whether to approve, reject or skip it:

```text
6 left · merge · settles which organization is which, so the proposals about either are decided once; score 0.60
...
Approve, reject, skip or quit? [a/r/s/q]
```

Approving a name asks whether it's a person's or an organization's, and how
a person's name is written when it can't be split. Approving a question
about two organizations asks how they relate, with the likeliest answer
ready to accept. When they're the same, it asks whether the institution's
other pending merges go with it. The list is
ranked again after each decision, since a merge changes what the others are
about. A skipped proposal isn't offered again in the same session. `q`, or
the end of the input, ends the session with a count of what was decided.

Review shares `-format`, `-dir` and `-config` with the other subcommands,
and takes `-journal <file>` to choose the journal (by default the one
automatic attribution uses, set by `AMASS_AI_JOURNAL`).

`amass review signals` shows, for each signal, who is speaking when its
evidence is found (`Asserted by`), with the reason:

| Asserted by | Who is speaking |
| :--- | :--- |
| `candidate` | The asset being judged, in its own records: its DNS, its pages, its registration |
| `subject` | The organization, in its own records and assets |
| `authority` | A third party that checks before it records, such as a certificate authority or an address registry |
| `public` | A third party that anyone can write to, such as a public knowledge base or a profile on a platform; it seconds the organization, never the candidate |
| `mutual` | Both sides, each confirming the other |

An asset can say anything about itself, so the same evidence is worth more
when the other side, or a party that checks, says it too. The value is shown
so that you can weigh a proposal's evidence. For an organization's other
domains it also decides what Amass adds without asking you: see
[When a domain is added without you](scope.md#when-a-domain-is-added-without-you).
For ownership, duplicates, netblocks and autonomous systems it does not change
what Amass decides.

### How two organizations relate

Two records with one website and one address can be one organization, a
university and its library, or a college and its foundation. Amass asks how
they relate, whatever it found, and every such question takes the same
answers. The Review page offers them as a choice; on the command line, give
one with `-as`:

| Answer | The first organization is | What it records |
| :--- | :--- | :--- |
| `same` | The other one, under another name | One record, which keeps both names |
| `part` | A department, campus, office or building of the other | `org_unit`, from the other |
| `subsidiary` | A separate company the other controls | `subsidiary`, from the other |
| `affiliate` | Separate, tied, and not controlled, such as a foundation | `affiliate`, from the other |
| `has_part`, `has_subsidiary` | The parent of the other | The same relations, the other way around |

```bash
amass review approve dup-1a2b -as part -reviewer jeff
amass review reject dup-1a2b -reviewer jeff            # not related
```

The assets of a part and of a subsidiary count as the parent's. An
affiliate's don't. The names and the evidence suggest an answer, marked
**fits best**, and nothing is recorded until you choose. Rejecting says that
the two aren't related, and Amass doesn't ask about them again in any form.

When the organization asked about is the wrong one, answer with the right one.
On the Review page and in the graph, choose **It belongs with another
organization**, pick it, and then say how the two relate. The parts of the one
asked about are listed first, and any other stored organization is found by
its name. On the command line, add `-under` with its name or ID:

```bash
amass review approve dup-1a2b -as part -under "Campus Library" -reviewer jeff
```

An answer other than the one proposed is recorded as a proposal of its own,
named in what the command prints. Retract that one to take the answer back.

To relate two organizations Amass never asked about, open one in the graph
and choose **Relate to another organization**.

### Which organization a unit is part of

An organization's documents name its units: a department, an office, a team on
an org chart. Many belong to a part of the organization and not directly to
it, as the units of a university's library do. The title of the site a
document is on often says which part that is. A chart on a site titled
"Example Libraries - Example University" gives units of Example Libraries, so
that is what they're proposed as parts of. When no source has recorded Example
Libraries yet, approving the first unit records it too, as a part of Example
University.

You can always choose another organization: **Another organization**, beside
**Approve** and **Reject**, finds it by its name. Approving also lists the
organization and every part of it, with the proposed one chosen, and takes any
other stored organization or the name of a part that isn't recorded yet.
On the command line, use `-under` with a name or an ID:

```bash
amass review approve doc_relation-1a2b -reviewer jeff       # as proposed
amass review approve doc_relation-1a2b -under "Office of Research" -reviewer jeff
amass review approve doc_relation-1a2b -under "new:Office of Maps" -reviewer jeff
amass review approve doc_relation-1a2b -under "Example University" -reviewer jeff
```

`new:` records the part first. Units named on one site share one card on the
Review page, so one choice places them all. The part you choose is also what
later units from that site are proposed under.

A unit recorded in the wrong place can be moved. Approve its proposal again
with `-under`, or open the unit in the graph, choose **Relate to another
organization**, pick a part of the same organization and answer that the unit
is a part of it. The unit keeps everything linked to it. Taking a unit back
also removes the part recorded for it, once nothing else is in that part.

### How your decisions judge the signals

`amass review precision` lists every signal that stood behind a
decision in the journal, in four lists: ownership proposals, scope expansions
to a domain, scope expansions to a netblock or an autonomous system, and the
scope expansions an ownership brought. The last one judges the ownership
signals a second time, by another question: not who owns the asset, but
whether that evidence was enough to widen the scope. Each row has the signal's
weight in its catalog and its precision, which is the share of your decisions
that went its way.

- **applied**: decisions you approved.
- **rejected**: decisions you rejected, and automatic ones you retracted.
- **automatic**: what a rule or a model decided and nobody has reviewed. These
  don't enter the precision, since a rule that admits on a signal would
  otherwise vouch for it.
- **retracted**: what a re-check or a merge took back. These don't enter it
  either.
- **pending**: waiting for you.

A signal with a high weight and a low precision is one to lower, in
`internal/semantics/signals.json`. A `*` marks a signal with fewer than five
of your decisions, whose precision says little yet. The lists fill as you
review: a run you never review adds only to the automatic and pending counts.
`-format json` gives the same lists as one object.

### Where the journal lives

When the Asset Database is PostgreSQL or SQLite, the review journal is kept
in the database itself. Every engine, MCP server and `amass` command that
uses the same database shares one set of proposals, decisions and undo
records. A proposal rejected on one machine stays rejected on the others,
and any of them can undo what another applied. With another database, or
none, the journal is the file named by `-journal`.

A journal file kept from before is not read once the database holds the
journal. `amass review` says so, and the file can be moved in once:

```bash
amass review import-journal -journal /path/to/review.jsonl
```

Importing the same file again does nothing. The file stays where it is, as a
backup. Trained models are still written beside the file.

Before you empty or replace the Asset Database, export the journal so its
decisions aren't lost, then import the file into the new database. The
decisions are what `amass ai train` learns from:

```bash
amass review export-journal -output /path/to/review-export.jsonl
amass review import-journal -journal /path/to/review-export.jsonl
```

With Docker Compose, write the file under `/data`, which is `data/state` on
the host, so it outlives the database.

## :material-source-branch: What produces proposals

- **`db dup-orgs`** proposes merging organizations stored more than
  once. Approving moves the duplicate's relationships and properties onto the
  record with more evidence, fills that record's empty fields, and deletes
  the duplicate. No name is lost: the merged record shows the more complete
  name (the full name rather than its acronym) and keeps every other name
  either record had as another name it's known by. People merge the same
  way, their other names kept on the person's own record. A record that
  holds only a name, as a product's maker or a network's provider is often
  recorded, is merged into the one organization with facts of its own that
  has the name. It also proposes, for review, the parent of an organization
  that operates networks another organization registered, such as a cloud
  provider whose ranges are registered to its parent company. When the
  networks are spread over several organizations that the registry's records
  tie together by the same contacts, and none of them holds most of the
  networks, nothing is proposed: the explorer shows that group on the
  operator's details instead, since the records don't say which one is the
  parent.
- **Enumeration** and `amass db org-units` ask about an organization whose
  website is part of another's, such as a library with a page on its
  university's site, when both are at one address or one is named after the
  other. Those found the same way are asked about together.
- **`db identity`** proposes correcting a legal identity that contradicts
  the evidence. Approving removes what only an enrichment source recorded and
  clears the legal fields.
- **`db people-as-orgs`** proposes removing an organization that is really a
  person. Approving deletes the organization and keeps the person.
- **`db orgs-as-people`** proposes converting a person that is really an
  organization, such as a company name stored in a contact's person field.
  Approving turns the person into an organization (reusing the one its
  contact record already names, if any) and moves its relationships there.
  A relationship an organization can't have, such as a phone number, is set
  aside, and retracting brings the person back with all of it.
- **Enumeration** proposes widening its scope to a domain, netblock or
  autonomous system tied to the organization by supporting evidence only.
  Approving lets the next enumeration that finds it admit it into scope;
  rejecting keeps every later one away from it; retracting an approved or
  automatic expansion does the same from then on. When the main model is
  asked, it decides on its own when it's confident: an admission is applied,
  and a rejection at the policy's confidence (80 by default) or above is
  recorded as rejected under the model's name (`amass-ai (model ...)`), with
  its reason. Unlike your own rejection, it doesn't keep later runs away:
  approve it to admit the domain, or retract it to put it back for your
  review, where no model decides it again. A less certain answer is shown
  as advice on the pending proposal: that it would reject the domain, or
  admit it below the confidence the policy asks for.
- **Enumeration** asks about a name it cannot place. A contact or a
  document sometimes gives an organization's name where a person's belongs,
  and when the words and what is already stored don't settle which it is,
  the name is kept on its record and proposed for review. Approve it with
  `-as person` or `-as organization` to record it as one; rejecting leaves
  the name on its record. The same name in the same field, such as one login
  as the author of several files, is listed once and decided together; add
  `-only` to decide just the one proposal. A person's name written without a
  space, such as a login, is recorded as a person once you say how it is
  written: `-as person -name "Gerry Gall"`. Only spaces and punctuation may
  differ from the name the record gave. With a main model, its answer is
  shown as advice, or applied on its own when it's confident (see
  [Person or organization?](../ai/index.md#person-or-organization)).

- **An assistant** connected in operator mode can add what it found
  elsewhere, such as in a search or a document, with the `contribute` tool:
  assets, relationships between them and properties, each with where it came
  from. You approve the whole list before anything is written, so a
  contribution (`ctb-`) is listed as already applied, under the assistant's
  name (`amass-ai:<client>`). Retracting it removes what only it recorded;
  anything an enumeration also found stays, even when the enumeration found
  it after the contribution was written. Unless
  `options.ai.contributions.strong_evidence` is set, a contribution is
  supporting evidence only: it can't by itself lead to an automatic
  ownership relationship, scope expansion or merge.

An automatic decision, by the main model or a trained classifier, is listed
under its name (`amass-ai (model …)` or `amass-ai (classifier …)`).
`amass review applied` lists them all, the end of each enumeration counts
them, and an assistant watching a run is told of each as it's made. It's
undone the same way as yours: retract an applied one, and approve or retract
a rejection. Retracting a rejection puts the proposal back for you, and
nothing automatic decides it again; once you decide a proposal, your
decision stands.

Each decision is reversible. Retracting a merge restores the duplicate and
removes what the merge added, giving the record its own name back;
retracting a correction restores the cleared fields; retracting a removal
recreates the organization with its relationships; retracting a name's
decision keeps the name on its record again.

A merge never strands other proposals. A pending proposal that named the
merged-away record now names the record that holds it. One whose two sides
became the same record, or that asks for what an older proposal already
asks, is marked superseded by the merge, and retracting the merge makes it
pending again.

## :material-scale-balance: Why a proposal, not an automatic edit

A matching organization name is never treated as strong evidence, because
companies in different jurisdictions often share a name and are different
companies. Companies also genuinely rename and relocate. So identity corrections
and person-name removals are never applied automatically, and merges are applied
on their own only during an enumeration explicitly run with
`AMASS_AI_ATTRIBUTION=auto`, and only when the evidence includes a registry
identifier (an LEI, a jurisdiction and registration number, or a network handle)
or a shared domain contact record together with the same name. A contact record
with only an address beside it often joins a parent and its subsidiary, so that
merge waits for a person. So does a merge whose registry identifier one of the
two has only from its own web page: a page can name any identifier, so it's a
lead to the registry and not the registry's word. People's decisions are the
only training labels the
ownership model learns from.

Two records that share only a website and an address wait for a person too. One
organization stored under its former name and its current one looks like that,
and so do two that share a building and a web host. The proposal appears while
the enumeration runs, soon after the website or address both records give is
stored.

## :material-robot-outline: Model-assisted review

[`amass ai review`](../ai/index.md) can add a language model's advice to a
proposal — a second opinion with its reasoning and the evidence it rests on.
The decision is still a person's, made with `amass review`.
