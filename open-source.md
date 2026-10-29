---
layout: default
title: Open Source Software Notice
permalink: /legal/open-source/
---

# Open Source Software Notice

**Last updated September 20, 2026**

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
- [Neko][neko]
- [Apache APISIX][apisix]
- [etcd][etcd]
- [SeaweedFS][seaweedfs]
- [Prometheus][prometheus] and related exporters
- [Smallstep step-ca and step-cli][smallstep]
- [JuiceFS][juicefs] upstream components
- [Caddy][caddy]
- agent-browser components distributed in the HighClaws source tree
- clawshell components distributed in the HighClaws source tree
- [Buzz][buzz] command-line client, compiled into the sandbox image

Apache-licensed distributions retain the applicable copyright notices,
license text, attribution, and NOTICE material. Modifications to upstream
source files are identified where required by the Apache License.

### GNU AGPL and GPL software

- [Grafana][grafana] is licensed under `AGPL-3.0-only`.
- Redis 8 source is offered under multiple license choices, including GNU
  AGPL v3. HighClaws uses the applicable terms selected for the deployed
  Redis distribution.
- [acme.sh][acme-sh] is licensed under `GPL-3.0-or-later`.
- WireGuard and container components used with it include software under GNU
  GPL licenses.

The applicable source-code offers and license materials are preserved for
covered versions when those components or images are distributed or modified
in a way that triggers their license obligations.

### Mozilla Public License software

- [Collabora Online][collabora] is licensed under `MPL-2.0`.

MPL-covered files and modifications remain subject to the Mozilla Public
License. Source for covered modifications is made available as required by
that license.

### Permissively licensed software

- [GOST][gost] and [pgweb][pgweb] use the MIT License.
- [Portainer Community Edition][portainer] uses the zlib License.
- PostgreSQL and [pgvector][pgvector] use the PostgreSQL License.
- PgBouncer uses a permissive ISC-style license.
- Chromium includes BSD-style and other separately licensed components.

Applicable copyright, permission, attribution, and non-misrepresentation
notices are retained with distributed copies.

## CloakBrowser Notice

[CloakBrowser][cloakbrowser] includes an MIT-licensed wrapper project and a
separately licensed compiled browser binary. The compiled CloakBrowser binary
is proprietary software and is **not** licensed under the HighClaws AGPL or an
open-source license. Any use of that binary is governed exclusively by the
CloakBrowser Binary License and any separate written agreement with its
licensor. References to CloakBrowser on this page do not grant redistribution,
hosting, trademark, or other rights.

Chromium and other upstream open-source components included in a browser
distribution remain subject to their own notices. Their licenses do not alter
the separate terms applicable to the CloakBrowser compiled binary.

## Containers and Transitive Dependencies

HighClaws deployments use container base images and packages based on Debian,
Alpine Linux, Node.js, Python, Rust, PostgreSQL, Docker tooling, curl, uv, and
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
[cloakbrowser]: https://github.com/CloakHQ/CloakBrowser
