# :material-linux: Amass on Kali Linux

Kali Linux packages many of the tools Amass's exports are written for.
This guide runs Amass with Docker Compose on Kali, writes the exports
into a folder Kali's tools can read, and hands each one to its tool.

## Which Amass to run

Kali has an `amass` package, installed with `sudo apt install amass`. It
is a release of Amass from before the exports in this guide. To use
them, run Amass with Docker Compose, as this guide does. The package and
the Compose stack can sit side by side.

## Install Docker

Kali's own documentation explains how to install Docker: see
[Installing Docker on Kali Linux](https://www.kali.org/docs/containers/installing-docker-on-kali/).
The stack needs Compose version 2, which is run as `docker compose`.
Check it:

```bash
docker compose version
```

Then set up the stack as
[Your first enumeration](first-enumeration.md#containerized-execution-within-docker-compose)
describes, and run an enumeration so that Amass holds something to
export.

## Write the exports into a folder

The `export` service writes to standard output. The `export-files`
service runs the same exports and writes them into the stack's `output`
folder instead, where Kali's tools can read them. `-o` names the file:

```bash
docker compose run --rm export-files targets -d example.com -o names.txt
docker compose run --rm export-files nmap -d example.com -o example.xml
docker compose run --rm export-files wordlist -d example.com -o labels.txt
```

These write `output/names.txt`, `output/example.xml` and
`output/labels.txt` in the stack's folder. `export-files` takes every
`amass export` command and flag, `-scope` and `-to` included.

- **The files belong to the image's user**, user ID 1000 unless you set
  another, and only that user can read them. They say where a subject
  can be reached. On Kali, the first user you create usually has ID
  1000; check yours with `id -u`. If it is not 1000, set `AMASS_UID` and
  `AMASS_GID` in the stack's `.env` to your user's IDs (`id -u`,
  `id -g`) and build the images again.
- **A scope file goes in the `config` folder**, beside `config.yaml`, as
  [the engagement's scope file](../usage/export.md#the-engagements-scope-file)
  explains.

## Hand each export to its tool

| Export        | Kali package    | How the tool takes it                      |
|---------------|-----------------|--------------------------------------------|
| `targets`     | `nmap`, `nuclei`, `httpx-toolkit` | A list of targets, a line each |
| `nmap`        | `faraday-cli`   | A report its Nmap importer reads           |
| `burp`        | `burpsuite`     | A project scope to load                    |
| `zap`         | `zaproxy`       | A context to import                        |
| `wordlist`    | `dnsx`, `ffuf`, `feroxbuster` | A wordlist                   |
| `bloodhound`  | `bloodhound`    | A graph to upload, and for paths the extension definition (`-definition`) |
| `faraday`     | `faraday-cli`   | A CSV its Faraday CSV importer reads       |
| `navigator`   | none            | Load it in MITRE's ATT&CK Navigator        |
| `sysreptor`   | none            | Kali does not package SysReptor            |

A target list, for a scan of what the scope allows:

```bash
docker compose run --rm export-files targets -d example.com \
  -scope /.config/amass/scope.yaml -o names.txt
nmap -iL output/names.txt
nuclei -l output/names.txt
httpx-toolkit -l output/names.txt
```

Wordlists of the subject's own words, for guessing more names and more
pages. Combine them with a general list from SecLists, which Kali
packages as `seclists`, if you like:

```bash
docker compose run --rm export-files wordlist -d example.com -o labels.txt
docker compose run --rm export-files wordlist -d example.com \
  -include paths -o paths.txt
dnsx -d example.com -w output/labels.txt
ffuf -u https://www.example.com/FUZZ -w output/paths.txt
feroxbuster -u https://www.example.com -w output/paths.txt
```

The Nmap file and the CSV for Faraday, into a Faraday workspace with
Faraday's command line, signed in with `faraday-cli auth` first:

```bash
docker compose run --rm export-files nmap -d example.com -o example.xml
docker compose run --rm export-files faraday -d example.com -o example.csv
faraday-cli tool report -w q1_external output/example.xml
faraday-cli tool report -w q1_external output/example.csv
```

Amass can also send the findings to Faraday itself, with `-to faraday`:
see [Exports](../usage/export.md#send-the-findings-to-a-faraday-workspace).

The Burp scope, the ZAP context and the BloodHound graph are loaded in
each tool's own window. [Exports](../usage/export.md) says where:

- [A Burp scope and a ZAP context](../usage/export.md#a-burp-scope-and-a-zap-context)
- [A BloodHound graph](../usage/export.md#a-bloodhound-graph)

!!! note "BloodHound on Kali"
    Kali packages BloodHound Community Edition from Kali 2025.3 on.
    An older Kali has BloodHound Legacy, which cannot load the graph
    Amass writes: update Kali, or run BloodHound Community Edition
    another way.
    Paths through the graph need Amass's extension definition, which
    BloodHound Community Edition 9 or later installs: check the version
    your Kali has before relying on them.

## What the exports do not do

None of them scans, tests or sends anything to a target. They write
what Amass already holds about a subject, so that the tools you run
next start from it. What those tools then do is up to you and your
engagement's rules.
