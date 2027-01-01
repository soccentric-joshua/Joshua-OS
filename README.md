# Joshua-OS

Yocto build system for the Joshua Linux image on TI Sitara AM62A.

Joshua-OS uses [kas](https://kas.readthedocs.io) in a Docker container to build flashable images and cross-compilation SDKs for the SK-AM62A-LP class of boards. Your host needs Docker and Make, not a Yocto setup.

## Features

- Production and validation images from one command
- All external layers pinned to a commit, checked before each build
- SDK and extensible SDK (eSDK), as installers or Docker images
- SWUpdate packaging (incomplete, see [Status](#status))

## Status

The build configuration is complete, but no build, boot or update result on real hardware is recorded in this repository. Treat images as development builds.

Known gaps:

- **OTA packages are not installable yet.** `make swu` leaves the kernel and device tree placeholders in `sw-description` unfilled.
- **The A/B disk layout is not selected.** meta-joshua contains one (`wic/sdimage-am62x.wks`), but the board configuration does not use it, so images get the default layout from meta-ti.

## Supported boards

| Board | Yocto machine | Hardware |
|---|---|---|
| `joshua-am62a` (default) | `am62axx-evm` | TI SK-AM62A-LP class |

## Quick start

You need:

- A Linux host with Docker (usable without `sudo`), GNU Make, Git and curl
- `bmaptool` to flash the image (package `bmap-tools` on Ubuntu)
- Plenty of free disk space: a Yocto build can take 100 GB or more
- Network access; the first build downloads all sources and takes hours
- A card or disk of 32 GB or more

```bash
git clone https://github.com/soccentric-joshua/Joshua-OS.git
cd Joshua-OS
make setup          # check Docker and add missing plugins
make build joshua-am62a
```

Find the name of your card or disk with `lsblk`, then write the production image to it. **This erases the device.**

```bash
make flash joshua-am62a DEVICE=/dev/sdX
```

Images are also copied to `deploy/images/joshua-am62a_<timestamp>/`.

## Images

| Image | Use |
|---|---|
| `joshua-image-production` | For products; no validation client |
| `joshua-image-ivv` | Adds Joshua-Client for verification and validation |

Both images include Joshua-HAL, WebConfig, Instrumentation and an SSH server. `make build` builds both. To build one, add `IMAGE_TARGET=joshua-image-production`.

### Logging in

The `joshua` account is locked and has no password. Add an SSH key to log in.

## Commands

| Command | Purpose |
|---|---|
| `make build joshua-am62a` | Build and deploy the images (`make image` is the same) |
| `make rebuild-image joshua-am62a` | Clean the image recipe and build again |
| `make shell joshua-am62a` | Open a BitBake shell in the build container |
| `make sdk joshua-am62a` | Build the SDK installer into `deploy/sdk/` |
| `make esdk joshua-am62a` | Build the eSDK installer into `deploy/esdk/` |
| `make sdk-image joshua-am62a` | Build the SDK and a Docker image that contains it |
| `make pin-check` | Check that every layer is pinned to a commit |
| `make test-wiring` | Build only the Instrumentation recipe |
| `make clean` | Remove `build/` |
| `make clean-all` | Remove `build/` and the download and build caches |
| `make help` | List every target |

The board name is optional and defaults to `joshua-am62a`. `make completion` adds tab completion to Bash.

## Testing

```bash
make pin-check     # every layer is pinned to a commit
make test-wiring   # build only the Instrumentation recipe
```

There is no automated test suite here; `make test` and `make lint` only print a notice.

## Repository layout

| Path | Contents |
|---|---|
| `kas/` | Board file, shared configuration and layer pins |
| `docker/` | Build, SDK and eSDK containers |
| `scripts/` | Layer pinning and update signing |

`build/`, `deploy/`, `downloads/`, `sstate-cache/` and the checked-out layers are created by the build and are not committed.

## How it fits

![How Joshua-OS fits in](docs/diagrams/system.drawio.svg)

The kas configuration pulls in [meta-joshua](https://github.com/soccentric-joshua/meta-joshua) for the Joshua image and applications, and [meta-ti](https://github.com/TexasInstruments/meta-ti) for AM62A support.

## Documentation

- [Getting started](docs/getting-started.md)
- [Project summary and feature status](docs/overview.md)
- [Changelog](CHANGELOG.md)

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Report security problems as described in [SECURITY.md](SECURITY.md), not in a public issue.

## License

Dual licensed: AGPL-3.0-only ([LICENSE](LICENSE)) or a [proprietary license](LICENSE-PROPRIETARY.md). Third-party code keeps its own license.
