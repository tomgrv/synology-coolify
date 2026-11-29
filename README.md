# synology-coolify
Synology package running [Coolify](https://github.com/coollabsio/coolify) (`ghcr.io/coollabsio/coolify`), built with [Synology Package Builder](https://github.com/tomgrv/synology-package-builder), following [synology-github-runner](https://github.com/tomgrv/synology-github-runner).

## Installation

1. Download the `.spk` from Releases and install it via Package Center > Manual Install (fill the wizard).
2. The package will go in error state initially; elevate it as described in the [Synology Package Builder docs](https://github.com/tomgrv/synology-package-builder/blob/main/doc/elevated.md).
3. After elevation the `coolify` container is created and Coolify is available on port 8000.

The package translates [docker-compose.prod.yml](https://cdn.coollabs.io/coolify/docker-compose.prod.yml) into three Container Manager profiles (`coolify`, `coolify-db` PostgreSQL, `coolify-redis` Redis) on a `coolify` network. The wizard asks for the values of [.env.production](https://cdn.coollabs.io/coolify/.env.production), so `DB_USERNAME`, `DB_PASSWORD` and `REDIS_PASSWORD` are always set (no compose warnings). Compose healthchecks and `depends_on` are not available in profiles.

Not affiliated with Synology Inc. or Coollabs. Use at your own risk.
