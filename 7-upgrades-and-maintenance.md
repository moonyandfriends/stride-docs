# Upgrades and Maintenance

Relevant source files

- [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
- [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml)
- [CHANGELOG.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md)
- [app/ante\_handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go)
- [app/app.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go)
- [app/apptesting/test\_helpers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go)
- [app/test\_setup.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go)
- [app/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go)
- [app/upgrades/v12/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go)
- [app/upgrades/v14/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go)
- [app/upgrades/v24/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go)
- [app/upgrades/v24/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go)
- [app/upgrades/v25/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go)
- [app/upgrades/v25/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go)
- [app/upgrades/v25/validators.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go)
- [app/upgrades/v28/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go)
- [app/upgrades/v28/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go)
- [app/upgrades/v5/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go)
- [app/upgrades/v6/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v6/upgrades.go)
- [cmd/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/cmd/consumer.go)
- [dockernet/upgrades/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md)
- [dockernet/upgrades/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/localstride/localnet/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/scripts/start.sh)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

**Purpose**: This document provides a comprehensive overview of how blockchain upgrades are designed, tested, and deployed on the Stride chain. It covers the upgrade architecture, lifecycle management, testing infrastructure, and automation tools that enable safe, coordinated network upgrades.

**Scope**: This page focuses on the high-level upgrade system and processes. For implementation details, see:

- [Upgrade System](/7-1-upgrade-system) - Technical architecture and handlers
- [Writing Upgrade Handlers](/7-2-writing-upgrade-handlers) - Creating new upgrade logic
- [Testing Upgrades](/7-3-testing-upgrades) - Testing strategies and validation
- [Version Management](/7-4-version-management) - Automation workflows

---

## What Are Blockchain Upgrades?

Blockchain upgrades are coordinated network-wide updates that modify the chain's state machine logic, introduce new features, fix bugs, or migrate data structures. Unlike traditional software updates, blockchain upgrades require:

1. **Consensus**: All validators must upgrade at the same block height
2. **Determinism**: Identical inputs must produce identical outputs across all nodes
3. **Data Migration**: Existing on-chain state may need transformation
4. **Backwards Compatibility**: Historical state must remain valid

Stride uses the Cosmos SDK's upgrade module to coordinate these changes through on-chain governance proposals.

Sources: [CHANGELOG.md1-41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L41) [app/upgrades.go1-65](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L65)

---

## Upgrade Architecture

### Core Components

Sources: [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486) [app/app.go1-367](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1-L367)

### Handler Registration

The `setupUpgradeHandlers` function in [app/upgrades.go65-414](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L414) registers all upgrade handlers from v2 through v31:

Each upgrade version has its own subdirectory under `app/upgrades/` containing:

- `upgrades.go` - Handler logic and migrations
- `upgrades_test.go` - Unit tests for the upgrade
- Constants for upgrade name and parameters

Sources: [app/upgrades.go65-414](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L414)

---

## Store Migrations

Store migrations add, delete, or modify KV store keys during upgrades. The upgrade module's `StoreLoader` applies these changes before executing handler logic.

### Store Migration Types

Store upgrades are configured in [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485) using a switch statement based on the upgrade name:

| Upgrade | Store Changes |
| --- | --- |
| v3 | Added: `claimtypes.StoreKey` |
| v5 | Deleted: `authz.ModuleName` |
| v7 | Added: `ratelimittypes.StoreKey`, `autopilottypes.StoreKey` |
| v10 | Added: `crisistypes.StoreKey`, `consensustypes.StoreKey` |
| v12 | Added: `consumertypes.ModuleName` |
| v17 | Added: `packetforwardtypes.ModuleName` |
| v19 | Added: `wasmtypes.ModuleName`, `stakedymtypes.ModuleName` |
| v22 | Added: `ibchookstypes.StoreKey` |
| v26 | Added: `icqoracletypes.ModuleName`, `strdburnertypes.ModuleName`, `auctiontypes.ModuleName` |

Sources: [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485)

---

## Upgrade Handler Structure

Each upgrade handler follows a consistent pattern:

### Typical Handler Function

From [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100):

```
CreateUpgradeHandler(
    mm *module.Manager,
    configurator module.Configurator,
    // ... keeper dependencies
) upgradetypes.UpgradeHandler
    ↓
    return func(ctx, plan, vm) (module.VersionMap, error)
        ↓
        1. Log upgrade start
        2. Run mm.RunMigrations() - updates module versions
        3. Execute custom migrations:
           - InitializeConsumerId()
           - ApplyDistributionFix()
           - UpdateRedemptionRateBounds()
           - ClearStuckEvmosQuery()
           - SetMaxIcasBand()
           - ActionGovProp262()
        4. Return updated version map
```

Sources: [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100)

### Module Migrations

The `mm.RunMigrations()` call executes consensus version migrations for each module:

The version map tracks each module's consensus version. When a module's `ConsensusVersion()` increases, its registered migration function executes.

Sources: [app/upgrades/v28/upgrades.go64-67](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L64-L67)

---

## Upgrade Lifecycle

### Phase 1: Design and Development

**Key Implementation Steps**:

1. **Create upgrade directory**: `app/upgrades/vX/`
2. **Define upgrade name**: Constant in `upgrades.go`
3. **Write handler**: `CreateUpgradeHandler()` function
4. **Implement migrations**: Helper functions for state changes
5. **Add tests**: Coverage in `upgrades_test.go`
6. **Register handler**: Call `SetUpgradeHandler()` in `app/upgrades.go`
7. **Configure stores**: Add to switch statement if KV stores change

Sources: [app/upgrades/v28/upgrades.go1-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L209) [app/upgrades.go405-414](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L405-L414)

### Phase 2: Testing

Testing phases from [Testing Infrastructure](/6-development-and-testing):

1. **Unit Tests**: Validate individual migration functions
2. **State Export**: Test against real mainnet data
3. **DockerNet**: Integration testing with IBC chains
4. **Testnet**: Deploy to public testnet

Sources: [app/upgrades/v28/upgrades\_test.go1-228](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L1-L228) [dockernet/upgrades/README.md1-12](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L12)

### Phase 3: Governance

**Governance Parameters**:

- **Deposit**: Minimum STRD tokens to activate voting
- **Voting Period**: Typically 3-14 days
- **Quorum**: Minimum participation required
- **Threshold**: >50% Yes votes
- **Veto**: <33.4% NoWithVeto votes

The proposal specifies:

- `Name`: Upgrade identifier (e.g., "v28")
- `Height`: Block height for upgrade execution
- `Info`: Binary download URL and checksum

Sources: [CHANGELOG.md1-500](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L500)

### Phase 4: Deployment

**Cosmovisor** automates binary management:

1. Monitors upgrade plans via governance
2. Downloads new binary from `Info` URL
3. Verifies checksum for security
4. Swaps binary at upgrade height
5. Restarts with new version

Sources: [app/apptesting/test\_helpers.go280-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L280-L320)

---

## Example: v28 Upgrade

The v28 upgrade demonstrates typical migration patterns:

### Migrations Performed

### Key Functions

From [app/upgrades/v28/upgrades.go114-208](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L114-L208):

| Function | Purpose | Lines |
| --- | --- | --- |
| `InitializeConsumerId()` | Set consumer chain ID for ICS v6 | 114-118 |
| `ApplyDistributionFix()` | Repair delegator state | 217-299 |
| `UpdateRedemptionRateBounds()` | Adjust safety bounds | 121-136 |
| `ClearStuckEvmosQuery()` | Clean up failed ICQ | 139-161 |
| `SetMaxIcasBand()` | Limit Band protocol messages | 164-172 |
| `ActionGovProp262()` | Execute governance decision | 175-208 |

### Testing Strategy

The upgrade test suite in [app/upgrades/v28/upgrades\_test.go63-79](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L63-L79):

```
TestUpgrade()
    ↓
    1. Setup state before upgrade
       - Create host zones with old bounds
       - Store stuck ICQ query
       - Fund accounts for Prop 262
    ↓
    2. Run upgrade via ConfirmUpgradeSucceeded()
    ↓
    3. Validate state after upgrade
       - Check consumer ID set
       - Verify redemption bounds updated
       - Confirm ICQ deleted
       - Validate fund transfers
```

Sources: [app/upgrades/v28/upgrades.go1-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L209) [app/upgrades/v28/upgrades\_test.go1-228](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L1-L228)

---

## Historical Upgrade Timeline

Stride has executed 30 mainnet upgrades from v2 to v31:

### Notable Upgrades

| Version | Date | Key Changes |
| --- | --- | --- |
| v10 | 2023-06-15 | SDK 47, IBC v7, consensus params |
| v12 | 2023-07-15 | ICS consumer migration |
| v14 | 2023-08-27 | LSM support, vesting migration |
| v17 | 2024-01-11 | Autopilot enhancements, PFM |
| v19 | 2024-02-03 | CosmWasm, ICA oracle |
| v23 | 2024-07-19 | Airdrop module, wasm light client |
| v24 | 2024-08-29 | Delegation/undelegation batching |
| v25 | 2025-02-03 | stTIA migration to stakeibc |
| v26 | 2025-02-28 | Buyback and burn auction |
| v28 | 2025-08-02 | SDK 50, distribution fix |
| v29 | 2025-10-08 | ICS opt-in PSS, PoA validator set |

Sources: [CHANGELOG.md1-500](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L500) [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486)

---

## Version Management Automation

### Import Path Updates

The `version.sh` script automates version bumps across the codebase:

**Script Logic** from [scripts/version.sh30-58](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L30-L58):

1. Validate version format (e.g., `v30`, `v31`)
2. Update `go.mod` module declaration
3. Replace all import paths in Go files
4. Run `go mod tidy` to clean dependencies
5. Commit changes automatically

**GitHub Workflow** from [.github/workflows/version.yml1-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L75):

- Manual dispatch with version inputs
- Creates PR with automated changes
- Runs from `actions/update-stride-version-{NEW_VERSION}` branch

Sources: [scripts/version.sh1-58](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L58) [.github/workflows/version.yml1-75](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L75)

### Changelog Generation

The `changelog.sh` script automatically generates release notes:

**Classification Logic** from [scripts/changelog.sh44-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L44-L62):

A commit is **On-Chain** if it modifies:

- Go files matching `^x/.*\.go$` (modules)
- Go files matching `^app/.*\.go$` (application)
- Excluding test files (`.*_test\.go$`)

All other commits are **Off-Chain** (tests, documentation, CI/CD, etc.)

**GitHub Workflow** from [.github/workflows/changelog.yml1-97](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L1-L97):

- Manual dispatch with old/new version
- Generates changelog sections
- Creates PR with formatted output

Sources: [scripts/changelog.sh1-106](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L1-L106) [.github/workflows/changelog.yml1-97](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L1-L97)

---

## Best Practices

### Upgrade Handler Design

1. **Idempotency**: Handler should be safe to run multiple times
2. **Logging**: Add context logs for debugging
3. **Error Handling**: Return errors, don't panic
4. **Keeper Access**: Pass required keepers as parameters
5. **State Validation**: Verify state before and after migrations

### Migration Patterns

From analysis of [app/upgrades/v25/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go) and [app/upgrades/v28/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go):

| Pattern | Example | Purpose |
| --- | --- | --- |
| Parameter Updates | `UpdateRedemptionRateBounds()` | Adjust protocol parameters |
| State Cleanup | `ClearStuckEvmosQuery()` | Remove invalid data |
| Data Migration | `MigrateHostZones()` | Transform data structures |
| Validator Changes | `AddCelestiaValidators()` | Update validator set |
| Fund Transfers | `ExecuteProp256()` | Execute governance decisions |
| Module Initialization | `InitializeConsumerId()` | Configure new modules |

### Testing Checklist

- Unit tests cover all migration functions
- State export test validates against mainnet data
- DockerNet integration tests pass
- Upgrade/downgrade paths tested
- Store migration configuration correct
- Handler registered in `app/upgrades.go`
- Version bump applied via `version.sh`
- Changelog generated via `changelog.sh`

Sources: [app/upgrades/v28/upgrades.go1-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L209) [app/upgrades/v25/upgrades.go1-179](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L179)

---

## Troubleshooting

### Common Issues

**Issue**: Binary mismatch at upgrade height

- **Cause**: Incorrect checksum in governance proposal
- **Solution**: Verify binary hash before proposal submission

**Issue**: Panic during migration

- **Cause**: Invalid state assumption
- **Solution**: Add defensive checks, handle edge cases

**Issue**: Store key not found

- **Cause**: Missing store migration configuration
- **Solution**: Add to `storeUpgrades` in [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485)

**Issue**: Version map mismatch

- **Cause**: Module consensus version not incremented
- **Solution**: Update `ConsensusVersion()` in module

**Issue**: Distribution fix panics

- **Cause**: Missing historical events (v28 specific)
- **Solution**: Applied in [app/upgrades/v28/upgrades.go217-299](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L217-L299)

Sources: [app/upgrades/v28/upgrades\_test.go148-225](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L148-L225) [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485)

---

## Summary

Stride's upgrade system provides:

1. **Coordination**: On-chain governance for network-wide upgrades
2. **Safety**: Rigorous testing via unit, integration, and state-export tests
3. **Automation**: Scripts for version management and changelog generation
4. **Flexibility**: Modular handler design for complex migrations
5. **History**: 30+ successful mainnet upgrades from v2 to v31

The architecture separates concerns between:

- **Cosmos SDK upgrade module**: Core upgrade coordination
- **Handler registration**: Central registry in `app/upgrades.go`
- **Individual handlers**: Version-specific logic in `app/upgrades/vX/`
- **Testing infrastructure**: Multi-layer validation
- **Automation tools**: Scripts and workflows for consistency

For detailed implementation guidance, see child pages on [Upgrade System](/7-1-upgrade-system), [Writing Handlers](/7-2-writing-upgrade-handlers), [Testing](/7-3-testing-upgrades), and [Version Management](/7-4-version-management).

Sources: [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486) [CHANGELOG.md1-500](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L500) [scripts/version.sh1-58](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L58) [scripts/changelog.sh1-106](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L1-L106)
