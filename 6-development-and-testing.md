# Development and Testing

Relevant source files

- [.gitignore](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitignore)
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

This page provides a comprehensive overview of Stride's development and testing infrastructure. It covers the build system, testing environments (DockerNet, LocalStride), integration test framework, and development workflows used to build, test, and validate changes to the Stride blockchain.

For detailed information on specific topics:

- Build system configuration and Make targets: see [Build System](/6-1-build-system)
- Unit tests and testing utilities: see [Testing Infrastructure](/6-2-testing-infrastructure)
- Writing and running BATS integration tests: see [DockerNet Integration Tests](/6-3-dockernet-integration-tests)
- Testing upgrades with mainnet state: see [State-Export Testing](/6-4-state-export-testing)
- Automated CI/CD workflows: see [CI/CD Pipeline](/6-5-cicd-pipeline)

## Development Environment Architecture

Stride provides three distinct development environments, each serving different testing purposes. The choice of environment depends on whether developers need full multi-chain integration testing, basic local testing, or realistic upgrade validation with production state.

**Sources:** [Makefile1-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L298) [dockernet/docker-compose.yml1-303](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L303) [testutil/localstride/README.md1-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L320) [dockernet/README.md1-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L1-L176)

## Build System Overview

The build system is orchestrated through the `Makefile`, which provides standardized commands for compiling binaries, generating protobuf code, building Docker images, and managing test environments. All build operations flow through Make targets that invoke underlying shell scripts and Docker commands.

### Build Process Flow

**Build flags and linker variables:**

The build process injects version information and build tags through linker flags. These are defined in [Makefile52-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L52-L64) and include:

- `version.Name=stride`
- `version.AppName=strided`
- `version.Version` (from git tags)
- `version.Commit` (from git log)
- `version.BuildTags` (including ledger support flags)

**Sources:** [Makefile66-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L85) [dockernet/build.sh1-110](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh#L1-L110)

### Key Build Targets

| Make Target | Purpose | Key Files/Scripts |
| --- | --- | --- |
| `build` | Compile `strided` binary locally | [Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75) |
| `install` | Install `strided` to `$GOPATH/bin` | [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81) |
| `proto-gen` | Generate Go code from `.proto` files | [Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189) |
| `build-docker` | Build Docker images for chains and relayers | [Makefile123-124](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L123-L124) [dockernet/build.sh11-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh#L11-L69) |
| `clean` | Remove build artifacts | [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84) |

The `build-docker` target accepts a `build` parameter to specify which chains to rebuild:

- `s` = Stride
- `g` = Gaia (Cosmos Hub)
- `j` = Juno
- `o` = Osmosis
- `t` = Stargaze
- `e` = Evmos
- `r` = Go Relayer
- `h` = Hermes Relayer

**Example usage:**

**Sources:** [Makefile66-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L66-L84) [README.md36-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L36-L51)

## DockerNet Testing Environment

DockerNet is a complete multi-chain testing environment running in Docker containers. It provides a full integration test environment with multiple blockchains, IBC relayers, and automated test scripts. This is the primary environment for validating cross-chain liquid staking functionality.

### DockerNet Architecture

**Sources:** [dockernet/docker-compose.yml1-303](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L303) [dockernet/config.sh1-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L634)

### DockerNet Configuration

The DockerNet environment is configured through several key files:

**Chain configuration:** [dockernet/config.sh1-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L634) defines:

- Chain IDs, denominations, RPC ports
- Node counts and prefixes
- Epoch durations (configured short for testing)
- Mnemonics for validators and test accounts
- IBC denom hashes for each transfer channel

**Example configuration values:**

**Network initialization:** [dockernet/src/init\_chain.sh1-389](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L1-L389) handles:

- Creating validator keys from mnemonics
- Initializing chain state directories
- Configuring genesis files (epochs, staking params, ICA/ICQ)
- Setting up persistent peers between nodes

**Sources:** [dockernet/config.sh122-136](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L122-L136) [dockernet/src/init\_chain.sh34-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L34-L96)

### Starting and Stopping DockerNet

**Starting DockerNet:**

The `start-docker` target [Makefile126-127](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L126-L127) executes:

1. `make stop-docker` - Cleans up any existing containers
2. `make build-docker` - Builds specified chain binaries and images
3. `dockernet/start_network.sh` - Initializes chains and starts containers

**Stopping DockerNet:**

**Sources:** [Makefile126-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L126-L141) [README.md27-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L27-L55)

## Integration Testing with BATS

DockerNet integration tests are written in BATS (Bash Automated Testing System) and validate end-to-end liquid staking workflows across multiple chains. Tests are executed sequentially, with each test building on the state created by previous tests.

### Test Execution Flow

**Sources:** [dockernet/tests/integration\_tests.bats1-396](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L396)

### BATS Test Structure

Each test file follows this pattern:

**File header and setup:**

**Test case example:**

**Sources:** [dockernet/tests/integration\_tests.bats6-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L61) [dockernet/tests/integration\_tests.bats126-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L126-L158)

### Running Integration Tests

**Run all tests against all host chains:**

This executes [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11) which iterates through `HOST_CHAINS` array and runs the test suite against each chain with the appropriate channel number.

**Run tests against a specific chain:**

**Sources:** [Makefile109-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L109-L113) [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11)

### Helper Functions for Testing

The test suite uses utility functions defined in [dockernet/config.sh416-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L416-L634):

| Function | Purpose | Example |
| --- | --- | --- |
| `GET_BALANCE` | Query account balance for a denom | `GET_BALANCE STRIDE $(STRIDE_ADDRESS) ustrd` |
| `WAIT_FOR_BALANCE_CHANGE` | Poll until balance changes | `WAIT_FOR_BALANCE_CHANGE STRIDE $addr $denom` |
| `WAIT_FOR_DELEGATION_CHANGE` | Poll until total delegation changes | `WAIT_FOR_DELEGATION_CHANGE $chain_id $min_change` |
| `WAIT_FOR_BLOCK` | Wait for N blocks to be produced | `WAIT_FOR_BLOCK $STRIDE_LOGS 5` |
| `WAIT_FOR_STRING` | Wait for string to appear in logs | `WAIT_FOR_STRING $STRIDE_LOGS "success"` |
| `GET_ICA_ADDR` | Get ICA address for host zone | `GET_ICA_ADDR GAIA delegation` |
| `GET_VAL_ADDR` | Get validator operator address | `GET_VAL_ADDR GAIA 1` |

**Sources:** [dockernet/config.sh416-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L416-L634)

## LocalStride Testing Environments

LocalStride provides two modes for local development and testing: a clean environment with fresh genesis, and a state-export mode that forks mainnet state for realistic upgrade testing.

### LocalStride Clean Mode

This mode creates a simple 2-node Stride testnet with fresh genesis state, suitable for rapid development iteration and basic functionality testing.

**Starting LocalStride Clean:**

The environment is configured in [testutil/localstride/localnet/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/docker-compose.yml) and provides pre-funded test accounts [testutil/localstride/README.md56-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L56-L73)

**Sources:** [Makefile214-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L214-L229) [testutil/localstride/README.md1-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L74)

### LocalStride State-Export Mode

This mode initializes a local testnet using exported mainnet state, enabling realistic upgrade testing with production data. This is critical for validating upgrade handlers before mainnet deployment.

**Workflow for state-export testing:**

**Sources:** [testutil/localstride/README.md76-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L76-L320)

### Testnetify Script

The `testnetify.py` script [testutil/localstride/state-export/scripts/testnetify.py1-358](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L358) transforms exported mainnet genesis to work on a local testnet:

**Key transformations:**

1. **Validator replacement** - Replaces Mendel validator keys with local validator keys [testutil/localstride/state-export/scripts/testnetify.py56-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L56-L71)
2. **Account replacement** - Replaces Mendel's account with local test account [testutil/localstride/state-export/scripts/testnetify.py73-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L73-L77)
3. **Stake increase** - Increases local validator stake by `TOKEN_INCREASE` to ensure supermajority [testutil/localstride/state-export/scripts/testnetify.py24-25](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L24-L25)
4. **Epoch adjustment** - Reduces epoch durations for faster testing [testutil/localstride/state-export/scripts/testnetify.py29-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L29-L33)
5. **Voting period** - Shortens governance voting period [testutil/localstride/state-export/scripts/testnetify.py30](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L30-L30)
6. **IBC pruning** (optional) - Removes IBC state to reduce complexity [testutil/localstride/state-export/scripts/testnetify.py177-192](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L177-L192)

**Sources:** [testutil/localstride/state-export/scripts/testnetify.py1-358](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L358)

### State Comparison for Upgrades

After running an upgrade on state-export LocalStride, the `compare_before_after_state.py` script validates that state changes match expectations.

**Expected state differences** are defined in [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py14-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L14-L33):

- `/epochs/epochs` - Epoch counters advance
- `/staking/*` - Staking state evolves
- `/gov/proposals` - Upgrade proposal exists
- `/bank/balances` - Balances change due to rewards
- `/interchainquery/queries` - ICQ state updates

**Unexpected differences** indicate potential migration issues that must be investigated before mainnet upgrade.

**Sources:** [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108) [testutil/localstride/README.md315-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L315-L320)

## Common Development Workflows

### Workflow 1: Develop and Test a New Feature

**Sources:** [README.md79-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L79-L92)

### Workflow 2: Test an Upgrade Handler

**Sources:** [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320)

### Workflow 3: Add a New Host Zone

When adding a new host chain to DockerNet, developers follow a systematic process documented in [dockernet/README.md4-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L4-L176):

1. Create Dockerfile in `dockernet/dockerfiles/Dockerfile.{chain}`
2. Add chain as git submodule to `deps/{chain}`
3. Update `dockernet/build.sh` with build command
4. Add chain services to `dockernet/docker-compose.yml`
5. Add configuration to `dockernet/config.sh` (chain ID, ports, denoms, mnemonics)
6. Add relayer configuration to `dockernet/config/relayer_config_stride.yaml`
7. Generate IBC denom hashes using test in `x/stakeibc/keeper/get_denom_traces_test.go`
8. Add to `HOST_CHAINS` array in `dockernet/config.sh`
9. Update integration tests in `dockernet/tests/run_all_tests.sh`
10. Test with `make start-docker` and `make test-integration-docker`

**Sources:** [dockernet/README.md4-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L4-L176)

## Make Target Reference

### Build Targets

| Target | Description | Source |
| --- | --- | --- |
| `make build` | Compile strided binary to `build/` | [Makefile72-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L72-L75) |
| `make build-linux` | Cross-compile for Linux | [Makefile77-78](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L77-L78) |
| `make install` | Install strided to `$GOPATH/bin` | [Makefile80-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L80-L81) |
| `make clean` | Remove build artifacts | [Makefile83-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L83-L84) |
| `make proto-gen` | Generate Go code from protobuf | [Makefile186-189](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L186-L189) |
| `make build-docker` | Build Docker images | [Makefile123-124](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L123-L124) |

### Testing Targets

| Target | Description | Source |
| --- | --- | --- |
| `make test-unit` | Run all unit tests | [Makefile100-101](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L100-L101) |
| `make test-unit-path` | Run unit tests for specific module | [Makefile103-104](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L103-L104) |
| `make test-cover` | Generate coverage report | [Makefile106-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L106-L107) |
| `make test-integration-docker` | Run BATS integration tests | [Makefile109-110](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L109-L110) |
| `make test-integration-docker-all` | Run tests against all host chains | [Makefile112-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L112-L113) |

### DockerNet Targets

| Target | Description | Source |
| --- | --- | --- |
| `make start-docker` | Build and start DockerNet with default chains | [Makefile126-127](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L126-L127) |
| `make start-docker-all` | Build and start DockerNet with all host chains | [Makefile129-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L129-L130) |
| `make stop-docker` | Stop DockerNet containers | [Makefile138-140](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L138-L140) |
| `make clean-docker` | Stop and remove all DockerNet state | [Makefile132-136](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L132-L136) |

### LocalStride Targets

| Target | Description | Source |
| --- | --- | --- |
| `make localnet-init` | Initialize LocalStride clean | [Makefile214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L214-L214) |
| `make localnet-start` | Start LocalStride clean | [Makefile222-223](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L222-L223) |
| `make localnet-stop` | Stop LocalStride | [Makefile228-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L228-L229) |
| `make localnet-keys` | Add test keys to keyring | [Makefile211-212](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L211-L212) |
| `make localnet-state-export-init` | Initialize state-export LocalStride | [Makefile231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L231) |
| `make localnet-state-export-start` | Start state-export LocalStride | [Makefile236-237](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L236-L237) |
| `make localnet-state-export-stop` | Stop state-export LocalStride | [Makefile251-252](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L251-L252) |
| `make localnet-state-export-peer` | Connect nodes | [Makefile242-243](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L242-L243) |
| `make localnet-state-export-upgrade` | Submit upgrade proposal | [Makefile248-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L248-L249) |

**Sources:** [Makefile1-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L1-L298)

## Test Accounts and Mnemonics

DockerNet and LocalStride provide pre-configured test accounts with known mnemonics for easy testing. These accounts are funded during genesis and available across all chains.

**Validator account** (VAL\_MNEMONIC\_1):

```
close soup mirror crew erode defy knock trigger gather eyebrow tent farm gym gloom base lemon sleep weekend rich forget diagram hurt prize fly
```

This mnemonic has tokens on every chain in DockerNet and is the primary validator. [dockernet/config.sh150](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L150-L150) [README.md58-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L58-L61)

**User test account** (USER\_MNEMONIC):

```
brief play describe burden half aim soccer carbon hope wait output play vacuum joke energy crucial output mimic cruise brother document rail anger leaf
```

This account is used in integration tests for liquid staking operations. [dockernet/config.sh163](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L163-L163)

**LocalStride validator account**:

```
deer gaze swear marine one perfect hero twice turkey symbol mushroom hub escape accident prevent rifle horse arena secret endless panel equal rely payment
```

Used as the majority validator in state-export mode. [testutil/localstride/README.md63](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L63-L63)

**Sources:** [dockernet/config.sh150-164](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L150-L164) [testutil/localstride/README.md56-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L56-L73)

## Log Files and Debugging

DockerNet and LocalStride write logs to dedicated files for debugging purposes.

**DockerNet log locations:**

- `dockernet/logs/stride.log` - Stride chain logs [dockernet/config.sh14](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L14-L14)
- `dockernet/logs/tx.log` - Transaction logs [dockernet/config.sh15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L15-L15)
- `dockernet/logs/keys.log` - Key generation logs [dockernet/config.sh16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L16-L16)
- `dockernet/logs/relayer-{chain}.log` - Relayer logs per chain

**Viewing logs in real-time:**

**LocalStride logs:**

**Common debugging patterns:**

1. **Transaction failures** - Check `dockernet/logs/tx.log` for error codes
2. **IBC relay issues** - Check `dockernet/logs/relayer-{chain}.log` for packet relay errors
3. **Epoch operations** - Search stride.log for `[DELEGATION]`, `[REDEMPTION]`, `[REINVEST]` markers
4. **Integration test failures** - BATS outputs include specific assertions that failed

**Sources:** [dockernet/config.sh13-16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L13-L16) [dockernet/config.sh428-432](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L428-L432)
