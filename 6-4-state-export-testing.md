# State-Export Testing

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

State-export testing is a methodology for testing blockchain upgrades using real mainnet state data. This document covers the infrastructure, processes, and workflows for exporting mainnet state, transforming it into a local testnet, executing upgrades, and validating results. This approach ensures that upgrade handlers work correctly with actual production data before deployment.

For information about testing upgrades in DockerNet's multi-chain environment, see [DockerNet Integration Tests](/6-3-dockernet-integration-tests). For general testing infrastructure, see [Testing Infrastructure](/6-2-testing-infrastructure). For the upgrade system architecture, see [Upgrade System](/7-1-upgrade-system).

---

## Overview

State-export testing creates a local testnet that mirrors mainnet state at a specific block height. The process involves:

1. **State Export**: Taking a snapshot of mainnet blockchain state using `strided export`
2. **State Transformation**: Converting mainnet genesis into a testnet-compatible format using `testnetify.py`
3. **Local Execution**: Running validators with the transformed state
4. **Upgrade Testing**: Submitting and executing upgrade proposals
5. **State Validation**: Comparing state before and after upgrades to detect unintended changes

This methodology provides high-fidelity testing that cannot be achieved with synthetic test data, catching edge cases related to accumulated state, deprecated fields, and migration logic.

**Sources**: [testutil/localstride/README.md75-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L175) [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254)

---

## State-Export Testing Workflow

**Sources**: [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85)

---

## File Structure and Components

### Directory Layout

```
testutil/localstride/state-export/
├── docker-compose.yml              # Container orchestration
├── scripts/
│   ├── start.sh                   # Node initialization and startup
│   ├── testnetify.py              # State transformation logic
│   ├── submit_upgrade.sh          # Upgrade proposal submission
│   ├── update_peers.sh            # Node peering configuration
│   └── compare_before_after_state.py  # State diff validation
└── state_export.json              # Input: mainnet state export
```

### Key Components

| Component | File | Purpose |
| --- | --- | --- |
| Docker Compose | [docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docker-compose.yml#L1-L39) | Defines two stride validators (stride1, stride2) with persistent volumes |
| Start Script | [start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L1-L85) | Initializes node, runs testnetify, configures settings, starts validator |
| Testnetify | [testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testnetify.py#L1-L387) | Transforms mainnet state to testnet format with validator/account replacement |
| Upgrade Script | [submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L1-L69) | Submits software upgrade proposal and votes |
| Peer Script | [update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/update_peers.sh#L1-L28) | Configures persistent peers between stride1 and stride2 |
| Comparison Script | [compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/compare_before_after_state.py#L1-L108) | Recursively diffs state exports to identify changes |

**Sources**: [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387)

---

## The Testnetify Transformation Process

### Core Transformation Logic

The `testnetify.py` script performs critical state transformations to make mainnet state runnable as a testnet:

### Key Transformations

The testnetify script implements the following transformations:

**1. Validator Replacement**

The script replaces the mainnet validator "Mendel" with a local test validator, updating all references throughout the state:

- Hex address replacement in all state modules
- Consensus address and pubkey updates in `consensus.validators` and `app_state.staking.validators`
- Voting power increase by `POWER_INCREASE = 1000000000` to ensure majority control
- Delegator shares and tokens increase by `TOKEN_INCREASE = 1000000000000000`

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py56-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L56-L71) [testutil/localstride/state-export/scripts/testnetify.py213-276](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L213-L276)

**2. Account Replacement**

Replaces the associated mainnet account with the test validator account:

- Address and pubkey replacement throughout all modules
- Balance increase by `TOKEN_INCREASE` to ensure sufficient funds for testing
- Delegation shares update to match increased validator tokens

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py73-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L73-L77) [testutil/localstride/state-export/scripts/testnetify.py281-289](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L281-L289)

**3. Token Pool Balancing**

Recalculates bonded and not-bonded token pools to maintain supply invariants:

- Sums all bonded validator tokens for `bonded_tokens_pool` balance
- Sums unbonding/unbonded validators plus unbonding delegations for `not_bonded_tokens_pool`
- Adjusts total supply to account for test account increase plus pool adjustments

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py291-357](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L291-L357)

**4. Governance Parameters**

Reduces voting period for faster testing:

- `voting_period`: Default (typically 3-14 days) → `180s` (3 minutes)

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py154-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L154-L160)

**5. Epoch Duration Configuration**

Maintains mainnet-like epoch durations:

- `day` epoch: `86400s` (24 hours)
- `stride_epoch`: `21600s` (6 hours)
- Resets `current_epoch_start_time` to current timestamp

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py163-174](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L163-L174) [testutil/localstride/state-export/scripts/testnetify.py29-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L29-L33)

**6. ICS Consumer Configuration**

Sets up Interchain Security consumer chain parameters:

- Copies consensus validators to `app_state.ccvconsumer.provider.initial_val_set`
- Sets `provider_fee_pool_addr_str` to test account
- Enables consumer chain with `enabled: true`

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py358-376](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L358-L376)

---

## Make Targets and Commands

The Makefile provides convenient targets for state-export testing:

| Make Target | Script/Action | Purpose |
| --- | --- | --- |
| `localnet-state-export-init` | Calls `localnet-state-export-clean` and `localnet-state-export-build` | One-command initialization |
| `localnet-state-export-build` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) build` | Builds stride docker image with current code |
| `localnet-state-export-start` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) up` | Starts nodes in foreground (first run initializes) |
| `localnet-state-export-startd` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) up -d` | Starts nodes in detached mode |
| `localnet-state-export-peer` | `bash $(LOCALSTRIDE_HOME)/state-export/scripts/update_peers.sh` | Configures persistent peers between nodes |
| `localnet-state-export-perms` | `sudo chmod -R 777 $(HOME)/.stride1/` | Fixes file permissions for host access |
| `localnet-state-export-upgrade` | `bash $(LOCALSTRIDE_HOME)/state-export/scripts/submit_upgrade.sh` | Submits upgrade proposal (requires `upgrade_name=vX`) |
| `localnet-state-export-stop` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) down` | Stops containers, preserves state |
| `localnet-state-export-clean` | `localnet-clean` | Removes `~/.stride1/` and `~/.stride2/` directories |

### Usage Patterns

**Sources**: [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) [testutil/localstride/README.md262-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L262-L320)

---

## Docker Compose Configuration

The state-export environment runs two stride validator nodes:

Both containers:

- Share the same image built from repository root
- Mount startup script, testnetify script, and state export
- Have persistent volumes mapped to host directories
- Run `sudo /bin/bash /home/stride/start.sh` on startup

**Sources**: [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

---

## Node Initialization Process

### Start Script Logic

The `start.sh` script determines whether to initialize or start the node:

### Key Variables

The script uses a hardcoded mnemonic for the test validator:

```
MNEMONIC="deer gaze swear marine one perfect hero twice turkey symbol mushroom hub
          escape accident prevent rifle horse arena secret endless panel equal rely payment"
CHAIN_ID="localstride"
MONIKER="val"
```

This ensures deterministic addresses across runs:

- Validator operator: `stridevaloper1wal8dgs7whmykpdaz0chan2f54ynythkp6upwa`
- Account address: `stride1wal8dgs7whmykpdaz0chan2f54ynythkz0cazc`

**Sources**: [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/start.sh8-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L8-L10)

---

## Testing Upgrades with State Exports

### Upgrade Testing Workflow

### Upgrade Submission Script

The `submit_upgrade.sh` script automates proposal submission:

1. **Determine Current Height**: `current_height=$($STRIDE_MAIN_CMD status | jq -r '.SyncInfo.latest_block_height')`
2. **Calculate Upgrade Height**: `upgrade_height=$((current + 75))` (75 blocks from current)
3. **Submit Proposal**:
4. **Query Proposal ID**: Parse from `strided q gov proposals`
5. **Deposit**: `strided tx gov deposit $proposal_id 20000000001ustrd --from val -y`
6. **Vote**: `strided tx gov vote $proposal_id yes --from val -y`
7. **Poll Status**: Loop until status changes from `PROPOSAL_STATUS_VOTING_PERIOD` to `PROPOSAL_STATUS_PASSED`

**Sources**: [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69)

### Upgrade Handler Testing Pattern

Upgrade tests follow a consistent pattern demonstrated in upgrade handler test files:

Each setup function:

1. Creates initial state (host zones, records, balances)
2. Returns a callback function that validates expected changes
3. Stores callback for execution after upgrade

**Sources**: [app/upgrades/v25/upgrades\_test.go47-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L47-L64) [app/upgrades/v24/upgrades\_test.go34-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L34-L91)

---

## State Comparison and Validation

### Comparison Script Architecture

The `compare_before_after_state.py` script recursively compares two state export JSON files:

### Expected Differences

The script defines a whitelist of expected state changes:

Any path not in this list that differs between exports requires manual investigation.

**Sources**: [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py14-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L14-L33) [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py36-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L36-L50)

### Running State Comparison

**Sources**: [testutil/localstride/README.md263-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L263-L320)

---

## Internal Workflow for Stride Labs

The following workflow is specific to the Stride Labs team with access to internal GCP infrastructure:

### Infrastructure Requirements

- **Biggie Smalls Node**: GCP instance with high memory (15GB+ required) for state export
- **SSH Access**: User `stride` on the biggie-smalls instance
- **Mainnet Sync**: Node must be fully synced to mainnet head

### Complete Testing Procedure

**Phase 1: State Export on GCP**

**Phase 2: Local Setup**

**Phase 3: Upgrade Testing**

**Phase 4: State Validation**

### Critical Timing Considerations

⚠️ **Avoid Epoch Boundaries**: Do not take the "before" state export near an epoch boundary. Epoch-driven operations (delegation, rewards claiming, unbonding) cause numerous expected state changes that complicate diff analysis.

Epoch timings on state-export testnet (from testnetify.py):

- Day epoch: 86400s (24 hours)
- Stride epoch: 21600s (6 hours)

Check current epoch status before export:

**Sources**: [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/testnetify.py29-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L29-L33)

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
| --- | --- | --- |
| Node won't start after testnetify | Genesis validation failure | Check testnetify output for errors; verify validator pubkey format |
| Blocks not producing | Nodes not peered | Run `make localnet-state-export-peer` and restart |
| Out of memory error | State export too large for Docker | Increase Docker memory allocation to 15GB+ in Docker Desktop |
| Permission denied on state export | File owned by container user | Run `make localnet-state-export-perms` before export |
| Upgrade height passed without upgrade | Wrong binary running | Verify cosmovisor not active; node should halt naturally |
| State diff shows IBC channel differences | IBC state evolved during test | Expected; channels acknowledge packets over time |

### Debug Commands

**Sources**: [testutil/localstride/README.md170-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L170-L175) [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

---

## Relationship to Other Testing Systems

State-export testing complements other testing methodologies:

### Comparison Matrix

| Aspect | State-Export Testing | DockerNet Testing | Unit/Integration Tests |
| --- | --- | --- | --- |
| **State Data** | Real mainnet state | Synthetic test data | Minimal mock data |
| **Upgrade Testing** | Full upgrade handlers | Can test upgrades | Tests individual migrations |
| **Execution Speed** | Slow (minutes to initialize) | Medium (seconds to start) | Fast (milliseconds) |
| **Cross-chain** | Single chain | Multi-chain environment | Single module |
| **Use Case** | Pre-deployment upgrade validation | IBC/ICA workflows | Logic verification |
| **Determinism** | High (same state each run) | High (fresh genesis) | High (controlled inputs) |

### When to Use Each

- **State-Export**: Testing upgrades before mainnet deployment; validating migrations work with real accumulated state
- **DockerNet**: Testing IBC transfers, liquid staking flows, ICA callbacks across multiple chains (see [DockerNet Integration Tests](/6-3-dockernet-integration-tests))
- **Unit Tests**: Testing individual functions, edge cases, error handling in isolation

**Sources**: [testutil/localstride/README.md75-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L175) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

---

## Related Files and Commands

### Key File Paths

| Path | Purpose |
| --- | --- |
| [testutil/localstride/state-export/](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/) | State-export testing infrastructure |
| [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387) | State transformation script |
| [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108) | State diff validation |
| [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) | Example upgrade handler (v25) |
| [app/upgrades/v25/upgrades\_test.go1-231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L1-L231) | Example upgrade tests |
| [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) | Make targets for state-export operations |

### Upgrade Handler Examples

Recent upgrades demonstrating different migration patterns:

- **v25**: Staketia migration, validator addition, community pool transfer, redemption rate bounds updates ([app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89))
- **v24**: Host zone migration, deposit record migration, epoch unbonding record migration ([app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51))
- **v5**: Store migrations for multiple modules, query cleanup ([app/upgrades/v5/upgrades.go44-111](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L44-L111))

**Sources**: [CHANGELOG.md45-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L45-L183) [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157)
