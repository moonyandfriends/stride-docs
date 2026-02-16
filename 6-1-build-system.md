# Build System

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

This document describes the build system infrastructure for the Stride blockchain, including binary compilation, Docker image creation, protobuf generation, and testing environment setup. The build system uses Make as the primary orchestration tool and supports multiple compilation targets and testing scenarios.

For information about testing strategies and workflows, see [Testing Infrastructure](/6-2-testing-infrastructure). For CI/CD automation, see [CI/CD Pipeline](/6-5-cicd-pipeline). For upgrade-specific build processes, see [Testing Upgrades](/7-3-testing-upgrades).

## Core Build Architecture

The Stride build system is centered around a comprehensive Makefile that orchestrates compilation, containerization, and environment setup. The system supports both native binary builds and Docker-based multi-chain testing environments.

**Diagram: Build System Architecture**

Sources: [Makefile1-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L298) [.gitmodules1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L45)

## Build Configuration

### Build Flags and Tags

The build system supports conditional compilation features through build tags. The most significant is ledger support, which can be enabled or disabled based on the target platform.

| Configuration Variable | Default | Purpose |
| --- | --- | --- |
| `LEDGER_ENABLED` | `true` | Enable hardware wallet support |
| `BUILD_TAGS` | `netgo` | Go build tags for networking |
| `LINK_STATICALLY` | `false` | Static linking for portable binaries |
| `BUILDDIR` | `./build` | Output directory for compiled binaries |
| `VERSION` | from git tags | Semantic version embedded in binary |
| `COMMIT` | from git log | Git commit hash embedded in binary |

The ledger support detection logic handles platform-specific requirements:

[Makefile18-41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L18-L41)

Build tags are assembled and passed to the Go compiler:

[Makefile43-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L43-L49)

### Linker Flags

Version information is embedded into the binary through linker flags. This allows the `strided version` command to report accurate build metadata.

[Makefile52-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L52-L64)

The linker flags set the following variables in the compiled binary:

- `github.com/cosmos/cosmos-sdk/version.Name`: "stride"
- `github.com/cosmos/cosmos-sdk/version.AppName`: "strided"
- `github.com/cosmos/cosmos-sdk/version.Version`: Git tag (e.g., "v31.0.0")
- `github.com/cosmos/cosmos-sdk/version.Commit`: Full git commit hash
- `github.com/cosmos/cosmos-sdk/version.BuildTags`: Comma-separated build tags

Sources: [Makefile17-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L17-L64)

## Primary Build Targets

### Basic Compilation

**Diagram: Build Target Flow**

| Target | Command | Output | Use Case |
| --- | --- | --- | --- |
| `build` | `make build` | `./build/strided` | Local development, default architecture |
| `build-linux` | `make build-linux` | `./build/strided` (Linux AMD64) | Cross-compilation for Linux servers |
| `install` | `make install` | `$GOPATH/bin/strided` | Install for system-wide access |
| `clean` | `make clean` | Removes build directory | Clean rebuild |

The core build target:

[Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75)

Cross-compilation for Linux:

[Makefile77-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L77-L78)

Installation to system path:

[Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81)

Sources: [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84)

## Protobuf Generation

Stride uses Protocol Buffers for serialization and API definitions. The protobuf generation process is containerized to ensure consistency across development environments.

**Diagram: Protobuf Generation Pipeline**

The main protobuf generation target orchestrates all steps:

[Makefile184-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L184-L189)

The `proto-gen` target uses a Docker container to ensure consistent tooling:

[Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189)

Additional protobuf targets:

[Makefile191-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L191-L205)

The actual generation is handled by `scripts/protocgen.sh`, which is executed inside the container. This approach ensures all developers use the same protoc compiler version and plugin versions.

Sources: [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205)

## Docker Build System

### Multi-Chain DockerNet Environment

DockerNet is a comprehensive multi-chain testing environment that builds and orchestrates multiple blockchain networks. It uses git submodules to pull in external chain codebases.

**Diagram: DockerNet Build Pipeline**

#### Dependency Management

External chain dependencies are managed as git submodules:

[.gitmodules1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L45)

To sync and update all submodules:

[Makefile119-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L119-L121)

#### Docker Build Targets

| Target | Command | Description |
| --- | --- | --- |
| `build-docker` | `make build-docker` | Build all Docker images for DockerNet |
| `start-docker` | `make start-docker` | Stop, rebuild, and start DockerNet |
| `start-docker-all` | `make start-docker-all` | Start with all host chains (7 chains) |
| `stop-docker` | `make stop-docker` | Stop DockerNet containers |
| `clean-docker` | `make clean-docker` | Remove containers, images, and state |

[Makefile123-140](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L123-L140)

The build process is handled by `dockernet/build.sh`, which:

1. Builds the Stride binary
2. Creates Docker images for each chain
3. Tags images appropriately for docker-compose

#### Example: Osmosis Dockerfile

The Osmosis Dockerfile demonstrates a typical host chain build process:

[dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34)

Key features:

- Multi-stage build to minimize final image size
- Clones the Stride-Labs fork of Osmosis (with no-fee modifications)
- Downloads and verifies the correct libwasmvm version for CosmWasm support
- Static linking for portable binaries (`LINK_STATICALLY=true`)
- Creates non-root user for running the daemon

Sources: [Makefile119-140](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L119-L140) [.gitmodules1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L45) [dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34) [dockernet/dockerfiles/Dockerfile.relayer1-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L1-L26) [dockernet/dockerfiles/Dockerfile.juno1-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L1-L31) [dockernet/dockerfiles/Dockerfile.stars1-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars#L1-L35)

## Testing Environment Builds

### LocalStride Clean Environment

LocalStride provides a simple two-node testnet for basic development and testing. This environment starts with a fresh genesis state.

**Diagram: LocalStride Clean Build Flow**

Key targets:

[Makefile211-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L211-L229)

The Docker Compose configuration defines two Stride nodes:

[testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

Sources: [Makefile210-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L210-L229) [testutil/localstride/README.md1-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L74)

### LocalStride State-Export Environment

The state-export variant allows testing with mainnet state, critical for validating upgrades before deployment.

**Diagram: State-Export Build Pipeline**

Build targets for state-export mode:

[Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254)

#### State Transformation with testnetify.py

The `testnetify.py` script transforms mainnet state export into a testnet-compatible genesis file:

[testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387)

Key transformations performed:

1. **Chain ID replacement**: Changes `stride-1` to `localstride`
2. **Governance parameters**: Reduces voting period to 180 seconds
3. **Epoch durations**: Speeds up epoch timing for testing
4. **Validator replacement**: Replaces a mainnet validator with the local validator
5. **Account replacement**: Ensures the local account has control
6. **Token balances**: Increases validator stake and account balance
7. **Staking module updates**: Adjusts delegations, validator power, and pool balances
8. **IBC pruning** (optional): Clears IBC state for clean testing

The script uses these constants for token adjustments:

[testutil/localstride/state-export/scripts/testnetify.py24-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L24-L33)

#### Startup Script

The `start.sh` script handles first-time initialization and subsequent starts:

[testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85)

The script performs these steps on first run:

1. Install Python dependencies (Python 3, pip)
2. Initialize Stride home directory
3. Recover the validator key from mnemonic
4. Extract validator and account information
5. Run `testnetify.py` to create the modified genesis
6. Configure the node (remove seeds, expose RPC, disable fast\_sync)
7. Generate and save node ID for peering

On subsequent starts, it simply launches the node with the configured genesis.

Sources: [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/README.md75-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L175)

## Upgrade Testing Support

The build system includes special targets for testing blockchain upgrades in both DockerNet and LocalStride environments.

### DockerNet Upgrade Targets

**Diagram: Upgrade Testing Flow**

Targets for upgrade testing:

[Makefile142-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L142-L160)

### LocalStride Upgrade Targets

For LocalStride state-export environments, upgrades are tested with mainnet state:

[Makefile248-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L248-L249)

The upgrade submission script creates and votes on a software upgrade proposal:

[testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69)

The script:

1. Validates that `upgrade_name` is provided
2. Calculates upgrade height (current + 75 blocks)
3. Submits a legacy software upgrade proposal
4. Deposits minimum required tokens
5. Votes "yes" from the validator account
6. Polls proposal status until it passes or fails

Sources: [Makefile142-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L142-L160) [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69)

## State Comparison Tooling

After performing an upgrade on a state-export testnet, developers can compare the before and after states to validate the migration.

The `compare_before_after_state.py` script provides automated diff analysis:

[testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108)

Expected differences are whitelisted:

[testutil/localstride/state-export/scripts/compare\_before\_after\_state.py14-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L14-L33)

The script recursively compares JSON structures and reports unexpected differences, helping developers identify unintended state changes during upgrades.

Sources: [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108)

## Mainnet State Export Setup

For internal Stride Labs use, mainnet state exports are created on a dedicated GCP instance:

The setup script downloads mainnet snapshots and configures the node:

[testutil/localstride/state-export/scripts/setup\_node.sh1-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh#L1-L21)

This script:

1. Queries the Polkachu API for the latest pruned snapshot
2. Initializes a Stride node with mainnet chain-id
3. Downloads the mainnet genesis file
4. Configures seeds for syncing
5. Downloads and extracts the snapshot

The node is then synced to the chain head before taking a state export.

Sources: [testutil/localstride/state-export/scripts/setup\_node.sh1-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh#L1-L21) [testutil/localstride/README.md176-220](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L220)

## Integration with CI/CD

While detailed CI/CD workflows are covered in [CI/CD Pipeline](/6-5-cicd-pipeline), the build system provides specific targets for continuous integration:

| Target | Purpose |
| --- | --- |
| `gosec` | Security scanning with gosec |
| `lint` | Code linting with golangci-lint |
| `test-unit` | Run unit tests for all modules |
| `test-unit-path` | Run unit tests for specific module |
| `test-cover` | Generate coverage report |
| `test-integration-docker` | Run BATS integration tests |
| `test-integration-docker-all` | Run integration tests with all host chains |

[Makefile90-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L90-L113)

These targets are invoked by GitHub Actions workflows to ensure code quality and functionality before merging.

Sources: [Makefile86-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L86-L113)

## Build System File Structure

The complete build system spans multiple directories:

```
stride/
├── Makefile                           # Main build orchestration
├── go.mod                            # Go dependencies
├── .gitmodules                       # External chain submodules
├── scripts/
│   ├── protocgen.sh                  # Protobuf generation
│   └── local-to-mainnet/            # Local-to-mainnet testing
├── dockernet/
│   ├── build.sh                      # Docker build script
│   ├── start_network.sh             # Network startup script
│   ├── docker-compose.yml           # Multi-chain orchestration
│   ├── dockerfiles/
│   │   ├── Dockerfile               # Stride node image
│   │   ├── Dockerfile.gaia          # Cosmos Hub image
│   │   ├── Dockerfile.osmo          # Osmosis image
│   │   ├── Dockerfile.juno          # Juno image
│   │   ├── Dockerfile.relayer       # IBC relayer image
│   │   └── ...
│   └── upgrades/
│       ├── build_old_binary.sh      # Build previous version
│       └── submit_upgrade.sh        # Upgrade proposal script
├── testutil/localstride/
│   ├── localnet/
│   │   ├── docker-compose.yml       # Clean localnet config
│   │   └── add_keys.sh              # Key generation
│   └── state-export/
│       ├── docker-compose.yml       # State-export config
│       ├── state_export.json        # Mainnet state (placed here)
│       └── scripts/
│           ├── start.sh             # Container startup script
│           ├── testnetify.py        # Genesis transformation
│           ├── submit_upgrade.sh    # Upgrade proposal
│           ├── update_peers.sh      # Node peering
│           ├── setup_node.sh        # Mainnet sync setup
│           └── compare_before_after_state.py  # State diff
└── deps/                            # Git submodules (external chains)
    ├── relayer/
    ├── gaia/
    ├── juno/
    ├── osmosis/
    ├── evmos/
    ├── dydx/
    └── noble/
```

Sources: All files provided

## Summary

The Stride build system provides a comprehensive infrastructure for:

1. **Binary compilation** with version embedding and platform-specific features
2. **Protobuf generation** with containerized tooling for consistency
3. **Multi-chain testing** via DockerNet with 7+ blockchain networks
4. **Mainnet state testing** via LocalStride state-export for upgrade validation
5. **Upgrade testing** with automated proposal submission and validation
6. **CI/CD integration** with dedicated test and lint targets

The system emphasizes reproducibility through Docker containerization and provides multiple testing environments to support various development scenarios.
