# :amass-amass: OWASP Amass

**OWASP Amass finds what an organization exposes to the internet, who is behind
it, and what needs attention first.** Give it a domain. It collects from public
data sources, DNS and, when you allow it, the hosts themselves, and stores what
it finds as a graph you can read, question, review and export.

```bash
amass enum -d example.com          # collect
amass lens report -d example.com   # read the results
```

<div class="grid cards" markdown>

-   :material-rocket-launch:{ .lg .middle } **Start here**

    ---

    Install Amass, map a first domain and read the results

    [:octicons-arrow-right-24: Your first enumeration](guides/first-enumeration.md)

-   :material-docker:{ .lg .middle } **Run everything**

    ---

    The engine, a database, the graph explorer and the AI features, with one
    command

    [:octicons-arrow-right-24: Docker Compose](docker/index.md)

-   :material-eye-outline:{ .lg .middle } **Read the results**

    ---

    One view for each question: exposure, vulnerabilities, vendors, changes and
    more

    [:octicons-arrow-right-24: Lenses](usage/lenses.md)

-   :material-robot:{ .lg .middle } **Use your AI assistant**

    ---

    Let Claude, Cursor, VS Code and others query the graph

    [:octicons-arrow-right-24: AI assistants](docker/assistants.md)

</div>

[What's new in v6](whats-new.md) · [Upgrading from v5](upgrading.md)

## :material-sitemap: How it works

Amass **collects** what it observes about a target into the
[Asset Database](asset_db/index.md), structured by the
[Open Asset Model](open_asset_model/index.md). Every other command **reads** that
database.

```mermaid
flowchart LR
  T["Targets<br/>domains · IPs · ASNs"]
  E["Collect<br/><code>amass enum</code>"]
  T --> E --> DB[("Asset Database<br/>Open Asset Model")]
  DB --> L["Read<br/><code>amass lens</code>"]
  DB --> V["Explore<br/><code>amass viz</code>"]
  DB --> A["Ask<br/><code>amass ai</code>"]
  DB --> R["Decide<br/><code>amass review</code>"]
  DB --> X["Hand on<br/><code>amass export</code>"]
```

It goes far beyond subdomains: certificates, services and their software,
documents, cloud storage, registrations, subsidiaries, funding and vendors, each
with the sources it came from.

:fontawesome-brands-youtube:{ .youtube }
**[Unlocking the Power of OWASP Amass]** by
[@jeff_foley](https://x.com/jeff_foley) - DEFCON 31 Recon Village
:octicons-clock-24: 33m

  [Unlocking the Power of OWASP Amass]: https://www.youtube.com/watch?v=IgxPsv8MXMw

## :octicons-tools-16: Install

### Docker Compose

The whole framework, for a team or for repeated runs:

```bash
git clone https://github.com/owasp-amass/amass-docker-compose.git
cd amass-docker-compose
./scripts/up
docker compose run --rm enum -d example.com
```

See [Amass with Docker Compose](docker/index.md).

### Go

With an up-to-date [Go](https://go.dev):

```bash
CGO_ENABLED=0 go install github.com/owasp-amass/amass/v6/cmd/amass@latest
```

The program lands in `$GOPATH/bin`, usually `~/go/bin`. For the web interface
too, see [Run Amass without Docker](guides/without-docker.md).

### Docker image

The volume keeps what Amass collects outside the container:

```bash
docker pull owaspamass/amass:latest
docker run --rm -it -v ~/.config/amass:/.config/amass owaspamass/amass:latest enum -d example.com
```

On systems other than Linux, the configuration directory may be elsewhere.

### Binaries

Download one from the
[latest release](https://github.com/owasp-amass/amass/releases/latest):

| System | Processors |
| --- | --- |
| Linux | `amd64`, `arm64`, `386`, `armv6`, `armv7`, `riscv64` |
| macOS | `amd64` (Intel), `arm64` (Apple silicon) |
| Windows | `amd64`, `arm64` |

Each file is signed with where it was built and from which commit. The
[GitHub command line](https://cli.github.com) checks it:

```bash
gh attestation verify amass_linux_amd64.tar.gz --repo owasp-amass/amass
```

### Packages maintained by others

[![Packaging status](https://repology.org/badge/vertical-allrepos/amass.svg)](https://repology.org/metapackage/amass/versions)

### Split street addresses with libpostal

Amass can split street addresses into their parts with
[libpostal](https://github.com/openvenues/libpostal). Docker Compose includes it.
To build it into the Go program instead:

1. Install the build tools:

    | System | Command |
    | --- | --- |
    | Ubuntu, Debian | `sudo apt-get install curl autoconf make automake libtool pkg-config` |
    | CentOS, RHEL | `sudo yum install curl autoconf automake libtool pkgconfig` |
    | macOS | `brew install curl autoconf automake libtool pkg-config` |

2. Build libpostal, giving it a directory with a few gigabytes of space:

    ```bash
    git clone https://github.com/openvenues/libpostal.git
    cd libpostal
    ./bootstrap.sh
    ./configure --datadir=/path/to/libpostal-data
    make
    sudo make install
    sudo ldconfig   # Linux only
    ```

3. Build Amass with it:

    ```bash
    CGO_ENABLED=1 go install github.com/owasp-amass/amass/v6/cmd/amass@latest
    ```

## :material-help-circle: Get help

Ask on [Discord](https://discord.gg/ANTyEDUXt5). Report bugs in the
[Amass repository](https://github.com/owasp-amass/amass/issues).

---

## License

```text
Copyright 2017-2026 Jeff Foley

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

   http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
```
