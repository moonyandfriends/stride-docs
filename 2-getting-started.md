# Getting Started

Relevant source files

- [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)
- [README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md)
- [app/upgrades/v26/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go)
- [dockernet/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md)
- [dockernet/build.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh)
- [dockernet/config.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh)
- [dockernet/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml)
- [dockernet/dockerfiles/Dockerfile.evmos](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.evmos)
- [dockernet/dockerfiles/Dockerfile.gaia](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.gaia)
- [dockernet/src/init\_chain.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh)
- [dockernet/src/start\_relayers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/start_relayers.sh)
- [dockernet/tests/integration\_tests.bats](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats)
- [dockernet/tests/run\_all\_tests.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh)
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

This page provides a comprehensive guide for developers who want to set up, build, and run Stride locally for development and testing. It covers the available development environments, prerequisites, and basic workflows to get you productive quickly.

For information about the overall architecture of Stride, see [Overview](/1-overview). For detailed instructions on specific development workflows, see:

- [Building and Installing](/2-1-building-and-installing) - Compiling binaries and generating protobuf files
- [Running LocalStride](/2-2-running-localstride) - Starting a local single-chain testnet
- [Running DockerNet](/2-3-running-dockernet) - Starting a full multi-chain environment with relayers

## Prerequisites

Before getting started with Stride development, ensure you have the following installed:

| Tool | Purpose | Minimum Version |
| --- | --- | --- |
| **Go** | Build the Stride binary | 1.22+ |
| **Make** | Execute build commands | Any recent version |
| **Docker** | Run containerized environments | 20.10+ |
| **Git** | Clone repository and submodules | 2.0+ |
| **Python3** | State export testing scripts | 3.7+ |

Sources: [Makefile1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L10) [dockernet/dockerfiles/Dockerfile.gaia1-6](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.gaia#L1-L6)

## Development Environment Options

Stride provides three distinct development environments, each optimized for different testing scenarios:

**Sources:** [testutil/localstride/README.md1-80](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L80) [dockernet/README.md1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L1-L10) [Makefile163-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L163-L298)

### Environment Comparison

| Feature | LocalStride Clean | LocalStride State-Export | DockerNet |
| --- | --- | --- | --- |
| **Startup Time** | ~10 seconds | ~5 minutes (first run) | ~2 minutes |
| **Memory Usage** | Low (~500MB) | High (~15GB) | Medium (~5GB) |
| **Chains** | Stride only | Stride only | Stride + Host chains |
| **IBC Support** | No | No | Yes (via relayers) |
| **State** | Empty genesis | Mainnet snapshot | Fresh genesis |
| **Best For** | Quick iteration | Upgrade testing | Integration testing |

**Sources:** [testutil/localstride/README.md76-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L76-L81) [dockernet/config.sh119-148](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L119-L148)

## Build System Overview

Stride uses a Makefile-based build system that orchestrates binary compilation, Docker image creation, and environment management:

**Sources:** [Makefile66-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L85) [Makefile180-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L180-L205) [dockernet/build.sh10-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh#L10-L69)

## Quick Start

### First-Time Setup

1. **Clone the repository and initialize submodules:**

The submodules contain test versions of host chains (Gaia, Osmosis, etc.) and relayer implementations.

**Sources:** [README.md28-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L28-L31) [Makefile119-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L119-L121)

2. **Build the Stride binary:**

This compiles `strided` to `build/strided` with appropriate build flags including version information and ledger support.

**Sources:** [Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75)

3. **Install the binary to your PATH (optional):**

This installs `strided` to `$GOPATH/bin`, making it available system-wide.

**Sources:** [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81)

### Running LocalStride

For quick feature development with a simple 2-node testnet:

The network will start with pre-configured accounts. Access it at `http://localhost:26657` (RPC) and `http://localhost:1317` (API).

**Sources:** [testutil/localstride/README.md6-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L6-L27) [Makefile214-226](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L214-L226)

### Running DockerNet

For full integration testing with multiple chains and IBC:

The `build` parameter controls which binaries to rebuild:

- `s` = Stride
- `g` = Gaia (Cosmos Hub)
- `j` = Juno
- `o` = Osmosis
- `t` = Stargaze
- `r` = Relayer
- `h` = Hermes

**Sources:** [README.md33-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L33-L51) [Makefile126-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L126-L130) [dockernet/build.sh87-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh#L87-L109)

## Key Make Targets Reference

### Build & Clean

| Target | Description | Output |
| --- | --- | --- |
| `make build` | Build strided binary | `build/strided` |
| `make build-linux` | Build for Linux (cross-compile) | `build/strided` (Linux) |
| `make install` | Install to $GOPATH/bin | `$GOPATH/bin/strided` |
| `make clean` | Remove build artifacts | Deletes `build/*` |
| `make proto-gen` | Generate protobuf Go code | `x/*/types/*.pb.go` |

**Sources:** [Makefile72-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L84) [Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189)

### Testing

| Target | Description | When to Use |
| --- | --- | --- |
| `make test-unit` | Run all unit tests | After code changes |
| `make test-unit-path path={module}` | Run tests for specific module | Testing single module |
| `make test-integration-docker` | Run BATS integration tests | Before submitting PR |
| `make test-cover` | Generate coverage report | Checking test coverage |

**Sources:** [Makefile100-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L100-L113) [README.md84-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L84-L91)

### DockerNet

| Target | Description | Chains Started |
| --- | --- | --- |
| `make start-docker` | Start default host chains | Stride + GAIA |
| `make start-docker-all` | Start all host chains | Stride + GAIA + EVMOS + HOST |
| `make stop-docker` | Stop and remove containers | N/A |
| `make clean-docker` | Stop and clean all state | N/A |
| `make build-docker build={flags}` | Build specific Docker images | Depends on flags |

**Sources:** [Makefile126-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L126-L141) [dockernet/config.sh35-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L35-L39)

### LocalStride

| Target | Description | Use Case |
| --- | --- | --- |
| `make localnet-init` | Initialize clean LocalStride | First-time setup |
| `make localnet-start` | Start LocalStride (attached) | Development |
| `make localnet-startd` | Start LocalStride (detached) | Background operation |
| `make localnet-stop` | Stop LocalStride | Pause development |
| `make localnet-clean` | Clean LocalStride state | Fresh start |

**Sources:** [Makefile214-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L214-L229) [testutil/localstride/README.md12-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L12-L55)

### LocalStride State-Export

| Target | Description | Memory Required |
| --- | --- | --- |
| `make localnet-state-export-init` | Initialize state-export environment | 15GB+ |
| `make localnet-state-export-start` | Start with mainnet state | 15GB+ |
| `make localnet-state-export-stop` | Stop state-export nodes | N/A |
| `make localnet-state-export-upgrade` | Submit upgrade proposal | 15GB+ |

**Sources:** [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) [testutil/localstride/README.md76-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L76-L175)

## Common Development Workflows

### Workflow 1: Feature Development

**Sources:** [README.md20-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L20-L27) [testutil/localstride/README.md6-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L6-L55)

### Workflow 2: IBC Integration Testing

**Sources:** [README.md63-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L63-L77) [dockernet/tests/integration\_tests.bats1-396](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L396)

### Workflow 3: Upgrade Testing

**Sources:** [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/testnetify.py1-470](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L470) [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69)

## Configuration Files

Key configuration files you should be aware of:

| File | Purpose | When to Modify |
| --- | --- | --- |
| `dockernet/config.sh` | DockerNet chain parameters, denoms, mnemonics | Adding host zones |
| `dockernet/docker-compose.yml` | Container definitions and ports | Service configuration |
| `testutil/localstride/localnet/docker-compose.yml` | LocalStride container setup | Port conflicts |
| `testutil/localstride/state-export/scripts/testnetify.py` | Genesis transformation logic | State export customization |
| `Makefile` | Build and environment orchestration | Adding new targets |

**Sources:** [dockernet/config.sh1-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L634) [dockernet/docker-compose.yml1-302](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L302) [testutil/localstride/state-export/scripts/testnetify.py1-470](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L470)

## Testnet Account Access

All test environments come pre-configured with accounts for testing:

### Default Validator Account (All Environments)

```
Mnemonic: close soup mirror crew erode defy knock trigger gather eyebrow tent farm gym gloom base lemon sleep weekend rich forget diagram hurt prize fly
Address: stride1wal8dgs7whmykpdaz0chan2f54ynythkz0cazc
```

This account has sufficient balance on all chains in DockerNet and is the primary validator in LocalStride environments.

**Sources:** [dockernet/config.sh150](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L150-L150) [README.md57-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L57-L61)

### LocalStride Additional Accounts

LocalStride provides 10 additional pre-funded test accounts (`ls-test1` through `ls-test10`). Add them to your keyring:

**Sources:** [testutil/localstride/README.md34-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L34-L73) [Makefile211-212](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L211-L212)

## Logs and Debugging

### DockerNet Logs

All DockerNet services log to `dockernet/logs/`:

**Sources:** [dockernet/config.sh13-16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L13-L16)

### LocalStride Logs

LocalStride logs to stdout. Use Docker commands:

**Sources:** [testutil/localstride/localnet/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/docker-compose.yml#L1-L39) [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

## Next Steps

Now that you understand the development environment options, proceed to:

1. **[Building and Installing](/2-1-building-and-installing)** - Detailed instructions on compiling binaries, managing dependencies, and generating protobuf files
2. **[Running LocalStride](/2-2-running-localstride)** - Complete guide to both clean and state-export LocalStride modes
3. **[Running DockerNet](/2-3-running-dockernet)** - In-depth DockerNet usage, including adding host zones and running integration tests

For understanding the core concepts behind Stride's liquid staking system, see [Core Concepts](/3-core-concepts).

For detailed development and testing workflows, see [Development and Testing](/6-development-and-testing).
