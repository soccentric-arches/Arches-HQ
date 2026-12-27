# Arches-HQ

## Overview

Arches-HQ is the fleet-management application for Arches devices: a Python REST API, a Python gRPC agent gateway and a Vite/TypeScript web frontend. It runs on a server host with SQLite storage and MinIO in Docker.

## How it fits

![How Arches-HQ fits in](docs/diagrams/system.drawio.svg)

The diagram shows no confirmed connection to another Arches repository. Its gateway serves the `AgentLink` gRPC protocol, while Arches-Instrumentation defines a different `HqPeer` service.

## Getting started

See [Getting started](docs/getting-started.md).

More detail: [Overview](docs/overview.md).

## License

Dual licensed: AGPL-3.0-only (see [LICENSE](LICENSE)), or a production license for closed-source products (contact info@soccentric.com). Third-party code keeps its own license.
