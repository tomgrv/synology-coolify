# synology-coolify
Synology package running [Coolify](https://github.com/coollabsio/coolify) (`ghcr.io/coollabsio/coolify`), built with [Synology Package Builder](https://github.com/tomgrv/synology-package-builder), following [synology-github-runner](https://github.com/tomgrv/synology-github-runner).

## Installation

1. Download the `.spk` from Releases and install it via Package Center > Manual Install (fill the wizard).
2. The package starts the `coolify` Docker project (see `src/coolify/compose.yaml`) through Container Manager, using the [docker-project](https://help.synology.com/developer-guide/resource_acquisition/docker-project.html) resource. Coolify is available on port 8000.

`src/coolify/compose.yaml` merges [docker-compose.yml](https://github.com/coollabsio/coolify/blob/main/docker-compose.yml) and [docker-compose.prod.yml](https://cdn.coollabs.io/coolify/docker-compose.prod.yml) (Coolify, PostgreSQL, Redis). The wizard values fill `src/coolify/.env` (from [.env.production](https://cdn.coollabs.io/coolify/.env.production)), so `DB_USERNAME`, `DB_PASSWORD` and `REDIS_PASSWORD` are always set.

Not affiliated with Synology Inc. or Coollabs. Use at your own risk.
