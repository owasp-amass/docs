# Vulnerability management: SARIF

The findings as a SARIF log, for DefectDojo and other vulnerability
management tools.

## A SARIF log, for vulnerability management

```bash
amass export sarif -org "Example Corp" -o example-corp.sarif
```

`sarif` writes the findings, the same ones `amass export findings` writes,
as one [SARIF 2.1.0][sarif] log, the form vulnerability management tools
import findings in.

[sarif]: https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html

| In the log | What it is |
|---|---|
| A result | One finding about one asset |
| Its rule | The kind of finding, such as `exposure/remote_access`, or the CVE it rests on |
| Its level | `error` for high, `warning` for medium, `note` for low and info |
| Its message | What was found and the asset, in a line a tool can use as a title |
| Its location | The asset: a web address as it is, a name or address, or a service as `tcp://host:port` |
| Its fingerprint | The same in every export of the same finding about the same asset |

A rule says what the finding means: the attack step that uses it, its
ATT&CK tactic and techniques, and the fix. The run names the subject.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings are written |
| `-o <file>` | Write to a file only you can read, not standard output |
| `-to defectdojo` | Import the log into DefectDojo (see below) |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

What to know before you import one:

- **SARIF was made for source code.** A tool that shows findings on lines
  of files, as GitHub code scanning does, has nowhere to show a finding
  about a host. The log is for tools that take a finding as it is.
- **No score is made up.** A result has a numeric severity only when it
  rests on a vulnerability with a CVSS score. Otherwise it has the level
  alone, from how likely the attack rules rate an attacker to use it.
- **Vulnerable software is located where it runs.** A result about
  software names the software and is located at the host or service.
- **No people.** A finding about a person, a contact or a phone number is
  a result with no location that does not name it.

### Import the log into DefectDojo

`-to defectdojo` gives the log to [DefectDojo](https://www.defectdojo.com/),
which keeps the findings from one export to the next. Say where it is, and
which product and engagement hold the findings, in the
[configuration file](../../configuration/index.md):

```yaml
options:
  export:
    defectdojo:
      url: "https://defectdojo.example.com"
      product: "Attack Surface"
      engagement: "Amass"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export DefectDojo apikey
amass export sarif -org "Example Corp" -to defectdojo
```

Each subject has a test of its own in the engagement, named for it:
`OWASP Amass: Example Corp`. The first export makes the test; each
later one is imported again into it, so DefectDojo updates the findings it
has and adds the new ones. What is printed is the test and what the import
changed.

An import adds and updates findings and does nothing else unless you allow
it:

| Setting | Meaning |
|---|---|
| `url` | Where DefectDojo is; it must be `https` |
| `product`, `engagement` | The names of the product and the engagement; both must exist |
| `close` | `"true"` lets an import close the findings Amass no longer reports |
| `create` | `"true"` lets an import make a product or an engagement that is missing |
| `product_type` | The type a product it makes is filed under |
| `environment` | The DefectDojo environment the test is given |

Things to know:

- **Low arrives as Info.** DefectDojo reads a SARIF `note` as Info, so a
  finding Amass rates low is Info there, as one it rates info is. High and
  medium arrive as High and Medium. A finding with a CVSS score takes
  DefectDojo's own severity for that score.
- **Closing is a decision.** With `close`, a finding missing from one
  export is closed. A lens that a limit stopped early reports fewer
  findings, so use `close` only where exports run to the end.
- **Nothing is sent when there is nothing.** An export with no findings
  is not imported: it would close everything where `close` is on.
- **A CVE is a vulnerability ID.** A result whose rule is a CVE gets that
  CVE as its vulnerability ID in DefectDojo.

See [Exports](../export.md) for the other systems Amass works with.
