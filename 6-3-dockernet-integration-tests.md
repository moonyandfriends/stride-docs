# DockerNet Integration Tests

Relevant source files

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

This document explains how to write and run BATS (Bash Automated Testing System) integration tests against the multi-chain DockerNet environment. These tests validate end-to-end liquid staking workflows including IBC transfers, delegation, redemption, and autopilot functionality across multiple host chains.

For information on setting up and starting DockerNet, see [Running DockerNet](/2-3-running-dockernet). For an overview of the broader testing infrastructure, see [Testing Infrastructure](/6-2-testing-infrastructure).

**Sources:** [dockernet/tests/integration\_tests.bats1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L10) [README.md63-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L63-L77)

---

## BATS Testing Framework

DockerNet integration tests use the BATS (Bash Automated Testing System) framework, installed as git submodules in the repository. BATS provides a test harness for bash scripts with support for assertions, test setup/teardown, and TAP-compliant output.

### BATS Components

The testing framework consists of three submodules:

| Component | Purpose | Location |
| --- | --- | --- |
| `bats-core` | Main test execution framework | `dockernet/tests/bats/bats-core` |
| `bats-assert` | Assertion helpers (`assert_equal`, `assert_line`, etc.) | `dockernet/tests/bats/bats-assert` |
| `bats-support` | Support functions for test utilities | `dockernet/tests/bats/bats-support` |

These are loaded at the top of test files:

**Sources:** [.gitmodules36-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L36-L44) [dockernet/tests/integration\_tests.bats3-4](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L3-L4)

---

## Test Execution Flow

### Running Tests

**Test Execution Script**

[dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11) iterates through each configured host chain and runs the test suite with appropriate environment variables:

### Environment Variables

Tests require two environment variables to be set before execution:

| Variable | Purpose | Example |
| --- | --- | --- |
| `CHAIN_NAME` | Host chain identifier (GAIA, JUNO, OSMO, etc.) | `GAIA` |
| `TRANSFER_CHANNEL_NUMBER` | IBC transfer channel number for this host | `0` (first host), `1` (second host), etc. |

**Sources:** [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11) [dockernet/tests/integration\_tests.bats6-16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L16)

---

## Test Suite Architecture

### Setup Phase

The `setup_file()` function [dockernet/tests/integration\_tests.bats6-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L61) executes once before all tests:

1. **Validates required environment variables** - Ensures `CHAIN_NAME` and `TRANSFER_CHANNEL_NUMBER` are set
2. **Sources configuration** - Loads `dockernet/config.sh` to access chain parameters
3. **Derives chain-specific variables** - Computes `HOST_CHAIN_ID`, `HOST_DENOM`, `HOST_IBC_DENOM`, validator addresses, IBC channels
4. **Defines helper functions** - Math functions for decimal arithmetic (`DECADD`, `DECMUL`, `FLOOR`, `CEIL`)

**Sources:** [dockernet/tests/integration\_tests.bats6-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L6-L61)

### Test Structure and Dependencies

Tests execute sequentially and depend on state from previous tests. Each test examines the chain state at a specific point in the liquid staking lifecycle.

**Important Design Principle:** Tests cannot be reordered without breaking them, as later tests depend on state created by earlier tests (e.g., test 8 checks that a redemption record was created by test 7).

**Sources:** [dockernet/tests/integration\_tests.bats63-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L63-L71)

---

## Key Helper Functions

DockerNet provides extensive helper functions in [dockernet/config.sh386-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L386-L634) for test assertions and chain interactions.

### Balance and State Queries

### Critical Helper Functions

| Function | Purpose | Usage Example |
| --- | --- | --- |
| `GET_BALANCE` | Query account balance for specific denom | `GET_BALANCE STRIDE $(STRIDE_ADDRESS) $HOST_IBC_DENOM` |
| `WAIT_FOR_BALANCE_CHANGE` | Block until balance changes by minimum amount | `WAIT_FOR_BALANCE_CHANGE STRIDE $(STRIDE_ADDRESS) st$HOST_DENOM` |
| `WAIT_FOR_BLOCK` | Wait for N blocks by tailing log file | `WAIT_FOR_BLOCK $STRIDE_LOGS 8` |
| `WAIT_FOR_STRING` | Wait for specific log string | `WAIT_FOR_STRING $STRIDE_LOGS "\[DELEGATION\] success"` |
| `GET_ICA_ADDR` | Get ICA address for host zone | `GET_ICA_ADDR $HOST_CHAIN_ID delegation` |
| `AVOID_EPOCH_BOUNDARY` | Ensure sufficient time remains in epoch | `AVOID_EPOCH_BOUNDARY day 25` |
| `NUMBERS_ONLY` | Extract numbers from grep output | `grep "total_delegations" | NUMBERS_ONLY` |

**Sources:** [dockernet/config.sh416-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L416-L634)

---

## Test Pattern Examples

### Pattern 1: Balance Verification

Example from [dockernet/tests/integration\_tests.bats126-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L126-L158):

**Sources:** [dockernet/tests/integration\_tests.bats126-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L126-L158)

### Pattern 2: Epoch-Triggered Operations

Example from [dockernet/tests/integration\_tests.bats161-170](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L161-L170):

**Sources:** [dockernet/tests/integration\_tests.bats161-170](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L161-L170)

### Pattern 3: Autopilot with JSON Memos

Example from [dockernet/tests/integration\_tests.bats257-274](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L274):

**Sources:** [dockernet/tests/integration\_tests.bats257-274](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L274)

---

## Complete Test Coverage

### Test Case Overview

| Test Number | Test Name | Purpose | Key Validations |
| --- | --- | --- | --- |
| 1 | Host zones registered | Verify host zone configuration | ICA addresses populated, transfer channel set |
| 2 | IBC transfer | Test bidirectional IBC transfers | Balance changes on both chains |
| 3 | Liquid stake mint and transfer | Test stToken minting | stToken balance increases, IBC denom decreases |
| 4 | Delegation on host | Verify epoch-triggered delegation | Tokens delegated to validator on host chain |
| 5 | LSM liquid stake | Test LSM tokenized shares (GAIA only) | LSM tokens converted to native stake |
| 6 | LSM with slash query | Test slash query callback | stTokens minted after query |
| 7 | Autopilot liquid stake | Test autopilot with memo | stTokens auto-minted from IBC transfer |
| 8 | Autopilot liquid stake and transfer | Test autopilot with ibc\_receiver | stTokens sent to different address |
| 9 | Autopilot redeem stake | Test autopilot redemption | Redemption record created |
| 10 | Redemption and undelegation | Test manual redemption | Tokens transferred to redemption ICA |
| 11 | Claim redeemed tokens | Test claim flow | Native tokens returned to user |
| 12 | Rewards reinvested | Verify exchange rate increase | Redemption rate > 1.0 |

**Sources:** [dockernet/tests/integration\_tests.bats76-395](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L76-L395)

### Liquid Staking Test Flow

**Sources:** [dockernet/tests/integration\_tests.bats76-395](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L76-L395)

---

## Writing New Integration Tests

### Best Practices

1. **Sequential Dependencies**: Add new tests at the end of the sequence, ensuring they can build on existing state
2. **Wait for Completion**: Use `WAIT_FOR_BALANCE_CHANGE`, `WAIT_FOR_STRING`, or `WAIT_FOR_BLOCK` instead of fixed sleep times
3. **Epoch Awareness**: Use `AVOID_EPOCH_BOUNDARY` when tests require operations within the same epoch
4. **Balance Verification Pattern**: Always check balances before and after, asserting the difference
5. **Chain Agnostic**: Use variables like `$CHAIN_NAME`, `$HOST_DENOM` instead of hardcoding chain names
6. **Error Cases**: Test failure paths (e.g., autopilot with invalid receiver address in test 9)

### Test Template

### Chain-Specific Conditional Logic

For tests that only apply to specific chains (e.g., LSM features only on GAIA):

**Sources:** [dockernet/tests/integration\_tests.bats172-228](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L172-L228)

---

## Adding Tests for New Host Zones

When adding a new host zone, the integration tests automatically run against it if configured in `HOST_CHAINS`. The test suite is designed to be chain-agnostic using environment variables.

### Configuration Steps

1. **Add chain to HOST\_CHAINS** in [dockernet/config.sh36-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L36-L39):
2. **Set transfer channel number** in [dockernet/tests/run\_all\_tests.sh9-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L9-L11):

   - First host chain: `TRANSFER_CHANNEL_NUMBER=0`
   - Second host chain: `TRANSFER_CHANNEL_NUMBER=1`
   - Third host chain: `TRANSFER_CHANNEL_NUMBER=2`
   - etc.
3. **Configure chain-specific parameters** in `dockernet/config.sh`:

   - Chain ID, denom, binary path
   - IBC denom variables (generate using test helper)
   - Relayer account and mnemonic
4. **Run tests**:

### Chain-Specific Test Variations

Some tests may require chain-specific adjustments:

| Feature | Applicable Chains | Test Numbers |
| --- | --- | --- |
| LSM liquid staking | GAIA only | Tests 5-6 |
| Standard liquid staking | All chains | Tests 1-4, 7-12 |
| Autopilot features | All chains | Tests 7-9 |

The test suite uses conditional logic to skip incompatible tests (e.g., LSM tests skip for non-GAIA chains).

**Sources:** [dockernet/README.md1-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L1-L176) [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11)

---

## Running Specific Test Subsets

### Single Chain Testing

To test against a specific host chain during development:

### Single Test Execution

BATS supports running specific tests by line number or pattern:

### Debugging Failed Tests

1. **Check DockerNet logs**: `dockernet/logs/stride.log`, `dockernet/logs/gaia.log`
2. **Inspect test output**: BATS shows which assertion failed
3. **Query chain state**: Use `$STRIDE_MAIN_CMD` or `$HOST_MAIN_CMD` to inspect state
4. **Run single test**: Isolate the failing test using `--filter`

**Sources:** [README.md63-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L63-L77) [dockernet/tests/integration\_tests.bats1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L10)

---

## Helper Function Reference

### State Query Functions

### Critical Configuration Variables

Variables set in `setup_file()` used throughout tests:

| Variable | Description | Example Value |
| --- | --- | --- |
| `HOST_CHAIN_ID` | Host chain identifier | `GAIA` |
| `HOST_DENOM` | Native token denom | `uatom` |
| `HOST_IBC_DENOM` | IBC hash denom on Stride | `ibc/27394FB...` |
| `HOST_MAIN_CMD` | CLI command for host chain | `gaiad --home dockernet/state/gaia1` |
| `HOST_VAL_ADDRESS` | Validator address on host | `cosmos1abc...` |
| `HOST_RECEIVER_ADDRESS` | Test receiver address | `cosmos1g6q...` |
| `STRIDE_TRANSFER_CHANNEL` | Transfer channel to host | `channel-0` |
| `HOST_TRANSFER_CHANNEL` | Transfer channel from host | `channel-0` |
| `TRANSFER_AMOUNT` | Standard transfer amount | `50000000` |
| `STAKE_AMOUNT` | Standard stake amount | `10000000` |
| `REDEEM_AMOUNT` | Standard redeem amount | `10000` |

**Sources:** [dockernet/tests/integration\_tests.bats18-60](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L18-L60) [dockernet/config.sh386-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L386-L634)

---

## Integration Test Dependencies

### External Dependencies

### File Dependencies

| Test Component | Dependencies | Purpose |
| --- | --- | --- |
| `integration_tests.bats` | `bats-core`, `bats-assert`, `bats-support` | Test execution and assertions |
| `run_all_tests.sh` | `config.sh`, `integration_tests.bats` | Test orchestration |
| Test helper functions | `config.sh` | Chain queries and state inspection |
| Balance queries | Running DockerNet | RPC queries to chains |
| Wait functions | `dockernet/logs/*.log` | Tail log files for events |

**Sources:** [dockernet/tests/integration\_tests.bats1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L10) [dockernet/tests/run\_all\_tests.sh1-11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh#L1-L11) [dockernet/config.sh1-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L634)
