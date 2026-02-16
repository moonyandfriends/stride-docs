# Testing Upgrades

Relevant source files

- [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
- [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml)
- [CHANGELOG.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md)
- [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)
- [app/upgrades/v24/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go)
- [app/upgrades/v24/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go)
- [app/upgrades/v25/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go)
- [app/upgrades/v25/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go)
- [app/upgrades/v25/validators.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go)
- [app/upgrades/v26/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go)
- [app/upgrades/v5/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go)
- [app/upgrades/v6/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v6/upgrades.go)
- [dockernet/upgrades/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md)
- [dockernet/upgrades/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh)
- [integration-tests/network/scripts/propose\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/propose_upgrade.sh)
- [integration-tests/network/scripts/upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/upgrade.sh)
- [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh)
- [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)
- [testutil/localstride/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md)
- [testutil/localstride/localnet/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/scripts/start.sh)
- [testutil/localstride/state-export/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml)
- [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py)
- [testutil/localstride/state-export/scripts/setup\_node.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh)
- [testutil/localstride/state-export/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh)
- [testutil/localstride/state-export/scripts/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh)
- [testutil/localstride/state-export/scripts/testnetify.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py)
- [testutil/localstride/state-export/scripts/update\_peers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh)

## Purpose and Scope

This document describes the complete workflow for testing blockchain upgrades before deploying them to mainnet. It covers the testing infrastructure, processes, and validation techniques used to ensure upgrades execute successfully and produce the expected state changes.

For information about the upgrade system architecture, see [Upgrade System](/7-1-upgrade-system). For guidance on writing upgrade handlers, see [Writing Upgrade Handlers](/7-2-writing-upgrade-handlers). For version management automation, see [Version Management](/7-4-version-management).

## Overview of Testing Environments

Stride provides two primary environments for testing upgrades:

| Environment | Use Case | State Source | Chains Involved |
| --- | --- | --- | --- |
| **LocalStride State-Export** | Production-like upgrade testing | Mainnet state export | Stride only |
| **DockerNet** | Multi-chain integration testing | Clean genesis | Stride + 6 host chains |

LocalStride State-Export is the primary method for validating upgrades because it tests against real mainnet state, catching edge cases that may not exist in synthetic test data. DockerNet is used for testing cross-chain functionality and integration tests.

**Sources:** [testutil/localstride/README.md1-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L320) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

## LocalStride State-Export Testing

### Architecture

LocalStride State-Export creates a testnet by forking mainnet state and modifying it to run locally with a single validator controlled by the developer.

**Sources:** [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387)

### Prerequisites

Before testing an upgrade with state-export, ensure you have:

1. **Mainnet state export**: A JSON export from a mainnet node at the current version
2. **Mainnet binary**: The binary version currently running on mainnet
3. **Upgrade binary**: The new binary with upgrade handler code
4. **Docker and docker-compose**: For running LocalStride containers

The state export process is memory-intensive and should be run on a machine with at least 15GB of RAM allocated to Docker.

**Sources:** [testutil/localstride/README.md77-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L77-L81)

### Step 1: Create Mainnet State Export

State exports must be created from a node running the mainnet version:

This creates `state_export.json` containing the complete blockchain state at the current block height.

**Sources:** [testutil/localstride/README.md180-217](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L180-L217) [testutil/localstride/state-export/scripts/setup\_node.sh1-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh#L1-L21)

### Step 2: Initialize LocalStride State-Export

Copy the state export to the repository and build the Docker environment:

The `localnet-state-export-init` target performs:

- Builds Docker image with mainnet binary
- Removes existing `~/.stride1/` and `~/.stride2/` directories
- Prepares clean environment for state-export

**Sources:** [Makefile231-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L234) [testutil/localstride/README.md220-237](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L220-L237)

### Step 3: Start and Peer Nodes

Start the LocalStride nodes and configure peering:

On first start, the `start.sh` script detects that no config exists and runs the initialization sequence:

1. Installs Python prerequisites
2. Initializes node with `strided init`
3. Adds validator key from mnemonic
4. Runs `testnetify.py` to transform genesis
5. Edits config files
6. Writes node ID for later peering

**Sources:** [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh#L1-L28)

### Testnetify Transformations

The `testnetify.py` script performs critical transformations to make mainnet state runnable as a testnet:

| Transformation | Purpose | Details |
| --- | --- | --- |
| **Chain ID** | Distinguish from mainnet | Changes to `localstride` |
| **Validator Replacement** | Single local validator | Replaces "Mendel" validator with your validator |
| **Account Replacement** | Control validator account | Replaces account associated with validator |
| **Voting Period** | Faster governance | Changes to 180s from mainnet default |
| **Epoch Durations** | Faster testing | day: 86400s, stride\_epoch: 21600s |
| **Token Balances** | Ensure validator power | Adds `TOKEN_INCREASE` (1e15) tokens |
| **Bonded Pool Balance** | Maintain consistency | Recalculates from validator states |
| **IBC Pruning** | Optional cleanup | Removes IBC channels/clients if specified |

The script uses a recursive `replace()` function to find and replace values throughout the genesis JSON, including validator addresses, consensus addresses, and public keys.

**Sources:** [testutil/localstride/state-export/scripts/testnetify.py23-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L23-L387)

### Step 4: Take Pre-Upgrade State Export

Before submitting the upgrade, export the state for later comparison:

This creates a baseline for validating that the upgrade produces expected state changes. Take this export close to the upgrade height and avoid epoch boundaries (every hour on mainnet) to minimize unrelated state changes.

**Sources:** [testutil/localstride/README.md263-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L263-L267)

### Step 5: Submit Upgrade Proposal

Start the network in detached mode and submit the upgrade proposal:

The `submit_upgrade.sh` script performs the complete governance flow:

**Sources:** [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69) [Makefile249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L249-L249)

### Step 6: Execute Upgrade

Monitor the node logs and wait for the upgrade height:

At the upgrade height, the node will halt with a message like:

```
UPGRADE "v25" NEEDED at height: 12345
```

**Sources:** [testutil/localstride/README.md288-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L288-L294)

### Step 7: Restart with New Binary

Switch to the upgrade branch and rebuild with the new binary:

The new binary will:

1. Detect the upgrade height
2. Execute the upgrade handler code
3. Run module migrations
4. Resume block production

Watch the logs to confirm successful upgrade execution and continued block production.

**Sources:** [testutil/localstride/README.md297-308](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L297-L308) [Makefile233-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L233-L234)

### Step 8: Take Post-Upgrade State Export

After the upgrade completes and blocks are being produced:

**Sources:** [testutil/localstride/README.md310-313](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L310-L313)

## State Comparison and Validation

### Using compare\_before\_after\_state.py

The state comparison script validates that only expected portions of state changed during the upgrade:

The script categorizes differences as:

- **Expected diffs**: Changes that occur naturally (governance, epochs, staking)
- **Unexpected diffs**: Changes that require investigation

**Sources:** [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108)

### Validation Process

### Example Validation Workflow

For each unexpected diff:

1. **Identify the module**: Determine which module's state changed
2. **Check upgrade handler**: Review upgrade handler code for intentional changes
3. **Examine migration functions**: Check if module migrations caused the change
4. **Determine if expected**: Decide if change is acceptable
5. **Document**: If expected, add to `EXPECTED_DIFFS` with comment

Example from v25 upgrade test:

**Sources:** [app/upgrades/v25/upgrades\_test.go66-122](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L66-L122) [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py36-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L36-L94)

## DockerNet Upgrade Testing

### DockerNet Upgrade Architecture

DockerNet provides a multi-chain environment for testing upgrades with IBC connectivity:

### DockerNet Upgrade Commands

The Makefile provides targets for each phase of DockerNet upgrade testing:

**Sources:** [Makefile142-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L142-L156) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

### Cosmovisor Configuration

When `UPGRADE_NAME` is specified during `start-docker`, the startup script creates a Cosmovisor directory structure:

```
~/.stride/
└── cosmovisor/
    ├── genesis/
    │   └── bin/
    │       └── strided (old version)
    └── upgrades/
        └── v{N}/
            └── bin/
                └── strided (new version)
```

Cosmovisor monitors for upgrade heights and automatically swaps binaries when the upgrade occurs.

**Sources:** [dockernet/upgrades/README.md19-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L19-L23)

### Upgrade Proposal Submission

The `submit_upgrade.sh` script submits a software upgrade proposal:

**Sources:** [dockernet/upgrades/submit\_upgrade.sh1-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh#L1-L55)

## Integration Testing Workflow

### Pre and Post-Upgrade Test Execution

Integration tests validate that upgrade handlers don't break existing functionality:

### Integration Test Structure

Integration tests are written in BATS (Bash Automated Testing System) and TypeScript. The DockerNet upgrade workflow uses them to validate functionality:

**Sources:** [Makefile151-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L151-L156) [dockernet/upgrades/README.md33-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L33-L57)

## Upgrade Testing Best Practices

### Pre-Testing Checklist

Before beginning upgrade testing:

| Task | Description | Why |
| --- | --- | --- |
| **Review upgrade handler** | Understand all state changes | Helps anticipate state diffs |
| **Check migration functions** | Review module migrations | Identifies consensus version changes |
| **Document expected changes** | List intentional state modifications | Facilitates validation |
| **Verify old binary builds** | Ensure old version compiles | Required for Cosmovisor setup |
| **Test with recent state** | Use fresh state export | Catches recent edge cases |

### Testing Sequence

The recommended testing sequence ensures thorough validation:

1. **Unit tests**: Run upgrade handler unit tests
2. **LocalStride test**: Test with mainnet state export
3. **State comparison**: Validate state diffs
4. **DockerNet test**: Test with multi-chain environment
5. **Integration tests**: Verify feature functionality
6. **Final validation**: Review all test results

### Common Issues and Solutions

| Issue | Symptom | Solution |
| --- | --- | --- |
| **Genesis mismatch** | Node fails to start after testnetify | Verify validator power calculations in testnetify.py |
| **Out of memory** | Docker crash during state export | Increase Docker memory allocation to 15GB+ |
| **Peer connection fails** | Nodes don't sync | Run `make localnet-state-export-peer` after first start |
| **Unexpected state diffs** | Comparison shows unintended changes | Review migration functions and upgrade handler |
| **Cosmovisor not upgrading** | Node doesn't restart at upgrade height | Check upgrade name matches exactly |

### State Comparison Tips

When validating state differences:

1. **Start broad**: Look for modules with unexpected changes
2. **Drill down**: Examine specific records that changed
3. **Check timestamps**: Many diffs are due to epoch progression
4. **Validate math**: Ensure balance changes are correct
5. **Document decisions**: Add comments for each expected diff

Example validation from v25 upgrade:

**Sources:** [app/upgrades/v25/upgrades\_test.go141-185](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L141-L185) [app/upgrades/v24/upgrades\_test.go269-313](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L269-L313)

### Resource Requirements

Testing environments have different resource requirements:

| Environment | RAM | Disk | CPU | Network |
| --- | --- | --- | --- | --- |
| **LocalStride (clean)** | 2GB | 10GB | 2 cores | Optional |
| **LocalStride (state-export)** | 15GB+ | 50GB | 4 cores | Optional |
| **DockerNet** | 8GB | 30GB | 4 cores | Optional |
| **Mainnet state export node** | 32GB | 200GB | 8 cores | Required |

The mainnet state export is the most resource-intensive operation and should be performed on a dedicated machine like `biggie-smalls`.

**Sources:** [testutil/localstride/README.md77-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L77-L81)
