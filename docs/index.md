# :simple-owasp: Amass Docs

**OWASP Amass** is an open-source, versatile **attack surface intelligence**
framework designed to comprehensively map an organization’s footprint. Built for
flexibility and depth, Amass combines advanced data collection, network mapping,
and OSINT capabilities to deliver detailed insights into physical and digital
assets.

## Overview

[OWASP Amass](https://github.com/owasp-amass) extends **far beyond basic
subdomain enumeration**, offering a comprehensive, automated approach to
information gathering that reveals the full scope of an entity's **physical**
and **digital** footprint.

??? info "Open Asset Model (OAM)"
    The [Open Asset Model](https://owasp-amass.github.io/docs/open-asset-model/)
    expands traditional specifications by modeling both the **physical** and
    **digital** structure of a target's asset landscape. Defining **asset
    types**, their unique **properties**, and the **relationships** that join
    them, the `OAM` compiles a comprehensive view of the attack surface from an
    adversarial perspective.

---

:fontawesome-brands-youtube:{ .youtube }
**[Unlocking the Power of OWASP Amass]** by
[@jeff_foley](https://x.com/jeff_foley) - DEFCON 31 Recon Village
:octicons-clock-24: 33m

  [Unlocking the Power of OWASP Amass]: https://www.youtube.com/watch?v=IgxPsv8MXMw

- **Automated Deployment and Enumeration:** Easily deploy Amass with
  [Docker Compose](https://docs.docker.com/compose/) for quick, automated asset
  discovery across multiple domains with minimal configuration.

- **Centralized Asset Management with Asset Database:** Use the Asset Database
  for storing, managing, and retrieving discovered assets, with support for
  long-term tracking and consistent data collection via the Open Asset Model.

- **Scalable and Flexible Infrastructure:** Designed for enterprise
  environments, [Docker](https://www.docker.com/products/docker-desktop/)
  enables scalable deployments of Amass, ensuring consistent attack surface
  management for organizations of any size.

---

## :material-sitemap: How Amass works

Amass **collects** what it observes about a target into the **Asset Database**,
structured by the [Open Asset Model](open_asset_model/index.md). Every other
command **reads** that database — turning raw observations into subdomains,
services, organizations, an attack-surface report, or an answer to a
plain-language question.

```mermaid
flowchart LR
  T["Targets<br/>domains · IPs · ASNs · orgs"]
  E["Collect<br/><code>amass enum</code>"]
  T --> E --> DB[("Asset Database<br/>Open Asset Model")]
  DB --> L["Lenses<br/><code>amass lens</code>"]
  DB --> AI["AI<br/><code>amass ai</code>"]
  L --> R["Reports &amp; insight"]
  AI --> R
```

## :octicons-tools-16: Getting Started

Users have several options when installing the Amass framework. Once it is
installed, see [Using the Framework](usage/index.md) for the subcommands —
enumeration, the [lenses](usage/lenses.md) that read the Asset Database,
[review](usage/review.md), and more.

### Build from Source Code

Install the Amass swiss army knife executable in your preferred environment.

#### Prerequisites

- **Golang:** Install an up-to-date version of Go on your system. You can
  download it from the [Go Official Website](https://go.dev).

#### Perform the build and installation process

```bash
CGO_ENABLED=0 go install -v github.com/owasp-amass/amass/v5/cmd/amass@main
```

At this point, the binary should be in *$GOPATH/bin*.

#### Install with Libpostal for Street Address Parsing

##### On Ubuntu/Debian

```bash
sudo apt-get install curl autoconf make automake libtool pkg-config
```

##### On CentOS/RHEL

```bash
sudo yum install curl autoconf automake libtool pkgconfig
```

##### On macOS

```bash
brew install curl autoconf automake libtool pkg-config
```

##### Installing libpostal

```bash
git clone https://github.com/openvenues/libpostal.git
cd libpostal
./bootstrap.sh
./configure --datadir=[...some dir with a few GB of space...]
make
sudo make install
```

On Linux, it's a good idea to run the following:

```bash
sudo ldconfig
```

Now, build OWASP Amass with libpostal compiled in for street address parsing.

```bash
CGO_ENABLED=1 go install -v github.com/owasp-amass/amass/v5/cmd/amass@main
```

At this point, the binary should be in *$GOPATH/bin*.

### Install using Homebrew

The OWASP Amass Project maintains a **Homebrew** package.

#### Homebrew prerequisites

- **Homebrew:** Install an up-to-date version of the package manager on your
  system. You can download it from the
  [Homebrew Official Website](https://brew.sh/).

#### Install the Homebrew package

The following two commands will install Amass into your environment:

```bash
brew tap owasp-amass/homebrew-amass
brew install amass
```

### Execute using the Official Amass Docker Image

#### Docker prerequisites

Before you begin, make sure you have the following installed on your system:

- **Docker:** Up-to-date installation running on your system. You can download
  it from the
  [Docker Official Website](https://www.docker.com/products/docker-desktop/).

#### Step 1: Pull the Amass Docker Image

```bash
docker pull owaspamass/amass:latest
```

#### Step 2: Give the Image a Convenient Tag

```bash
docker tag owaspamass/amass:latest amass:latest
```

#### Step 3: Execute Amass using the Container

The volume mount allows the information collected to be stored outside of the container.

```bash
docker run --rm -it -v ~/.config/amass:/.config/amass amass:latest enum -d owasp.org
```

!!! Warning
    The example above mounts the Amass configuration directory on Linux. The
    location of this directory can be different on other operating systems.

### Run the Whole Framework with Docker Compose

Docker Compose sets up Amass with a PostgreSQL Asset Database and, if you choose,
the MCP server with its graph explorer and the AI features:

```bash
git clone https://github.com/owasp-amass/amass-docker-compose.git
cd amass-docker-compose
./scripts/up
docker compose run --rm enum -d example.com
```

See [Amass with Docker Compose](docker/index.md).

### Amass Packages Maintained by a Third Party

[![Packaging status](https://repology.org/badge/vertical-allrepos/amass.svg)](https://repology.org/metapackage/amass/versions)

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
