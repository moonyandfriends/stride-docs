# Running LocalStride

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

This document describes how to run **LocalStride**, a containerized Stride testnet designed for rapid local development and upgrade testing. LocalStride provides a simplified environment for testing Stride changes without the complexity of multi-chain integration.

For multi-chain integration testing with host zones and relayers, see [Running DockerNet](/2-3-running-dockernet). For building the Stride binary, see [Building and Installing](/2-1-building-and-installing).

LocalStride operates in two distinct modes:

1. **Clean LocalNet** - Fresh genesis with pre-configured accounts for basic development
2. **State-Export LocalNet** - Mainnet state fork for realistic upgrade and migration testing

---

## Overview

LocalStride is implemented as a Docker Compose-based local testnet that runs 1-2 Stride validator nodes. Unlike DockerNet, which orchestrates multiple chains (Stride, Gaia, Osmosis, etc.) with relayers, LocalStride focuses solely on running Stride nodes in isolation.

**Sources:** [Makefile162-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L162-L298) [testutil/localstride/README.md1-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L320) [README.md17-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L17-L176)

---

## Clean LocalNet Mode

### Purpose

Clean LocalNet mode initializes a fresh Stride chain with pre-configured validator and test accounts. This mode is ideal for:

- Rapid iteration on module logic
- Testing transaction flows
- Debugging state transitions
- Basic CLI command testing

### Starting Clean LocalNet

**Step 1: Initialize the environment**

This command performs two operations:

1. Builds the `stridezone:localstride` Docker image from current code ([Makefile214-220](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L214-L220))
2. Removes existing state directories: `$HOME/.stride1/` and `$HOME/.stride2/` ([Makefile216-217](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L216-L217))

**Step 2: Start the network**

Or, to run in detached mode:

These targets execute `docker compose up` on [testutil/localstride/localnet/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/docker-compose.yml) which starts two Stride validator nodes.

**Step 3 (Optional): Import pre-configured keys**

This sources and executes [testutil/localstride/localnet/add\_keys.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/add_keys.sh) to import 11 accounts (1 validator + 10 test accounts) into your local keyring (`--keyring-backend test`).

**Sources:** [Makefile210-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L210-L229) [testutil/localstride/README.md5-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L5-L56)

### Pre-Configured Accounts

Clean LocalNet provides the following accounts with pre-funded balances:

| Account Name | Address | Purpose |
| --- | --- | --- |
| `val` | `stride1wal8dgs7whmykpdaz0chan2f54ynythkz0cazc` | Primary validator account |
| `ls-test1` through `ls-test10` | Various `stride1...` addresses | Test accounts for transactions |

All accounts are accessible with `--keyring-backend test` and have initial STRD balances.

**Sources:** [testutil/localstride/README.md57-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L57-L73)

### Common Operations

**Query node status:**

**Send a transaction:**

**Query account balance:**

### Stopping and Cleaning

**Pause the chain (preserves state):**

**Clean up completely (removes state and containers):**

**Sources:** [Makefile222-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L222-L229) [testutil/localstride/README.md45-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L45-L55)

---

## State-Export Mode

### Purpose

State-Export mode transforms a mainnet state snapshot into a local testnet. This mode is essential for:

- Testing blockchain upgrades with realistic state
- Validating state migrations before mainnet deployment
- Debugging issues that only manifest with production data
- Verifying upgrade handlers execute correctly

### Architecture: State Export Transformation

**Sources:** [testutil/localstride/state-export/scripts/testnetify.py1-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L438) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85)

### Creating or Obtaining State Export

**Option 1: Download from running mainnet node**

If you have access to a synced mainnet node:

This command can take 10-30 minutes depending on chain size.

**Option 2: Internal Stride Labs process**

For Stride Labs team members, use the `biggie-smalls` GCP instance:

1. SSH into the instance
2. Build mainnet binary: `git checkout {mainnet-version} && make install`
3. Run setup script: `bash setup_node.sh` (downloads snapshots)
4. Start node and wait for sync: `strided start`
5. Stop node and export: `strided export > state_export.json`

**Sources:** [testutil/localstride/README.md82-216](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L82-L216)

### File Structure: State-Export Mode

**Sources:** [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39) [testutil/localstride/state-export/scripts/](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/)

### Building and Starting State-Export LocalNet

**Step 1: Place state export file**

Copy your mainnet state export to the expected location:

**Step 2: Build the Docker image**

This performs:

1. Builds `stridezone:localstride` image ([Makefile231-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L234))
2. Removes `~/.stride1/` and `~/.stride2/` directories ([Makefile254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L254-L254))

**Step 3: Initial startup (genesis transformation)**

On first run, each container executes [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) which:

1. Installs prerequisites: `python3`, `py3-pip` ([start.sh13-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L13-L17))
2. Initializes Stride: `strided init` ([start.sh47](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L47-L47))
3. Creates validator account from mnemonic ([start.sh49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L49-L49))
4. Runs `testnetify.py` to transform `state_export.json` → `genesis.json` ([start.sh61-70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L61-L70))
5. Edits configuration files ([start.sh19-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L19-L35))
6. Does NOT start the node yet (requires peering first)

**Step 4: Peer the nodes**

Stop the containers and run the peering script:

The [testutil/localstride/state-export/scripts/update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh#L1-L28) script:

- Reads node IDs from `~/.stride1/node_id.txt` and `~/.stride2/node_id.txt` ([update\_peers.sh18-19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/update_peers.sh#L18-L19))
- Updates `persistent_peers` in each node's `config.toml` ([update\_peers.sh27-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/update_peers.sh#L27-L28))

**Step 5: Final startup**

Now [start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh) detects existing configuration and executes `strided start` ([start.sh78-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L78-L83)).

**Note:** Initial block production may take 20-30 minutes as the chain processes the genesis state.

**Sources:** [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) [testutil/localstride/README.md94-174](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L94-L174) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh#L1-L28)

### Genesis Transformation Details

The [testutil/localstride/state-export/scripts/testnetify.py1-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L438) script performs the following transformations:

**Key transformation functions:**

- `replace()` - Recursive dictionary value replacement ([testnetify.py36-53](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testnetify.py#L36-L53))
- `replace_validator()` - Updates validator consensus pubkey, hex address, operator address ([testnetify.py56-70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testnetify.py#L56-L70))
- `replace_account()` - Updates account addresses and pubkeys ([testnetify.py73-76](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testnetify.py#L73-L76))

**Configuration changes:**

| Parameter | Mainnet Value | Testnet Value | Purpose |
| --- | --- | --- | --- |
| `chain_id` | `stride-1` | `localstride` | Distinguish from mainnet |
| `voting_period` | 3-14 days | `180s` | Fast governance testing |
| `day` epoch duration | `86400s` | `86400s` | Kept same for compatibility |
| `stride_epoch` duration | `21600s` | `21600s` | Kept same for compatibility |
| Validator power | Distributed | Single validator majority | Enable testing control |
| Account balance | Existing | +1000000000000000 ustrd | Ensure sufficient funds |

**Sources:** [testutil/localstride/state-export/scripts/testnetify.py1-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L438)

### Testing Upgrades

State-Export mode's primary use case is validating blockchain upgrades. The workflow involves taking state snapshots before and after the upgrade, then comparing them.

**Step-by-step upgrade testing process:**

**1. Capture pre-upgrade state**

**2. Start network in detached mode**

**3. Submit and vote on upgrade proposal**

This executes [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69) which:

- Calculates upgrade height as `current_height + 75` ([submit\_upgrade.sh22](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L22-L22))
- Submits `software-upgrade` proposal ([submit\_upgrade.sh25-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L25-L27))
- Deposits additional tokens ([submit\_upgrade.sh38](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L38-L38))
- Votes yes from validator ([submit\_upgrade.sh46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L46-L46))
- Polls proposal status until passed ([submit\_upgrade.sh53-68](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L53-L68))

**4. Wait for upgrade height and node crash**

Monitor logs:

When the upgrade height is reached, the node will halt.

**5. Rebuild with new version**

**6. Restart with upgraded binary**

The upgrade handler registered in [app/upgrades/v26/upgrades.go25-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go#L25-L51) (or whichever version) will execute automatically.

**7. Capture post-upgrade state**

**8. Compare state exports**

Edit [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py10-12](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L10-L12) to set paths:

Run the comparison:

The script uses recursive diffing ([compare\_before\_after\_state.py56-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/compare_before_after_state.py#L56-L94)) to identify state changes, categorizing them as:

- **Expected diffs** - Listed in `EXPECTED_DIFFS` ([compare\_before\_after\_state.py14-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/compare_before_after_state.py#L14-L33)): epochs, governance, balances, etc.
- **Unexpected diffs** - Require manual investigation to ensure correctness

**Sources:** [Makefile242-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L242-L249) [testutil/localstride/README.md176-319](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L319) [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69) [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108)

### Resource Requirements

State-Export mode is memory-intensive due to processing mainnet state:

| Resource | Minimum | Recommended |
| --- | --- | --- |
| Docker Memory | 8GB | 15GB+ |
| Disk Space | 5GB | 10GB+ |
| CPU | 2 cores | 4+ cores |

Configure Docker Desktop memory limits in settings before starting State-Export mode.

**Sources:** [testutil/localstride/README.md75-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L81)

### Stopping and Cleaning

**Pause the chain (preserves state):**

**Clean up completely:**

This removes both `~/.stride1/` and `~/.stride2/` directories.

**Sources:** [Makefile251-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L251-L254)

---

## Make Targets Reference

| Target | Mode | Purpose |
| --- | --- | --- |
| `make localnet-init` | Clean | Build image and remove state |
| `make localnet-start` | Clean | Start network (foreground) |
| `make localnet-startd` | Clean | Start network (detached) |
| `make localnet-stop` | Clean | Stop network |
| `make localnet-clean` | Clean | Remove state directories |
| `make localnet-keys` | Clean | Import pre-configured keys |
| `make localnet-state-export-init` | State-Export | Build image and remove state |
| `make localnet-state-export-build` | State-Export | Rebuild image (preserve state) |
| `make localnet-state-export-start` | State-Export | Start network (foreground) |
| `make localnet-state-export-startd` | State-Export | Start network (detached) |
| `make localnet-state-export-stop` | State-Export | Stop network |
| `make localnet-state-export-clean` | State-Export | Remove state directories |
| `make localnet-state-export-peer` | State-Export | Configure node peering |
| `make localnet-state-export-perms` | State-Export | Fix file permissions |
| `make localnet-state-export-upgrade` | State-Export | Submit upgrade proposal |

**Sources:** [Makefile208-298](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L208-L298)

---

## Troubleshooting

**Problem: State-Export nodes not producing blocks after startup**

**Solution:** This is normal on first startup. Genesis processing can take 20-30 minutes. Monitor logs for p2p activity and be patient.

**Problem: "Permission denied" errors when exporting state**

**Solution:** Run `make localnet-state-export-perms` to fix ownership of `~/.stride1/` and `~/.stride2/`.

**Problem: State-Export nodes never peer**

**Solution:** Ensure you ran `make localnet-state-export-stop && make localnet-state-export-peer` after the initial startup before restarting.

**Problem: Clean LocalNet accounts not found**

**Solution:** Run `make localnet-keys` to import the pre-configured accounts into your keyring.

**Sources:** [testutil/localstride/README.md1-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L320) [Makefile245-246](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L245-L246)
