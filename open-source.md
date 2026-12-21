---
layout: default
title: Open Source Software Notice
permalink: /open-source/
---

# Open Source Software Notice

**Last updated December 21, 2026**

[Terms of Service]({{ '/terms/' | relative_url }}) ·
[Privacy Policy]({{ '/privacy/' | relative_url }})

## HighClaws

Copyright © 2026 HighClaws contributors.

The original HighClaws source code and documentation are licensed under the
[GNU Affero General Public License, version 3 only][highclaws-license]
(`AGPL-3.0-only`). Each contributor retains copyright in their contribution
unless copyright has been assigned under a separate written agreement. The
repository's version-control history identifies the contributors and their
contributions.

You may use, study, modify, and redistribute the AGPL-covered HighClaws
software subject to the license terms. HighClaws is provided without warranty,
including without any implied warranty of merchantability or fitness for a
particular purpose. See the GNU AGPL v3 for the complete terms, warranty
disclaimer, and limitation of liability.

The HighClaws command-line tool and desktop app are published in a
[separate repository][cli] under the MIT License.

## Self-hosted Copies

See the [Self-hosted copies notice][self-hosted].

## Source Code

The source code corresponding to the deployed HighClaws service is available
at no charge from the [`deploy` branch of the HighClaws core repository][source].
That repository includes the source and build, installation, and deployment
materials maintained for the deployed version.

- [View corresponding source code][source]
- [Read the complete GNU AGPL v3 license][highclaws-license]
- [Read repository copyright and licensing notices][highclaws-notice]
- [Read the detailed third-party notice inventory][third-party-inventory]

The `deploy` branch is the authoritative public source reference for the
currently deployed service. Historical versions remain available through the
repository's commit history.

## Third-Party Software

HighClaws uses and interoperates with third-party software. Those components
remain copyrighted by their respective authors and are governed by their own
license terms. The HighClaws AGPL license does not replace or relicense an
independent third-party component.

The following list identifies the principal components directly used by the
service. Exact releases may also contain operating-system packages, language
libraries, fonts, icons, browser components, and other transitive dependencies.
Their copyright and license notices are retained in the relevant source,
package, image, or distribution and in the detailed repository inventory.

### Apache License 2.0 software

- [Apache Guacamole][guacamole], including Guacamole Client and guacd
- [Apache APISIX][apisix]
- [etcd][etcd]
- [Prometheus][prometheus] and node_exporter
- [SeaweedFS][seaweedfs]
- [JuiceFS][juicefs], in a modified fork
- [Smallstep step-ca and step-cli][smallstep]
- [Caddy][caddy]
- [Neko][neko]
- [agent-browser][agent-browser], in a modified fork
- [clawshell][clawshell], in a modified fork
- [Buzz][buzz] command-line client
- [cloudflared][cloudflared]
- [Granite Embedding][granite] model

Apache-licensed distributions retain the applicable copyright notices,
license text, attribution, and NOTICE material. Modifications to upstream
source files are identified where required by the Apache License.

### GNU AGPL, GPL, and LGPL software

- [Grafana][grafana] is licensed under `AGPL-3.0-only`.
- [Redis][redis] 8 is offered under a choice of licenses. HighClaws uses it
  under the GNU AGPL v3.
- [PyMuPDF and PyMuPDF4LLM][pymupdf4llm] are offered under the GNU AGPL v3 or a
  commercial license. HighClaws uses them under the GNU AGPL v3.
- [sing-box][sing-box] and related libraries are licensed under
  `GPL-3.0-or-later`. The `hc-proxy` program in the HighClaws CLI releases
  links them, so that program as a whole is under `GPL-3.0-or-later`.
- [acme.sh][acme-sh] is licensed under `GPL-3.0-or-later`.
- [Bitwarden CLI][bitwarden] is licensed under `GPL-3.0`, except for code its
  authors mark as under the Bitwarden License.
- FFmpeg, WireGuard tools, and container components used with them include
  software under GNU GPL licenses.
- Some Python libraries, including psycopg and python-telegram-bot, and the
  Linux tray libraries in the CLI releases use GNU LGPL licenses.

The applicable source-code offers and license materials are preserved for
covered versions when those components or images are distributed or modified
in a way that triggers their license obligations.

### Mozilla Public License software

- [Collabora Online][collabora] is licensed under `MPL-2.0`.
- axe-core, included in agent-browser, is licensed under `MPL-2.0`.

MPL-covered files and modifications remain subject to the Mozilla Public
License. Source for covered modifications is made available as required by
that license.

### Permissively licensed software

- [Hermes Agent][hermes], used in a modified fork, and the NaoNao plugin use
  the MIT License.
- [CLIProxyAPI][cliproxyapi], [Magpie][magpie], [Smokescreen][smokescreen],
  [GOST][gost], [pgweb][pgweb], docker-autoheal, rq-dashboard-fast, and
  pgbouncer_exporter use the MIT License.
- [Tantivy][tantivy], jieba-rs, [MarkItDown][markitdown], and ONNX Runtime use
  the MIT License.
- Vue, PrimeVue, Tailwind CSS, i18next, three.js, Chart.js, and CookieConsent
  use the MIT License.
- [Fyne][fyne], used by the desktop app, uses the BSD 3-Clause License.
- [Portainer Community Edition][portainer] uses the zlib License.
- PostgreSQL and [pgvector][pgvector] use the PostgreSQL License.
- PgBouncer uses the ISC License.
- [Camouwolf][camouwolf] uses the BSD 3-Clause License. Its launcher and
  [CamouCore][camoucore] use the MIT License. Chromium includes BSD-style
  and other separately licensed components.
- The [Inter][inter], Noto, and Carlito fonts use the SIL Open Font License
  1.1.

Applicable copyright, permission, attribution, and non-misrepresentation
notices are retained with distributed copies.

### Software that is not open source

A few components are used under their vendors' own terms and are not covered by
an open-source license: PrimeIcons 8 (PrimeUI License), 1Password CLI, and
Claude Code. Anyone who builds, runs, or redistributes a copy of HighClaws must
accept and comply with those terms.

## Containers and Transitive Dependencies

HighClaws deployments use container base images and packages based on Debian,
Alpine Linux, Node.js, Python, Go, Rust, PostgreSQL, Docker tooling, curl, uv, and
other projects. Each image and installed package remains under its applicable
license. License files and notices supplied with those distributions are
retained in the relevant image or accompanying release materials where
required.

JavaScript, Python, Go, and Rust dependency versions are recorded in the
lockfiles and manifests in the corresponding source repository. A release may
contain additional MIT, ISC, BSD, Apache, MPL, GPL, AGPL, font, icon, and asset
notices associated with those exact versions.

## Trademarks

Open-source licenses generally do not grant rights to use project names,
logos, service marks, or trademarks except as necessary for reasonable and
customary attribution. HighClaws and its logos are not licensed as trademarks
under the GNU AGPL.

## Questions

Questions about HighClaws source availability or software licensing may be
submitted using the Operator contact information in the
[Terms of Service]({{ '/terms/' | relative_url }}).

[source]: https://github.com/highclaws-com/highclaws-core/tree/deploy
[highclaws-license]: https://github.com/highclaws-com/highclaws-core/blob/deploy/LICENSE.md
[highclaws-notice]: https://github.com/highclaws-com/highclaws-core/blob/deploy/NOTICE.md
[self-hosted]: https://github.com/highclaws-com/highclaws-core/blob/deploy/NOTICE.md#self-hosted-copies
[cli]: https://github.com/highclaws-com/cli
[third-party-inventory]: https://github.com/highclaws-com/highclaws-core/blob/deploy/THIRD_PARTY_NOTICES.md
[guacamole]: https://guacamole.apache.org/
[neko]: https://github.com/m1k1o/neko
[apisix]: https://github.com/apache/apisix
[etcd]: https://github.com/etcd-io/etcd
[seaweedfs]: https://github.com/seaweedfs/seaweedfs
[prometheus]: https://github.com/prometheus/prometheus
[smallstep]: https://github.com/smallstep/certificates
[juicefs]: https://github.com/juicedata/juicefs
[caddy]: https://github.com/caddyserver/caddy
[buzz]: https://github.com/block/buzz
[grafana]: https://github.com/grafana/grafana
[acme-sh]: https://github.com/acmesh-official/acme.sh
[collabora]: https://github.com/CollaboraOnline/online
[gost]: https://github.com/go-gost/gost
[pgweb]: https://github.com/sosedoff/pgweb
[portainer]: https://github.com/portainer/portainer
[pgvector]: https://github.com/pgvector/pgvector
[camouwolf]: https://github.com/CamouBrowser/camouwolf
[camoucore]: https://github.com/CamouBrowser/camoucore
[agent-browser]: https://github.com/vercel-labs/agent-browser
[clawshell]: https://github.com/clawshell/clawshell
[cloudflared]: https://github.com/cloudflare/cloudflared
[granite]: https://huggingface.co/ibm-granite/granite-embedding-97m-multilingual-r2
[redis]: https://github.com/redis/redis
[pymupdf4llm]: https://github.com/pymupdf/pymupdf4llm
[sing-box]: https://github.com/SagerNet/sing-box
[bitwarden]: https://github.com/bitwarden/clients
[hermes]: https://github.com/NousResearch/hermes-agent
[cliproxyapi]: https://github.com/router-for-me/CLIProxyAPI
[magpie]: https://github.com/yetone/magpie
[smokescreen]: https://github.com/stripe/smokescreen
[tantivy]: https://github.com/quickwit-oss/tantivy
[markitdown]: https://github.com/microsoft/markitdown
[fyne]: https://github.com/fyne-io/fyne
[inter]: https://github.com/rsms/inter
