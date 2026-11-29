# synology-coolify
Synology package running [Coolify](https://github.com/coollabsio/coolify) (`ghcr.io/coollabsio/coolify`), built with [Synology Package Builder](https://github.com/tomgrv/synology-package-builder), following [synology-github-runner](https://github.com/tomgrv/synology-github-runner).

## Installation

1. Download the `.spk` from Releases and install it via Package Center > Manual Install (fill the wizard).
2. The package will go in error state initially; elevate it as described in the [Synology Package Builder docs](https://github.com/tomgrv/synology-package-builder/blob/main/doc/elevated.md).
3. After elevation the `coolify` container is created and Coolify is available on port 8000.

Note: Coolify also requires PostgreSQL and Redis services; point it to them through the container environment as needed.

Not affiliated with Synology Inc. or Coollabs. Use at your own risk.
