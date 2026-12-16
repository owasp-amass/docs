# Tickets

Keep a ticket for each finding in Jira, ServiceNow, GitHub or GitLab.

## Tickets, in Jira, ServiceNow, GitHub or GitLab

```bash
amass export tickets -org "Example Corp" -to jira
amass export tickets -org "Example Corp" -to jira -apply
```

`tickets` keeps one ticket for each kind of finding, and one for each
known vulnerability, listing the assets it affects. The first command
above only prints what it would do. The second does it: it creates the
tickets that are missing, and adds a comment to a ticket whose affected
assets changed.

It never edits a ticket or moves it, and it closes one only when you ask
for that: see [Closing tickets](#closing-tickets). What a person wrote in
a ticket, and what state they gave it, stay theirs.

| Flag | Meaning |
|---|---|
| `-d <domain>` or `-org <name>` | The subject whose findings get tickets |
| `-to <system>` | `jira`, `servicenow`, `github` or `gitlab` |
| `-apply` | Create and comment. Without it, what would be done is printed |
| `-min-severity <severity>` | The least severe finding ticketed: `high` (when not given), `medium`, `low` or `info` |
| `-vuln-data <file>` | The vulnerability data the vulnerable-software findings use |
| `-max-assets`, `-max-reads`, `-timeout` | Limits, as for a lens |

A ticket says what was found and for whom, its severity, the attack step
that uses it, the fix, and the affected assets. Software is listed with
where it runs. A finding about a person is counted, never named.

### Tickets in Jira

```yaml
options:
  export:
    jira:
      url: "https://example.atlassian.net"
      project: "SEC"
      issue_type: "Task"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Jira apikey
```

`project` is the project's key. `issue_type` is `Task` when not given. The
credentials are the Atlassian account's email address, stored as `username`,
and an API token of that account, stored as `apikey`.

For a Jira Data Center site, add `deployment: "datacenter"`:

```yaml
options:
  export:
    jira:
      url: "https://jira.example.com"
      project: "SEC"
      deployment: "datacenter"
```

Store a personal access token as `apikey`. Or, without a token, store a
username as `username` and its password as `password`. When a token is
stored, it is used. The issues and comments are written in the site's
wiki markup, with every character that markup could read as formatting,
a link or a mention written so that it shows as it is.

Each issue carries two labels: `amass`, and a key that is the ticket's
own. Amass finds a ticket by that key, so removing the label makes it
create the ticket again.

### Tickets in ServiceNow

Tickets use the instance and the credentials already set for
[ServiceNow](cmdb.md#servicenow), and one more setting:

```yaml
options:
  export:
    servicenow:
      url: "https://example.service-now.com"
      ticket_table: "incident"
```

```bash
amass export tickets -org "Example Corp" -to servicenow -apply
```

`ticket_table` is `incident` when not given. Each record carries the
ticket's key as its correlation ID, which is how Amass finds it again, and
changes are added as work notes. With `amass export tickets`,
`-to servicenow` means these tickets; with `amass export inventory` it
means the CMDB.

### Issues in GitHub or GitLab

```yaml
options:
  export:
    github:
      repository: "acme/security"
    gitlab:
      project: "acme/security"
```

```bash
amass export tickets -org "Example Corp" -to github -apply
amass export tickets -org "Example Corp" -to gitlab -apply
```

`repository` is the GitHub repository's owner and name, and `project` the
GitLab project's path or its number. Name `url` for GitHub Enterprise
Server (`https://<host>/api/v3`) or a GitLab instance of your own. Store a
token that can write issues: `GitHub apikey`, or `GitLab apikey` with the
`api` scope.

Each issue is labeled `amass` and with the ticket's key, which is how
Amass finds it again, open or closed; changes are added as comments. What
an issue says is escaped, so a name or a banner from the systems Amass
observed cannot mention someone, link anywhere or refer to another issue.

### Closing tickets

By default Amass never closes a ticket. To have it close a ticket whose
findings are gone, name how the system closes one:

```yaml
options:
  export:
    jira:
      close_transition: "Done"
    servicenow:
      ticket_close_state: "7"
      ticket_close_code: "Resolved"
    github:
      close: "true"
    gitlab:
      close: "true"
```

- **Jira:** `close_transition` is the transition that closes an issue,
  matched by its name or by the status it goes to. Amass looks the
  transition up first. An issue whose workflow does not offer it is left
  as it was, and the command names the transitions it does offer. It
  then comments and takes the transition. A workflow that asks for a
  field on that transition, such as a resolution, refuses it, and the
  command says what Jira answered.
- **ServiceNow:** `ticket_close_state` is the value of the record's
  `state` field that closes it: `7` is Closed and `6` is Resolved for an
  incident. `ticket_close_code` is the resolution code, when the instance
  asks for one. The work note is also written as the resolution notes,
  in the same change.
- **GitHub and GitLab:** `close: "true"` has Amass comment and close the
  issue, on GitHub as completed.

A ticket made while closing is on says that Amass closes it when it no
longer reports what it is about. A preview says which tickets it would
close. A ticket that is closed already only gets the comment.

### What to know about tickets

- **One ticket for a kind of finding.** Twenty hosts with remote access
  open are one ticket that lists twenty hosts, not twenty tickets.
- **A change is a comment.** When the affected assets change, the ticket
  gets a comment with the list as it is now. The description is left as
  it was written.
- **Gone is a comment too.** When Amass no longer reports a ticket's
  findings, it says so once in a comment, and leaves closing to you
  unless you [asked it to close](#closing-tickets). When a limit stops a
  lens early, nothing is taken to be gone.
- **A closed ticket stays closed.** If Amass still reports what a closed
  ticket is about, the command says so and does not reopen it or make
  another.
- **Fifty a run.** One run creates at most 50 tickets; the rest are
  created by the next run.
- **It asks the system first.** A ticket is created only when the system
  has none with its key, so a second machine does not make it again. What
  each ticket last said is remembered in `alerts.json`, as for
  [alerts](alerts.md#alerts-for-a-channel-or-a-pager); a preview reads the system
  too, so it needs the credentials.

See [Exports](../export.md) for the other systems Amass works with.
