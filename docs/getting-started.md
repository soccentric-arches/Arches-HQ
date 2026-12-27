# Getting started with Arches-HQ

## Prerequisites

- Docker, Python 3 and Node.js (`make doctor` checks them).

## Build

```sh
make install   # venv and dependencies
make build     # Docker images
```

## Run

```sh
make run       # database, API (port 8000), gateway and web
make logs
make stop
```

## Test

```sh
make test      # API, gateway and web suites
make lint
```

## Troubleshooting

- No known issues recorded.
