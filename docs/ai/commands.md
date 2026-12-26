# :material-console: The `amass ai` commands

`amass ai` is Amass's work with a language model from the command line. Put the
model's settings in the configuration
([`options.ai`](../configuration/index.md#optionsai)), or name them with
`-provider`, `-model` and `-endpoint`.

| Command | What it does | Needs a model |
| --- | --- | --- |
| `ask` | Answers a question, with the evidence behind the answer | For free-form questions |
| `plan` | Shows the query a question becomes, without running it | For free-form questions |
| `config` | Drafts a configuration, and shows the difference before writing it | Yes |
| `read-docs` | Reads a subject's documents: see [Documents](documents.md) | The document model |
| `review` | Adds a model's advice to the proposals that wait for you | Yes |
| `scan` | Picks candidates from the database and has the model propose which are related | Yes |
| `infer` | Does the same for candidates in a file: see [classification](classification.md) | Yes |
| `train`, `status` | [Trains the local models](index.md#learning-from-review) on your decisions, and shows how they stand | No |
| `decide-names` | Has the trained name model decide [waiting names](index.md#person-or-organization) | No |
| `eval` | Measures how well a model answers a set of questions about your data | Yes |
| `mcp` | Serves the [MCP tools](tools.md) on standard input and output | No |

## Ask a question

```bash
amass ai -question "Which vendors does example.com use?" -format text ask
```

- `-format mermaid` draws the answer's paths, and the default, `json`, gives the
  whole investigation.
- `-narrate` adds a short summary, each sentence checked against the evidence.
- `-trace` prints what each step took and the model's use, on standard error.

Many questions need no model: a [lens](../usage/lenses.md) answers them, and
[`amass lens paths`](../usage/lenses/paths.md) shows how two assets are
connected.

## Compare models

```bash
amass ai -model YOUR_MODEL eval
```

`eval` asks a set of questions and says which were answered as expected.
`-eval-cases` names a file of your own questions.

Run `amass ai -h` for every flag.

---

*© 2026 Jeff Foley — Licensed under Apache 2.0.*
