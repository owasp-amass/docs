# Pentest reports and charts

The findings for a pentest report in SysReptor or Faraday, and charts of
what was found.

## Findings, for a pentest report

```bash
amass export sysreptor -d example.com -o findings.json
amass export sysreptor -d example.com -min-severity medium
amass export sysreptor -d example.com -to sysreptor
amass export sysreptor -d example.com -to sysreptor -apply
```

`amass export sysreptor` writes the findings as
[SysReptor](https://docs.sysreptor.com/) takes them. A report says a
problem once, so there is one finding for each kind of finding and each
known vulnerability, listing every asset it affects, and not one for each
asset.

| Field                 | What Amass writes                             |
|-----------------------|-----------------------------------------------|
| `title`               | What was found; a vulnerability's ID comes first |
| `severity`            | `high`, `medium`, `low` or `info`             |
| `summary`             | The subject, that it was seen from outside and not tested, and how many assets |
| `description`         | The detail, the attack step, the ATT&CK tactic and techniques, and the finding's key |
| `recommendation`      | The fix                                       |
| `affected_components` | The assets, up to 200 by name                 |
| `references`          | The CVE's record and the ATT&CK techniques    |

- **Every finding is written** unless `-min-severity` leaves out the less
  severe.
- **No CVSS vector is written.** Amass has none and does not make one up.
  A SysReptor design that rates findings by CVSS shows these as
  informational until a tester scores them; a design that rates by
  severity shows the severity above.
- **The severity is not a measured risk.** It is how likely the attack
  rules rate an attacker to use the finding. Nothing was tested.
- **A scope applies.** With `-scope`, a finding about a host the scope
  does not allow is left out and counted.
- **People are counted, never named.**

The file is the list SysReptor's own command line reads:

```bash
amass export sysreptor -d example.com | reptor finding
```

### Add the findings to a SysReptor project

`-to sysreptor` adds the findings to a project itself. Say where
SysReptor is and which project, in the
[configuration file](../../configuration/index.md). The project's ID is the
last part of the project's address in SysReptor.

```yaml
options:
  export:
    sysreptor:
      url: "https://sysreptor.example.com"
      project: "00000000-0000-0000-0000-000000000000"
```

```bash
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export SysReptor apikey
amass export sysreptor -d example.com -to sysreptor
amass export sysreptor -d example.com -to sysreptor -apply
```

The secret is an API token of a user who is a member of the project.

- **Without `-apply` nothing is added.** The run reads the project and
  prints what it would add.
- **It only adds.** A finding the project already holds is left as it
  is, whatever a tester made of it. Nothing is updated, moved or deleted.
- **A finding is known by its key.** The last line of its description is
  `Amass key: amass-...`. Keep that line: a finding without it is added
  again by the next run.
- **When what is affected changes, you are told.** If a finding in the
  project lists other affected components than Amass reports now, the
  run says so and changes nothing. Update the finding yourself.
- **A field the design lacks is dropped.** SysReptor keeps the fields the
  project's design has.

What is written follows the fields of SysReptor's command line and API.
It has not been loaded into a SysReptor by the Amass project's tests, so
look at the first findings you add.

### A CSV for Faraday

```bash
amass export faraday -d example.com -o findings.csv
amass export faraday -d example.com -min-severity medium
```

[Faraday](https://faradaysec.com/) keeps a vulnerability on the host or
the service it is about. So `amass export faraday` writes a row for each
finding, on its host, and not one for each kind of finding: Faraday
groups vulnerabilities of the same name itself. Import the file where you
add vulnerabilities in Faraday.

| Column                            | What Amass writes                  |
|-----------------------------------|------------------------------------|
| `target`, `hostnames`             | The host, as the finding names it: a name or an address |
| `port`, `protocol`, `service_name` | The service, when the finding is about one; its name is `unknown` |
| `name`                            | What was found; a vulnerability's ID comes first |
| `desc`                            | The detail, the attack step, the ATT&CK tactic and techniques, and that it was not tested |
| `severity`                        | `high`, `med`, `low` or `info`     |
| `resolution`                      | The fix                            |
| `refs`, `cve`                     | The CVE and its record, and the ATT&CK techniques |
| `external_id`                     | The finding's ID in Amass, the same in every export |
| `status`, `confirmed`, `tags`     | `open`, `False` and `amass`        |

- **A finding about no host is left out and counted.** Faraday has no
  place for one, such as a count of people. The SysReptor file and
  `amass export findings` carry those.
- **Nothing is marked confirmed, and no CVSS score is written.** Amass
  tests nothing and has no score.
- **`-min-severity` and `-scope` apply**, as for SysReptor.
- **People are counted, never named.**

Faraday's own importer reads a sample of this file into exactly the
hosts, services and vulnerabilities that `-to faraday` sends. No Faraday
server took part in the Amass project's tests, so look at the first
import.

### Send the findings to a Faraday workspace

`-to faraday` sends the same hosts, services and vulnerabilities to a
workspace over Faraday's API, as Faraday's own command line does. Say
where Faraday is and which workspace, in the
[configuration file](../../configuration/index.md):

```yaml
options:
  export:
    faraday:
      url: "https://faraday.example.com"
      workspace: "q1_external"
```

```bash
read -r V && printf '%s' "$V" | \
  amass secrets set -set export Faraday username
read -rs V && printf '%s' "$V" | \
  amass secrets set -set export Faraday password
amass export faraday -d example.com -to faraday
amass export faraday -d example.com -to faraday -apply
```

- **Without `-apply` nothing is sent.** The run signs in, checks that
  the workspace is there, and prints what it would send.
- **Faraday takes it as an import**, as it takes any tool's report. It
  creates the hosts, services and vulnerabilities it does not hold.
- **A vulnerability it already holds is kept**, with what an import
  always does to one: its last detection is refreshed, one that was
  closed is opened again unless it is marked a false positive, and its
  custom fields are replaced. Nothing is closed and nothing is deleted.
- **Faraday knows a vulnerability by its name, its description and its
  host or service.** If you change the name or the description in
  Faraday, the next run creates it again.
- **The import runs in the background.** The run prints the number
  Faraday gave it, not what it created.
- **The account signs in with a user name and a password.** Faraday's
  API has no long-lived key, so both are stored, encrypted, as secrets.
  An account that needs a second factor cannot be used.

## Charts, for a report or a ticket { #charts }

```bash
amass export chart -d example.com -kind ports -o ports.svg
amass export chart -org "Acme Holdings" -kind concentration -o reliance.png -scheme light
```

`amass export chart` draws what the lenses find as a picture to keep, attach
to a ticket or put in a report: PNG, SVG or PDF, by the file's extension, in
the explorer's colour schemes (`-scheme dark`, the control room and the
default, `graphite` or `light`). Without `-o` it writes a PNG to standard
output. Your assistant draws the same charts with the `chart` tool and shows
the picture, and the explorer draws them too, from its Chart menu. The
explorer also draws two charts only it shows: the ports each host offers
services on (`hosts`), and when each certificate expires (`expiry`).

In the explorer, a chart points into the graph. Click a bar, a cell, a
dot, a tile of the treemap or a node of the hosting flow, or a row's label:

- What stands for one asset is selected in the drawing, with its details
  on the right.
- What stands for several is lit in the drawing, with the rest dimmed, and
  listed on the right. Each one in the list opens its details.
- Assets that aren't drawn yet are brought in with their relations to what
  is drawn, at most 50 for one click. The list says how many were left out.
  A service linked to nothing drawn comes with the address or name it runs
  on, so it's never drawn on its own.

Selecting an asset in the drawing also lights the marks that count it in
the open chart. A bar of reliance on one provider stands for no assets, so
clicking it does nothing.

| `-kind` | What it draws |
| :--- | :--- |
| `types` | The assets it controls, by type, in the explorer's type colours |
| `ports` | Its services by port |
| `products` | The software its services run |
| `certs` | Certificate findings: expired, expiring, weak and the rest |
| `issuers` | The certificate authorities its certificates come from |
| `concentration` | Its largest provider's share for DNS, registration, certificates, hosting and mail |
| `changes` | Assets first stored, and not seen, in the changes window, by type |

A chart of counts shows the 15 largest. A chart drawn from part of what the
lens would read says so under its title.

See [Exports](../export.md) for the other systems Amass works with.
