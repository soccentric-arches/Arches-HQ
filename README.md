# Arches-HQ

Fleet management application for Arches devices (NVIDIA Jetson Orin).

Arches-HQ is a web application with a Python API, a gRPC gateway for devices and a Vue front end. Operators use it to pair devices, follow their status, change settings and plan updates. It stores its data in SQLite files and needs only MinIO as an extra service. It runs on a Linux PC or server, not on the device.

## Features

- Device list with groups, tags, online status and bulk actions
- Telemetry, faults, alarms and alarm rules, log bundles
- Device settings, signed with an Ed25519 key
- Update artifacts and rollouts, with abort and retry
- Reboot, shutdown, factory reset and disable
- Export and import of the data of one device as an SQLite file
- Users with roles, sign-in by email and password, audit log

## Status

There are automated tests for the API, gateway and web app. No test with a real device is recorded.

Known gaps:

- **No Arches device software is confirmed to connect.** The gateway serves `AgentLink`, while `Arches-Instrumentation` defines a different service, `HqPeer`.
- The Compose stack in `docker/` is not usable as delivered: it has no migration step, and the web proxy does not match the API paths. Use the development setup.
- Backup code exists, but the API does not offer it.
- The gateway has no TLS of its own.

Do not use it in production in this state.

## Quick start

You need:

- A Linux PC with Docker and Docker Compose, usable without `sudo`
- Python 3.12 or later
- Node.js 22.18 or later in the 22 series, or 24.12 or later
- GNU Make, Git and curl

```bash
git clone https://github.com/soccentric-arches/Arches-HQ.git
cd Arches-HQ
make doctor
make install
make run
make seed EMAIL=you@example.com PASSWORD=<your-password>
```

`make run` starts MinIO, applies the migrations and starts the API, gateway and web app in the background, then prints the addresses. `make seed` creates the first tenant and its administrator. Open the printed web address and sign in with that email and password.

## Services and ports

| Port | Service |
|---|---|
| 5173 | Web app (development server) |
| 8000 | REST API |
| 50051 | Agent gateway (gRPC) |
| 9000, 9001 | MinIO (S3 storage) and its console |

These ports are open on every network address of the PC. Use the setup only on a trusted network.

All data is under `storage/`, which Git ignores: `hq.sqlite`, the object store and one folder per device. Back up this folder. [storage/README.md](storage/README.md) describes it.

## Pairing a device

1. Create a device in the web app. HQ shows a pairing token once; it is valid for 15 minutes.
2. The device connects to the gateway on port 50051 and sends the token. It can also send its Ed25519 public key.
3. HQ returns a device ID, a credential and the public key for signed settings.
4. The device sends heartbeats. If it gave a public key, it signs them. It counts as offline after two missed heartbeats.

An administrator can rotate or revoke a credential. To try pairing without a device:

```bash
cd agent-gateway
../.venv/bin/python -m test_client.client pair localhost:50051 <pairing-token>
```

## Configuration

The API and gateway read environment variables with the prefix `ARCHESHQ_`. The definitions are in `api/app/config.py` and `agent-gateway/gateway/config.py`.

| Variable | Meaning |
|---|---|
| `ARCHESHQ_DATABASE_URL` | SQLite file |
| `ARCHESHQ_STORAGE_DIR` | Folder for per-device files |
| `ARCHESHQ_SESSION_SECRET_KEY` | Signs browser sessions. Use your own random value |
| `ARCHESHQ_CONFIG_SIGNING_KEY` | Key that signs device settings (base64 Ed25519 seed). If it is not set, HQ creates one under `storage/` |
| `ARCHESHQ_S3_*` | Storage address, keys, bucket and region |
| `ARCHESHQ_PAIRING_TOKEN_TTL_SECONDS` | Life of a pairing token (900) |
| `ARCHESHQ_HEARTBEAT_INTERVAL_S`, `ARCHESHQ_HEARTBEAT_MISSED_THRESHOLD` | Offline detection |
| `ARCHESHQ_CORS_ALLOW_ORIGINS` | Allowed web addresses, as a JSON list |

Set your own value for every password, key and secret before any use outside your own PC, and put a TLS proxy in front of the gateway and the API.

## API

FastAPI serves interactive documentation at `http://localhost:8000/docs`. The development web server passes `/api/...` to the API without the prefix.

## Commands

| Command | What it does |
|---|---|
| `make doctor` | Check that Docker, Python and Node are installed |
| `make install` | Install the Python and web dependencies |
| `make run` | Start everything in the background |
| `make seed EMAIL=... PASSWORD=...` | Create the first tenant and administrator |
| `make logs` | Follow the logs of the background services |
| `make stop` | Stop the API, gateway and web app |
| `make db-down` | Stop the containers; data is kept |
| `make migrate` | Apply the database migrations |
| `make test` | Run the API, gateway and web tests |
| `make lint` | Check the Python and web code |
| `make docker-test`, `make docker-lint` | The same checks in containers |
| `make build` | Build the backend and web images (same as `make`) |
| `make seed-devices` | Create nine sample devices. **Deletes all other devices** of the tenant |
| `make setup` | Check Docker and add missing plugins |
| `make ci` | Setup, image build, tests and lint in containers |
| `make clean` | Remove dependencies, caches and logs |
| `make help` | List all targets |

## Testing

`make test` runs the API, gateway and web tests. `make docker-test` does the same in a container and needs only Docker.

## Repository layout

| Path | Contents |
|---|---|
| `api/` | FastAPI service and tests |
| `agent-gateway/` | gRPC gateway for devices, test client and tests |
| `web/` | Vue web app |
| `proto/` | Device protocol (`agent.proto`) |
| `migrations/` | Alembic database migrations |
| `infra/` | Compose file for development services |
| `docker/` | Image files and the incomplete Compose stack |
| `storage/` | Data of the running system (not in Git) |
| `tools/` | Repository checks |
| `docs/` | Overview and diagram |

## How it fits

![How Arches-HQ fits in](docs/diagrams/system.drawio.svg)

The diagram shows no confirmed connection to another Arches repository. Its gateway serves the `AgentLink` gRPC protocol, while Arches-Instrumentation defines a different `HqPeer` service.

## Documentation

- [Overview](docs/overview.md)
- [Getting started](docs/getting-started.md)
- [Storage folder](storage/README.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
