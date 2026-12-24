# Investigate with AI

Amass can reason over what it has collected: you ask a question in plain
language and get an answer backed by the evidence in the Asset Database, and it
can propose correlations for you to confirm. Collected facts and AI inferences
stay separate, and you can undo anything Amass decided by itself. For the
concepts, see the [AI overview](../ai/index.md); this guide is the hands-on
path.

```mermaid
flowchart LR
  Q["Ask a question"] --> AG["AI agent"]
  AG <-->|read-only tools| DB[("Asset Database")]
  AG --> A["Evidence-backed answer"]
  DB --> PR["Proposal"] --> RV["amass review"] --> OK["You accept / reject"]
```

## Ask a question

Point `amass ai` at a model and ask. Amass works with any OpenAI-compatible or
Anthropic endpoint, or an approved local model:

```bash
amass ai -config /path/to/config.yaml \
  -provider compatible \
  -model YOUR_MODEL \
  -endpoint https://MODEL_HOST/v1/chat/completions \
  -question "Which organizations share hosting with example.com?" ask
```

The agent uses only a restricted, read-only set of graph tools to gather
evidence before it answers, so its reply is grounded in what was actually
collected — not in the model's general knowledge.

## Explore through an assistant (MCP)

Amass also exposes those read-only graph tools through an MCP server, so an AI
assistant in your own client can explore the database with you — retrieving
assets, walking relationships, reading the evidence behind a fact, and drawing
bounded graphs. The assistant can only read, within fixed limits; it has no raw
query, shell, or arbitrary network access.

Ask it to **visualize** an organization, a domain or any asset (a person, a
street address, a phone number) and it draws a diagram and gives you a link to
the **graph explorer**: a window of the graph you travel through in your
browser, in 2D or 3D. Click an asset or a relationship to see everything about
it (its properties, when it was seen, who recorded it and the evidence),
double-click to bring in its neighbours, and see who owns each asset by its
outline. An asset's details also name who hosts or runs it, apart from who owns
it (the holder of the address space it is on and the network announcing it),
and, for an asset with no owner, which registration is missing. An address in a
cloud provider's published IP ranges with no registration on record is shown as
the provider's address space, and one inside a wider registered block, with no
narrower registration of its own, as that block's holder's. When the explorer
was opened through the operator's connection, an asset not known to belong to
anyone has a **Look up who holds it** button: Amass asks the registry for the
missing registration right away, in a small run that does only that lookup, and
shows who it names. An asset's details also draw a whole view of it in place of
the drawing: what it controls, or where its names are hosted. The panel on the
left shows and hides asset types and relations, colours by organization, and
holds a time view of what is new. **View** › **Overlays** opens a window for
each overlay: the signals that tie domains, networks and unattributed assets to
the organization (**g**), its **attack paths** (**p**), the review (**r**) and
the differences from your inventory (**i**). The answer also links the drawing
as files for Gephi, Cytoscape, yEd, Graphviz and NetworkX, and the explorer's
**File** menu exports whatever it shows in the same formats.

The rest is in the explorer's menu bar. **View** switches 2D and 3D, the
colour scheme and the layout, and whether the names of what is around the
selection pop up whatever the zoom. **Chart** draws a chart of the focus
under the drawing, and draws it again when the focus changes; selecting an
asset, from the drawing or from a chart, leaves it as it is. **Go** goes
back to the last focus, draws a whole view and lists where you have been,
and **Window** lists the overlays' windows and shows
or hides the panes. **File** also opens a file of differences that
`amass reconcile -o` wrote
([in the explorer](../usage/export/inventory.md#in-the-explorer)), read in
your browser and kept nowhere. Press Alt and a menu's first letter to open it; **Help**
lists the single keys, such as **d** for 2D or 3D.

The explorer has three colour schemes, the same in 2D and 3D: **Control
room** (deep navy), **Graphite** (charcoal) and **Studio light**. **Auto**,
the default, follows your computer: Control room when it is dark, Studio
light when it is light. In 3D, assets are glossy shapes by type, the focus
and the selection glow and are named, and a relation lights up as the
pointer nears it, so a click near the line takes it. **⟳** (or **t**) turns
the 3D drawing slowly while you are not moving it. The command line gives
the same link: `amass viz -d example.com`.

The explorer's review window (**Window** › **Review**, or **r**) draws
the proposals awaiting your decision and lists them, the most pressing
first. When your assistant is connected as the operator, it also decides
them: click one, on the drawing or in the list, or move to it with **j**
and **k**, read it in full and approve (**a**) or reject (**x**) it, or
tick several and decide them together. The explorer asks the same
question an approval page asks, nothing is decided until you press Confirm,
and the drawing then shows what your decisions changed. An explorer opened
through a read-only connection shows the proposals without deciding them.

Ask what an attacker could do with what Amass found, and the assistant uses
the `plan_attack_paths` tool: paths from a way in to an outcome, most likely
first, each step with its MITRE ATT&CK techniques and its fix, then the
fixes that break the most paths. It only plans; nothing is tested or
contacted. The same plan is on the command line as
[`amass lens attack`](../usage/lenses/attack-paths.md).

Ask for the findings as data, for a ticket or a report, and the assistant
uses the `export_findings` tool: the records
[`amass export findings`](../usage/export.md) writes, most severe first.
`export_changes` does the same for what appeared and what went quiet, and
`export_inventory` for the assets a subject holds, all of them or one kind
("list every certificate Example Corp holds"). `export_stix` gives the
assets and the findings together as a STIX 2.1 bundle, for a threat
intelligence platform. The tools only read. Sending records to a SIEM, or a
bundle to a TAXII server, stays with you, on the command line.

Ask for targets for another tool ("give me example.com's names as a Burp
scope") and the assistant uses `export_targets`: a target list, an Nmap
XML file, a Burp scope or a ZAP context. `export_navigator` gives the
findings as an ATT&CK Navigator layer, `export_bloodhound` the assets
and findings as a BloodHound graph, and `export_report` the findings for
a pentest report in SysReptor or Faraday. `export_wordlist` gives the
words the subject uses, for a tool that guesses names or pages. All of
them are held to the
[engagement's scope file](../usage/export/tools.md#the-engagements-scope-file)
when you have configured one, and say so when you have not.

## Review what it proposes

Correlations the AI suggests — such as two organizations that may be the same
company, or an affiliation — are written as **proposals**. During an
enumeration, those with strong evidence are applied by themselves, unless you set
[`attribution`](../configuration/index.md#optionsai) to `journal`; the rest wait
for you. Work through them with the review workflow:

```bash
amass review proposals -pending  # what is pending, most pressing first
amass review approve <id>        # accept one (reject to decline)
```

Approving a proposal applies it and records your decision; `amass review applied`
lists what was decided without you, and `amass review retract` undoes any of
it. See
[Review](../usage/review.md) for the full workflow.

## Good questions to start with

- "What evidence connects these two hosts?"
- "Which networks does this organization's surface concentrate in?"
- "Are any of these organizations the same company?"
- "What changed for this domain since the last enumeration?"

Keep questions anchored to assets you have collected — the agent answers from
the database, so the richer your enumeration, the better the answer.
