# Upgrade System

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

## Purpose and Scope

The upgrade system provides the infrastructure for safely upgrading the Stride blockchain through coordinated state migrations, store modifications, and module updates. This system allows the chain to evolve while maintaining state consistency and enabling validators to upgrade their binaries at predetermined block heights through governance proposals.

For information about writing specific upgrade handlers, see [Writing Upgrade Handlers](/7-2-writing-upgrade-handlers). For testing upgrade handlers, see [Testing Upgrades](/7-3-testing-upgrades).

## Architecture Overview

**Sources:** [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486) [app/upgrades/v28/upgrades.go1-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L209)

## Key Components

### UpgradeKeeper

The `UpgradeKeeper` from the Cosmos SDK `x/upgrade` module manages the upgrade lifecycle. It stores upgrade information, checks if an upgrade should occur at a given height, and coordinates the upgrade process.

Key responsibilities:

- Store upgrade plans from governance proposals
- Read upgrade info from disk (`ReadUpgradeInfoFromDisk`)
- Check if a height should be skipped (`IsSkipHeight`)
- Execute registered upgrade handlers at the correct height

**Sources:** [app/app.go278](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L278-L278)

### UpgradeHandler Function Type

An upgrade handler is a function with the signature:

It receives:

- `context.Context` - The SDK context for the upgrade block
- `Plan` - The upgrade plan containing name and height
- `VersionMap` - Current consensus versions of all modules

It returns:

- `VersionMap` - Updated consensus versions after migrations
- `error` - Any error that occurred during the upgrade

**Sources:** [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100)

### Module Manager and Migrations

The `module.Manager` (`mm`) orchestrates module-level migrations. When `mm.RunMigrations()` is called, each module's `ConsensusVersion()` is compared against the stored version. If they differ, the module's migration handler is executed.

**Sources:** [app/upgrades/v28/upgrades.go63-67](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L63-L67)

### Store Upgrades

Store upgrades modify the KV store structure by adding or deleting module stores. This is defined using `storetypes.StoreUpgrades`:

The `UpgradeStoreLoader` applies these changes before the upgrade handler executes.

**Sources:** [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485)

## Upgrade Registration and Execution

**Sources:** [app/upgrades.go65-413](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L413) [app/upgrades.go415-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L415-L485)

### Registration in setupUpgradeHandlers

All upgrade handlers are registered in `app/upgrades.go` within the `setupUpgradeHandlers` method. Each upgrade version (v2 through v31) has its handler registered by calling `app.UpgradeKeeper.SetUpgradeHandler()`.

Example registration pattern:

**Sources:** [app/upgrades.go65-413](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L413)

### Store Upgrades by Version

The store upgrade logic at the end of `setupUpgradeHandlers` uses a switch statement on `upgradeInfo.Name` to determine which stores to add or delete:

| Upgrade | Added Stores | Deleted Stores |
| --- | --- | --- |
| v3 | `claimtypes.StoreKey` | - |
| v5 | - | `authz.ModuleName` |
| v7 | `ratelimittypes.StoreKey`, `autopilottypes.StoreKey` | - |
| v10 | `crisistypes.StoreKey`, `consensustypes.StoreKey` | - |
| v12 | `consumertypes.ModuleName` | - |
| v13 | `icaoracletypes.ModuleName` | - |
| v14 | `evmosvestingtypes.ModuleName` | - |
| v17 | `packetforwardtypes.ModuleName` | - |
| v18 | `staketiatypes.ModuleName` | - |
| v19 | `wasmtypes.ModuleName`, `stakedymtypes.ModuleName` | - |
| v22 | `ibchookstypes.StoreKey` | - |
| v23 | `ibcwasmtypes.ModuleName`, `airdroptypes.ModuleName` | - |
| v26 | `icqoracletypes.ModuleName`, `strdburnertypes.ModuleName`, `auctiontypes.ModuleName` | - |

**Sources:** [app/upgrades.go426-480](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L426-L480)

## Upgrade Handler Structure

A typical upgrade handler follows this pattern:

**Sources:** [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100)

### Example: v28 Upgrade Handler

The v28 upgrade handler demonstrates the typical structure:

1. **Unwrap SDK Context**: Convert `context.Context` to `sdk.Context`
2. **Run Module Migrations**: Call `mm.RunMigrations()` to update module consensus versions
3. **Execute Custom Logic**: Perform upgrade-specific state changes
4. **Return Version Map**: Return the updated consensus version map

Custom logic in v28 includes:

- `InitializeConsumerId()` - Set consumer chain ID for ICS v6.4.1
- `ApplyDistributionFix()` - Fix distribution module state inconsistency
- `UpdateRedemptionRateBounds()` - Adjust redemption rate bounds for all host zones
- `ClearStuckEvmosQuery()` - Remove a stuck ICQ and reset validator state
- `SetMaxIcasBand()` - Configure max ICA messages per transaction for Band chain
- `ActionGovProp262()` - Execute governance proposal to transfer tokens

**Sources:** [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100)

## Module Migration Example

Each module can implement migrations by defining a `Migrator` with migration functions. When the module's consensus version changes, the upgrade system automatically calls the appropriate migration.

For example, a module might increment from consensus version 5 to 6, triggering its `Migrate5to6` function. This happens automatically through `mm.RunMigrations()` when the module's `ConsensusVersion()` returns a higher number than what's stored in state.

**Sources:** [app/upgrades/v28/upgrades.go63-67](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L63-L67)

## Upgrade Information and Height Detection

The upgrade system reads upgrade information from disk at application startup:

This `upgradeInfo` contains:

- `Name` - The upgrade identifier (e.g., "v28")
- `Height` - The block height at which to execute the upgrade

The system checks if the upgrade height should be skipped (useful for testing or emergency scenarios):

If store upgrades are needed, the `UpgradeStoreLoader` is configured with the upgrade height and store changes:

**Sources:** [app/upgrades.go415-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L415-L485)

## Keeper Dependencies

Upgrade handlers commonly receive keepers as dependencies to perform state migrations. The v28 example shows typical dependencies:

| Keeper | Purpose in Upgrade |
| --- | --- |
| `consumerkeeper.Keeper` | Update consumer chain parameters for ICS |
| `distrkeeper.Keeper` | Fix distribution module state issues |
| `stakeibckeeper.Keeper` | Update host zones and validator configurations |
| `bankkeeper.Keeper` | Transfer tokens for governance proposals |
| `icqkeeper.Keeper` | Clean up stuck interchain queries |

**Sources:** [app/upgrades/v28/upgrades.go48-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L57)

## Error Handling in Upgrades

Upgrade handlers should handle errors carefully:

1. **Critical errors** should be returned immediately, halting the upgrade
2. **Non-critical errors** can be logged as warnings and allow the upgrade to continue
3. **Custom logic errors** should be wrapped with context using `errorsmod.Wrapf()`

Example from v28:

vs.

**Sources:** [app/upgrades/v28/upgrades.go74-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L74-L96)

## Testing Infrastructure

The upgrade system includes comprehensive testing infrastructure. Upgrade tests typically:

1. Set up state before the upgrade
2. Trigger the upgrade handler
3. Verify state changes after the upgrade

The `ConfirmUpgradeSucceeded()` helper simulates the upgrade process in tests, allowing developers to validate migrations without running a full chain.

**Sources:** [app/upgrades/v28/upgrades\_test.go63-79](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L63-L79) [app/apptesting/test\_helpers.go1-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L1-L502)
