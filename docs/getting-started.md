# Getting started with Joshua-OS

## Prerequisites

- Docker, GNU Make and network access to the layer sources.
- `bmaptool` for flashing.

## Build

```bash
make setup
make build
make sdk
```

## Run

```bash
make flash DEVICE=/dev/sdX   # erases the target device
```

`make shell` opens a kas shell in the build container.

## Test

```bash
make test-wiring   # builds only the wiring recipes
```

No automated test suite.

## Troubleshooting

- Show targets: `make help`.
- If the kas image is missing: `make kas-image`.
