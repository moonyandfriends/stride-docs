# Building and Installing

Relevant source files

- [.gitmodules](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules)
- [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)
- [app/upgrades/v26/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go)
- [dockernet/dockerfiles/Dockerfile.juno](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno)
- [dockernet/dockerfiles/Dockerfile.osmo](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo)
- [dockernet/dockerfiles/Dockerfile.relayer](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer)
- [dockernet/dockerfiles/Dockerfile.stars](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars)
- [integration-tests/network/scripts/propose\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/propose_upgrade.sh)
- [integration-tests/network/scripts/upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/upgrade.sh)
- [testutil/localstride/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md)
- [testutil/localstride/state-export/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml)
- [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py)
- [testutil/localstride/state-export/scripts/setup\_node.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh)
- [testutil/localstride/state-export/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh)
- [testutil/localstride/state-export/scripts/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh)
- [testutil/localstride/state-export/scripts/testnetify.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py)
- [testutil/localstride/state-export/scripts/update\_peers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh)

## Purpose and Scope

This page covers the process of compiling the `strided` binary from source, installing system dependencies, and generating protobuf files. This is the foundational step for developing and running Stride locally.

For information about running a local Stride testnet after building, see [Running LocalStride](/2-2-running-localstride). For multi-chain integration testing, see [Running DockerNet](/2-3-running-dockernet).

## Prerequisites

### Go Installation

Stride requires Go 1.20 or higher. Verify your Go installation:

The exact Go version used in production can be found in the Dockerfile base images. For example, [dockernet/dockerfiles/Dockerfile.relayer2](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L2-L2) shows `golang:1.20-alpine3.16`, and [dockernet/dockerfiles/Dockerfile.osmo1](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L1) shows `golang:1.23-alpine3.21`.

### System Dependencies

**For Linux (Alpine-based):**

- `git`
- `make`
- `gcc`
- `linux-headers`
- `libc-dev`
- `eudev-dev` (for ledger support)

**For macOS:**

- Xcode Command Line Tools
- `gcc` (via Homebrew)

**For Docker-based builds:**

The Docker images automatically install required dependencies as shown in [dockernet/dockerfiles/Dockerfile.relayer8](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L8-L8)

**Sources:** [dockernet/dockerfiles/Dockerfile.relayer1-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L1-L26) [dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34) [dockernet/dockerfiles/Dockerfile.juno1-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L1-L31)

## Cloning the Repository

### Basic Clone

### Initializing Submodules

Stride uses git submodules for external chain dependencies (Gaia, Osmosis, Juno, etc.) and testing libraries (BATS). Initialize these with:

This executes [Makefile119-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L119-L121):

- `git submodule sync --recursive`
- `git submodule update --init --recursive --depth 1`

### Submodule Structure

**Sources:** [.gitmodules1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L45)

## Building the Binary

### Standard Build

The primary build target compiles the `strided` binary:

This executes [Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75):

1. Creates `build/` directory
2. Compiles with `go build -mod=readonly` using configured build flags
3. Uses `-trimpath` to remove absolute paths
4. Outputs to `$(BUILDDIR)` (defaults to `./build/`)

### Build Output

After a successful build:

- Binary location: `./build/strided`
- The binary is **not** installed to `$GOPATH/bin` (use `make install` for that)

### Linux Cross-Compilation

To build for Linux from any platform:

This sets `GOOS=linux GOARCH=amd64` and invokes the standard build target [Makefile77-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L77-L78)

**Sources:** [Makefile72-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L78)

## Build Configuration

### Build Tags

Build tags control optional features, primarily ledger hardware wallet support.

Default tags [Makefile19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L19-L19):

- `netgo` - Use Go's built-in network stack

Optional tags based on `LEDGER_ENABLED` [Makefile18-41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L18-L41):

- `ledger` - Enable hardware wallet support (requires gcc)

Override ledger support:

### Linker Flags

Version information is embedded at build time via ldflags [Makefile52-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L52-L56):

| Flag | Value | Source |
| --- | --- | --- |
| `version.Name` | `stride` | Hardcoded |
| `version.AppName` | `strided` | Hardcoded |
| `version.Version` | Git tag | `git describe --tags` |
| `version.Commit` | Git commit hash | `git log -1 --format='%H'` |
| `version.BuildTags` | Comma-separated tags | From build\_tags |

Static linking (optional) [Makefile58-60](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L58-L60):

This adds `-linkmode=external -extldflags "-Wl,-z,muldefs -static"` for fully static binaries.

### Build Flags Summary

The complete `BUILD_FLAGS` variable [Makefile64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L64-L64):

**Sources:** [Makefile17-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L17-L64)

## Installing the Binary

### Install to PATH

To install `strided` to `$GOPATH/bin`:

This executes [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81):

The binary is installed to:

- Default: `~/go/bin/strided`
- Custom `$GOPATH`: `$GOPATH/bin/strided`

Ensure `$GOPATH/bin` is in your `PATH`:

Verify installation:

**Sources:** [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81)

## Protobuf Generation

### When Protobuf Generation is Needed

Regenerate protobuf files when:

- Modifying `.proto` files in `proto/stride/`
- Updating protobuf dependencies
- After pulling changes that modify proto definitions

### Generating Protobuf Files

This is part of the `proto-all` meta-target [Makefile184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L184-L184):

### Protobuf Generation Flow

The generation process [Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189):

1. Runs Docker container with proto-builder image (version 0.14.0)
2. Mounts current directory as `/workspace`
3. Executes `scripts/protocgen.sh` inside container

Container details [Makefile181-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L181-L182):

- Image: `ghcr.io/cosmos/proto-builder:0.14.0`
- Uses user UID mapping for file permissions

### Additional Protobuf Commands

**Format protobuf files:**

Uses `clang-format` via Docker [Makefile191-194](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L191-L194)

**Lint protobuf files:**

Uses `buf lint` via Docker [Makefile201-202](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L201-L202)

**Check breaking changes:**

Compares against main branch [Makefile204-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L204-L205)

**Sources:** [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205)

## Build System Architecture

### Make Target Dependencies

### Build Variables

| Variable | Default | Description |
| --- | --- | --- |
| `VERSION` | Git describe output | Semantic version from git tags |
| `COMMIT` | Git commit hash | Current commit SHA |
| `BUILDDIR` | `./build` | Output directory for binaries |
| `LEDGER_ENABLED` | `true` | Enable hardware wallet support |
| `LINK_STATICALLY` | `false` | Create statically-linked binary |

**Sources:** [Makefile1-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L15) [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84)

## Cleaning Build Artifacts

Remove compiled binaries:

This removes all contents of the `build/` directory [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84):

**Note:** This does not clean:

- Generated protobuf files (those are committed)
- Installed binaries in `$GOPATH/bin`
- Docker images or containers

**Sources:** [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84)

## Common Build Scenarios

### Development Build

Standard build with ledger support:

### CI/CD Build

Static binary without ledger:

### Quick Iteration

Install directly to PATH after code changes:

### After Proto Changes

Regenerate protobuf files and rebuild:

### Clean Rebuild

Remove artifacts and rebuild from scratch:

**Sources:** [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84) [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205)
