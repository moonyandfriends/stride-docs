# Running DockerNet

Relevant source files

- [.gitignore](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitignore)
- [.gitmodules](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules)
- [README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md)
- [dockernet/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md)
- [dockernet/build.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh)
- [dockernet/config.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh)
- [dockernet/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml)
- [dockernet/dockerfiles/Dockerfile.evmos](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.evmos)
- [dockernet/dockerfiles/Dockerfile.gaia](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.gaia)
- [dockernet/dockerfiles/Dockerfile.juno](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno)
- [dockernet/dockerfiles/Dockerfile.osmo](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo)
- [dockernet/dockerfiles/Dockerfile.relayer](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer)
- [dockernet/dockerfiles/Dockerfile.stars](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars)
- [dockernet/src/init\_chain.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh)
- [dockernet/src/start\_relayers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/start_relayers.sh)
- [dockernet/tests/integration\_tests.bats](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats)
- [dockernet/tests/run\_all\_tests.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh)

## Purpose and Scope

DockerNet is a comprehensive multi-chain development and testing environment that runs Stride alongside multiple host chains in Docker containers. It provides a complete testing infrastructure including:

- Multiple blockchain nodes (3 nodes per chain for consensus)
- IBC relayers for cross-chain communication
- Pre-configured accounts and genesis state
- Integration testing framework using BATS

DockerNet is the primary environment for integration testing liquid staking functionality across multiple host zones. For information about running a simple local Stride testnet, see [Running LocalStride](/2-2-running-localstride). For details on writing and running integration tests, see [DockerNet Integration Tests](/6-3-dockernet-integration-tests).

Sources: [README.md20-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L20-L27) [dockernet/README.md1-3](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L1-L3)

## Architecture Overview

DockerNet orchestrates multiple blockchain networks and supporting infrastructure:

**Key Components:**

- **3 Stride nodes**: Full consensus with the first node exposing RPC/API ports
- **3 nodes per host chain**: Gaia, Juno, Osmosis, Evmos, Host (Stride), dYdX, Noble
- **1 Hermes relayer**: Handles IBC packets and Interchain Queries (ICQ)
- **Multiple Go relayers**: One per host chain for IBC packet relay

Sources: [dockernet/docker-compose.yml1-303](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L303) [README.md23-24](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L23-L24) [dockernet/config.sh35-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L35-L40)

## Quick Start

### Starting DockerNet with Default Hosts

The simplest way to start DockerNet with the default host chain (Gaia):

This builds Stride (s) and Gaia (g) binaries, creates Docker images, initializes chain state, and starts all services.

### Starting All Host Chains

To run with all supported host chains:

This starts Stride with Gaia, Juno, Osmosis, Evmos, Host, and relayers.

### Stopping DockerNet

This stops all containers and preserves state in `dockernet/state/`.

Sources: [README.md27-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L27-L56) [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)

## Build System and Binary Flags

### Build Flags

The `build` parameter accepts a combination of single-letter flags to specify which components to rebuild:

| Flag | Component | Binary | Repository |
| --- | --- | --- | --- |
| `s` | Stride | `strided` | Current repo |
| `g` | Gaia | `gaiad` | `deps/gaia` |
| `j` | Juno | `junod` | `deps/juno` |
| `o` | Osmosis | `osmosisd` | `deps/osmosis` |
| `t` | Stargaze | `starsd` | `deps/stargaze` |
| `e` | Evmos | `evmosd` | `deps/evmos` |
| `r` | Go Relayer | `rly` | `deps/relayer` |
| `h` | Hermes | N/A | Rust binary |
| `d` | dYdX | `dydxprotocold` | `deps/dydx` |
| `n` | Noble | `nobled` | `deps/noble` |

### Build Process Flow

The `build.sh` script performs the following for each chain:

1. **Local binary build**: Compiles the binary using the chain's Makefile
2. **Docker image build**: Creates a Docker image using chain-specific Dockerfiles
3. **Binary placement**: Moves built binaries to `build/` directory

Sources: [dockernet/build.sh11-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh#L11-L69) [README.md33-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L33-L56)

## Chain Configuration System

### Configuration File Structure

All chain parameters are centralized in `dockernet/config.sh`:

### Key Configuration Variables

**Stride Configuration:**

**Gaia Configuration:**

**Epoch Durations (Testnet):**

- `STRIDE_EPOCH_EPOCH_DURATION`: 20s (mainnet: 6 hours)
- `STRIDE_DAY_EPOCH_DURATION`: 80s (mainnet: 24 hours)
- `UNBONDING_TIME`: 240s (mainnet: 21 days)

These shortened durations allow rapid testing of epoch-triggered operations.

Sources: [dockernet/config.sh121-136](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L121-L136) [dockernet/config.sh180-217](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L180-L217)

## Chain Initialization Process

### Initialization Workflow

The `init_chain.sh` script initializes each chain with the following steps:

### Genesis Modifications

**Stride-Specific Genesis Configuration:**

The `set_stride_genesis` function modifies the genesis file to:

- Set epoch durations (DAY, STRIDE, MINT)
- Configure unbonding time and governance parameters
- Enable ICA controller module
- Set staketia host zone addresses (deposit, redemption, claim, safe, operator)
- Configure airdrop parameters

**Host Chain Genesis Configuration:**

The `set_host_genesis` function modifies the genesis file to:

- Set epoch durations (if chain supports epochs module)
- Configure unbonding time and governance voting periods
- Enable ICA host module
- Configure LSM parameters (Gaia only): validator bond factor, liquid staking caps
- Harshen slashing parameters for testing

Sources: [dockernet/src/init\_chain.sh34-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L34-L96) [dockernet/src/init\_chain.sh98-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L98-L141) [dockernet/src/init\_chain.sh172-389](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L172-L389)

## IBC Relayer Configuration

### Relayer Initialization

The `start_relayers.sh` script sets up IBC connections:

### Channel Topology

After relayer initialization, the following IBC channels are established:

| Connection | Stride Channel | Host Channel | Purpose |
| --- | --- | --- | --- |
| STRIDE-GAIA | channel-0 | channel-0 | Token transfers, ICA |
| STRIDE-JUNO | channel-1 | channel-0 | Token transfers, ICA |
| STRIDE-OSMO | channel-2 | channel-0 | Token transfers, ICA |
| STRIDE-EVMOS | channel-3 | channel-0 | Token transfers, ICA |

Each relayer continuously monitors and relays packets between chains.

### Relayer Service Configuration

The relayer configuration is defined in `dockernet/config/relayer_config_stride.yaml` with chain-specific parameters:

Sources: [dockernet/src/start\_relayers.sh1-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/start_relayers.sh#L1-L35) [dockernet/config.sh316-384](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L316-L384)

## Running Integration Tests

### Test Execution

DockerNet includes comprehensive integration tests written in BATS (Bash Automated Testing System):

### Test Framework Structure

### Test Categories

The integration test suite (`integration_tests.bats`) validates:

1. **Host Zone Registration**: Verifies ICA addresses are created
2. **IBC Transfers**: Tests token transfers between Stride and host chains
3. **Liquid Staking**: Validates stToken minting and delegation
4. **LSM Liquid Staking**: Tests tokenized share liquid staking (Gaia only)
5. **Autopilot**: Tests automatic liquid staking via IBC transfer memos
6. **Redemption**: Tests stToken redemption and unbonding
7. **Claims**: Validates claiming of unbonded tokens
8. **Reward Reinvestment**: Checks redemption rate increases over time

### Test Configuration

Tests run against each host chain in sequence:

Each test suite receives:

- `CHAIN_NAME`: Host chain being tested (GAIA, JUNO, OSMO, etc.)
- `TRANSFER_CHANNEL_NUMBER`: The channel index for IBC transfers

Sources: [dockernet/tests/integration\_tests.bats1-396](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L396) [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11) [README.md63-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L63-L77)

## Helper Functions and Utilities

### Chain Interaction Functions

The configuration file provides numerous helper functions for interacting with chains:

### Example Usage

**Getting an ICA address:**

**Waiting for a balance change:**

**Getting IBC denom:**

**Avoiding epoch boundaries during tests:**

Sources: [dockernet/config.sh416-633](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L416-L633)

## Logging and Debugging

### Log File Locations

All component logs are stored in `dockernet/logs/`:

```
dockernet/logs/
├── stride.log          # Stride chain logs
├── gaia.log           # Gaia chain logs
├── juno.log           # Juno chain logs
├── osmo.log           # Osmosis chain logs
├── hermes.log         # Hermes relayer logs
├── relayer-gaia.log   # Gaia Go relayer logs
├── relayer-juno.log   # Juno Go relayer logs
├── tx.log             # Transaction logs
└── keys.log           # Key generation logs
```

### Viewing Logs

**Tail Stride logs:**

**Search for specific operations:**

**View Docker container logs:**

### State Directory

Chain state is persisted in `dockernet/state/`:

```
dockernet/state/
├── stride1/
│   ├── config/
│   │   ├── genesis.json
│   │   ├── config.toml
│   │   └── app.toml
│   └── data/
├── gaia1/
│   ├── config/
│   └── data/
└── relayer-gaia/
    └── config/
```

This state persists between `make start-docker` and `make stop-docker` commands, allowing you to resume testing without re-initializing.

Sources: [dockernet/config.sh6-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L6-L17) [.gitignore18-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitignore#L18-L21)

## Test Account Mnemonics

### Pre-Configured Accounts

DockerNet includes several pre-configured accounts with test tokens on all chains:

**Validator Account 1 (Primary Test Account):**

```
close soup mirror crew erode defy knock trigger gather eyebrow tent farm
gym gloom base lemon sleep weekend rich forget diagram hurt prize fly
```

- Has tokens on every chain
- Used for most integration test operations
- Address prefix varies by chain (stride1..., cosmos1..., etc.)

**User Account (Integration Tests):**

```
brief play describe burden half aim soccer carbon hope wait output play
vacuum joke energy crucial output mimic cruise brother document rail anger leaf
```

- Used in BATS integration tests
- Has tokens on all chains
- Variable: `USER_ACCT=user`

**Stride Admin Account:**

```
tone cause tribe this switch near host damage idle fragile antique tail
soda alien depth write wool they rapid unfold body scan pledge soft
```

- Address: `stride1u20df3trc2c2zdhm8qvh2hdjx9ewh00sv6eyy8`
- Used for administrative operations

### Account Usage in Tests

The validator mnemonic can be used to interact with any chain:

Sources: [dockernet/config.sh149-191](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L149-L191) [README.md57-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L57-L62)

## Docker Compose Service Reference

### Service Naming Convention

All services follow the pattern `{chain}{node_number}`:

- `stride1`, `stride2`, `stride3`: Stride validator nodes
- `gaia1`, `gaia2`, `gaia3`: Gaia validator nodes
- `juno1`, `juno2`, `juno3`: Juno validator nodes

### Port Mappings

Only the first node of each chain exposes ports to the host machine:

| Chain | Service | RPC Port | API Port | gRPC Port |
| --- | --- | --- | --- | --- |
| Stride | stride1 | 26657 | 1317 | 9090 |
| Gaia | gaia1 | 26557 | 1307 | 9080 |
| Juno | juno1 | 26457 | 1297 | 9070 |
| Osmosis | osmo1 | 26357 | 1287 | 9060 |
| Evmos | evmos1 | 26057 | 1257 | 9030 |
| Host | host1 | 26157 | 1267 | 9040 |
| dYdX | dydx1 | 25957 | 1247 | 9020 |
| Noble | noble1 | 25857 | 1237 | 9010 |

### Relayer Services

Each relayer runs continuously with `restart: always`:

- `relayer-gaia`: Relays stride-gaia path
- `relayer-juno`: Relays stride-juno path
- `relayer-osmo`: Relays stride-osmo path
- `hermes`: Handles ICQ queries

Sources: [dockernet/docker-compose.yml1-303](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L303) [dockernet/config.sh180-313](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L180-L313)

## Advanced Configuration

### Adding a New Host Zone

To add a new host zone to DockerNet, follow these steps (detailed in `dockernet/README.md`):

1. Create Dockerfile in `dockernet/dockerfiles/Dockerfile.{chain}`
2. Add chain as git submodule in `deps/{chain}`
3. Add build flag to `dockernet/build.sh`
4. Add chain services to `docker-compose.yml` (5 nodes)
5. Add configuration variables to `dockernet/config.sh`
6. Add relayer configuration to `dockernet/config/relayer_config_stride.yaml`
7. Generate IBC denoms using test helper
8. Add chain to `HOST_CHAINS` array
9. Add integration tests to `run_all_tests.sh`
10. Test with `make start-docker` and `make test-integration-docker`

### Customizing Epoch Durations

Epoch durations can be modified in `dockernet/config.sh`:

Restart DockerNet for changes to take effect.

### Running Specific Host Zones

To run only specific host zones, modify the `HOST_CHAINS` array:

Or use the environment variable:

Sources: [dockernet/README.md4-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L4-L176) [dockernet/config.sh35-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L35-L40)
