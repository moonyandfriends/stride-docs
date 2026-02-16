# Testing Infrastructure

Relevant source files

- [.gitignore](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitignore)
- [README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md)
- [app/ante\_handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go)
- [app/app.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go)
- [app/apptesting/test\_helpers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go)
- [app/test\_setup.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go)
- [app/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go)
- [app/upgrades/v12/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go)
- [app/upgrades/v14/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go)
- [app/upgrades/v28/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go)
- [app/upgrades/v28/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go)
- [cmd/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/cmd/consumer.go)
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
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

## Purpose and Scope

This document describes Stride's comprehensive testing infrastructure, including unit tests, integration tests, and testing utilities. It covers the test harness architecture, helper functions, and multi-chain testing environments used to validate blockchain functionality. For information about building the project, see [Building and Installing](/2-1-building-and-installing). For details on running specific test environments, see [Running DockerNet](/2-3-running-dockernet).

---

## Testing Architecture Overview

Stride employs a three-tiered testing strategy that validates functionality at different levels of the system.

**Sources:** [app/apptesting/test\_helpers.go60-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L60-L103) [dockernet/tests/integration\_tests.bats1-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L61) [testutil/network/network.go1-60](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go#L1-L60)

---

## Unit Testing Infrastructure

### AppTestHelper Structure

The `AppTestHelper` provides a comprehensive test harness for unit tests with optional IBC support. It initializes a full Stride application with mock chains and relayers.

**Sources:** [app/apptesting/test\_helpers.go65-102](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L65-L102) [app/apptesting/test\_helpers.go177-192](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L177-L192)

### Key Testing Structures

| Structure | Purpose | File Location |
| --- | --- | --- |
| `AppTestHelper` | Full test suite with IBC support | [app/apptesting/test\_helpers.go65-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L65-L83) |
| `SuitelessAppTestHelper` | Minimal test harness for genesis tests | [app/apptesting/test\_helpers.go60-63](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L60-L63) |
| `QueryServiceTestHelper` | gRPC query testing helper | [app/apptesting/test\_helpers.go94-97](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L94-L97) |
| `TestAccs` | Pre-generated test accounts | [app/apptesting/test\_helpers.go98](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L98-L98) |

**Sources:** [app/apptesting/test\_helpers.go60-102](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L60-L102)

### Unit Test Setup Flow

**Sources:** [app/apptesting/test\_helpers.go86-102](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L86-L102) [app/apptesting/test\_helpers.go106-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L106-L130)

### Testing Utilities

The test helper provides utility functions for common testing operations:

| Function | Purpose | Location |
| --- | --- | --- |
| `FundModuleAccount` | Mint coins to module account | [app/apptesting/test\_helpers.go144-150](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L144-L150) |
| `FundAccount` | Mint and send coins to user | [app/apptesting/test\_helpers.go153-159](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L153-L159) |
| `CompareCoins` | Assert coin equality with clear errors | [app/apptesting/test\_helpers.go162-164](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L162-L164) |
| `CreateRandomAccounts` | Generate test addresses | [app/apptesting/test\_helpers.go167-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L167-L175) |

**Sources:** [app/apptesting/test\_helpers.go144-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L144-L175)

### IBC Testing Setup

For tests requiring IBC functionality, the `SetupIBCChains` method configures a full IBC environment:

**Sources:** [app/apptesting/test\_helpers.go178-192](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L178-L192) [app/apptesting/test\_helpers.go195-219](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L195-L219) [app/apptesting/test\_helpers.go222-343](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L222-L343)

---

## Integration Testing Infrastructure

### BATS Testing Framework

Integration tests use the Bash Automated Testing System (BATS) to validate end-to-end functionality across multiple chains running in Docker containers.

**Sources:** [dockernet/tests/integration\_tests.bats6-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L61) [dockernet/config.sh1-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L50)

### Integration Test Configuration

The `setup_file` function initializes test parameters from the environment:

| Variable | Purpose | Example |
| --- | --- | --- |
| `CHAIN_NAME` | Host zone to test | `GAIA`, `OSMO`, `EVMOS` |
| `TRANSFER_CHANNEL_NUMBER` | IBC channel number | `0`, `1`, `2` |
| `HOST_CHAIN_ID` | Chain identifier | `GAIA`, `JUNO`, `OSMO` |
| `HOST_DENOM` | Native token denom | `uatom`, `ujuno`, `uosmo` |
| `HOST_IBC_DENOM` | IBC token on Stride | `ibc/27394FB...` |

**Sources:** [dockernet/tests/integration\_tests.bats6-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L61)

### Sample Integration Test Structure

**Sources:** [dockernet/tests/integration\_tests.bats126-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L126-L158)

### Integration Test Example

The liquid staking test demonstrates the complete flow:

**Sources:** [dockernet/tests/integration\_tests.bats126-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L126-L158)

---

## DockerNet Test Environment

### DockerNet Architecture

DockerNet provides a complete multi-chain environment for integration testing with configurable host zones.

**Sources:** [dockernet/docker-compose.yml1-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L1-L50) [dockernet/config.sh1-200](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L200) [dockernet/src/init\_chain.sh1-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L1-L50)

### DockerNet Configuration

Key configuration parameters for the test environment:

| Parameter | Mainnet Value | DockerNet Value | Purpose |
| --- | --- | --- | --- |
| `STRIDE_DAY_EPOCH_DURATION` | 24 hours | 80s | Day epoch for unbonding |
| `STRIDE_EPOCH_EPOCH_DURATION` | 6 hours | 20s | Stride epoch for operations |
| `UNBONDING_TIME` | 21 days | 240s | Unbonding period |
| `VOTING_PERIOD` | 3-14 days | 30s | Governance voting period |
| `BLOCK_TIME` | ~6s | 1s | Block production time |

**Sources:** [dockernet/config.sh122-136](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L122-L136)

### Chain Initialization Process

**Sources:** [dockernet/src/init\_chain.sh33-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh#L33-L96)

### Host Zone Configuration

Each host zone is configured with specific parameters:

**Sources:** [dockernet/config.sh205-218](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L205-L218)

---

## Upgrade Testing Infrastructure

### Upgrade Test Pattern

Upgrade tests validate blockchain state migrations using the `UpgradeTestSuite`:

**Sources:** [app/upgrades/v28/upgrades\_test.go63-79](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L63-L79)

### Upgrade Test Structure

**Sources:** [app/upgrades/v28/upgrades\_test.go63-79](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L63-L79)

### Upgrade Handler Testing

Each upgrade handler is tested for specific migrations:

| Migration | Test Function | Validated Change |
| --- | --- | --- |
| Redemption Rate Bounds | `SetupTestUpdateRedemptionRateBounds` | Outer bounds adjusted |
| Consumer ID | `checkConsumerParams` | Consumer ID set to "1" |
| Stale ICQ | `SetupTestICQStore` | Query deleted |
| Max ICA Messages | `SetupTestMaxIcasBand` | MaxMessagesPerIcaTx set |

**Sources:** [app/upgrades/v28/upgrades\_test.go81-143](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L81-L143)

---

## Testing Dependencies

### Go Testing Libraries

Key testing dependencies from `go.mod`:

**Sources:** [go.mod45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L45-L45)

### BATS Testing Libraries

Integration tests use BATS extension libraries:

- `bats-support`: Helper functions for test output
- `bats-assert`: Rich assertion functions

**Sources:** [dockernet/tests/integration\_tests.bats3-4](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L3-L4)

---

## Running Tests

### Unit Tests

**Sources:** [README.md84-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L84-L91)

### Integration Tests

**Sources:** [README.md64-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L64-L77)

---

## Test Helper Functions

### Common Test Utilities

| Function | Purpose | Return Value |
| --- | --- | --- |
| `GET_BALANCE` | Query account balance for denom | Balance as integer |
| `WAIT_FOR_BLOCK` | Wait for N blocks to pass | None |
| `WAIT_FOR_BALANCE_CHANGE` | Poll until balance changes | None |
| `WAIT_FOR_STRING` | Wait for log message | None |
| `GET_ICA_ADDR` | Get ICA address for host zone | Bech32 address |
| `GET_VAL_ADDR` | Get validator address | Valoper address |

**Sources:** [dockernet/tests/integration\_tests.bats94-170](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L94-L170)

### Account Management

Test accounts are pre-generated with known mnemonics:

**Sources:** [dockernet/config.sh149-163](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L149-L163)

---

## Test Data Management

### Initial Token Allocations

Test accounts are funded with predefined token amounts:

| Account Type | Amount | Unit | Purpose |
| --- | --- | --- | --- |
| Validators | 5,000,000 | Macro-unit | Staking and governance |
| Stake Accounts | 5,000 | Macro-unit | Liquid staking tests |
| Admin | 1,000 | Macro-unit | Administrative operations |
| Users | 100 | Macro-unit | Transaction tests |

Note: Amounts are in macro-units (e.g., 5000000STRD = 5000000000000ustrd)

**Sources:** [dockernet/config.sh143-147](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L143-L147)

### IBC Denom Tracking

Integration tests track IBC denoms for each channel:

**Sources:** [dockernet/config.sh68-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L68-L73)
