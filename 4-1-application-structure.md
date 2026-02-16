# Application Structure

Relevant source files

- [.gitmodules](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules)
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
- [dockernet/dockerfiles/Dockerfile.juno](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno)
- [dockernet/dockerfiles/Dockerfile.osmo](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo)
- [dockernet/dockerfiles/Dockerfile.relayer](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer)
- [dockernet/dockerfiles/Dockerfile.stars](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

## Purpose and Scope

This document describes the architecture of the Stride application layer, focusing on the `StrideApp` struct, initialization process, module wiring, and integration with Cosmos SDK's BaseApp. It covers how the application is constructed, how modules are registered, and how keepers are initialized and connected.

For detailed information about individual modules and their functionality, see [Module Overview](/4-2-module-overview). For transaction validation and preprocessing, see [Transaction Processing](/4-5-transaction-processing). For keeper interaction patterns within specific modules, see [Keeper Dependencies](/4-4-keeper-dependencies).

---

## StrideApp Core Structure

The `StrideApp` struct extends Cosmos SDK's `BaseApp` and serves as the top-level application container. It holds all module keepers, store keys, and configuration needed to run the Stride blockchain.

### Primary Components

**Sources:** [app/app.go252-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L252-L331)

The `StrideApp` struct contains three categories of components:

| Category | Fields | Purpose |
| --- | --- | --- |
| **Codec & Interface** | `legacyAmino`, `appCodec`, `txConfig`, `interfaceRegistry` | Serialization and type registration |
| **Storage** | `keys`, `tkeys`, `memKeys` | Store access for persistent, transient, and in-memory data |
| **Keepers** | 30+ keeper instances | Business logic handlers for each module |
| **Module System** | `ModuleManager`, `BasicModuleManager`, `configurator` | Module lifecycle and routing |
| **Scoped Keepers** | `ScopedIBCKeeper`, `ScopedTransferKeeper`, etc. | IBC port capabilities |

**Sources:** [app/app.go252-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L252-L331)

---

## Application Initialization Flow

The `NewStrideApp` function constructs the application through a multi-stage process:

**Sources:** [app/app.go335-1152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L335-L1152)

### Keeper Initialization Dependencies

Keepers must be initialized in dependency order since many keepers require references to others:

**Sources:** [app/app.go456-890](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L456-L890)

---

## Store Key Organization

Stride uses three types of store keys to organize state data:

### KV Store Keys

Persistent state that survives across blocks:

| Module | Store Key Constant | Purpose |
| --- | --- | --- |
| `auth` | `authtypes.StoreKey` | Account state |
| `bank` | `banktypes.StoreKey` | Token balances |
| `staking` | `stakingtypes.StoreKey` | Validator state |
| `stakeibc` | `stakeibcmoduletypes.StoreKey` | Liquid staking state |
| `records` | `recordsmoduletypes.StoreKey` | Deposit/redemption records |
| `epochs` | `epochsmoduletypes.StoreKey` | Epoch tracking |
| `icacallbacks` | `icacallbacksmoduletypes.StoreKey` | ICA callback registry |
| ... | ... | 40+ total modules |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412)

### Transient Store Keys

Temporary state cleared at the end of each block:

**Sources:** [app/app.go414](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L414-L414)

### Memory Store Keys

In-memory state for capability tracking:

**Sources:** [app/app.go415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L415-L415)

---

## Module Manager and Lifecycle

The `ModuleManager` coordinates module initialization, message routing, and lifecycle hooks:

### Module Registration

**Sources:** [app/app.go1004-1098](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1004-L1098)

### Module Ordering

Critical ordering for operations that span multiple modules:

| Phase | Order Definition | Purpose |
| --- | --- | --- |
| **InitGenesis** | `app.ModuleManager.SetOrderInitGenesis()` | Safe state initialization |
| **BeginBlock** | `app.ModuleManager.SetOrderBeginBlockers()` | Pre-transaction processing |
| **EndBlock** | `app.ModuleManager.SetOrderEndBlockers()` | Post-transaction processing |
| **Migrations** | `app.configurator` | Upgrade handler execution |

**Example ordering for BeginBlockers:**

**Sources:** [app/app.go1043-1064](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1043-L1064)

---

## Module Account Permissions

Module accounts have specific permissions defined during initialization:

Permission map defined in `maccPerms`:

**Sources:** [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232)

---

## Upgrade Handler Integration

The upgrade system is wired during application initialization:

**Sources:** [app/upgrades.go65-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L485) [app/app.go1116](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1116-L1116)

### Store Migration Configuration

Each upgrade can add or remove store keys:

**Sources:** [app/upgrades.go426-480](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L426-L480)

---

## IBC Middleware Stack Assembly

IBC modules are composed through a middleware stack pattern:

**Stack creation code:**

**Sources:** [app/app.go930-959](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L930-L959)

---

## AnteHandler Configuration

The AnteHandler processes transactions before execution:

**Key decorators:**

| Decorator | Purpose |
| --- | --- |
| `DisabledModulesDecorator` | Blocks evidence and slashing modules (consumer chain) |
| `DeductFeeDecorator` | Extracts transaction fees |
| `SigVerificationDecorator` | Validates signatures |
| `RedundantRelayDecorator` | Prevents redundant IBC packet relays |

**Sources:** [app/ante\_handler.go29-72](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L29-L72)

---

## Testing Infrastructure

Stride provides specialized test application initialization:

### Test App Initialization

**Sources:** [app/test\_setup.go46-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go#L46-L83) [app/test\_setup.go86-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go#L86-L134)

### IBC Testing App

For IBC-enabled tests, a specialized initializer integrates with `ibctesting.TestingApp`:

**Sources:** [app/test\_setup.go137-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go#L137-L152)

---

## Consumer Chain Configuration

Stride operates as an Interchain Security consumer chain, requiring specific configuration:

### Consumer Module Integration

**Consumer-specific features:**

- Validator set updates from provider chain
- Distribution to provider's consumer rewards pool
- Evidence and slashing modules disabled
- Distribution transmission channel configuration

**Sources:** [app/app.go778-794](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L778-L794) [app/ante\_handler.go55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L55-L55)

---

## Dependency Management

### Go Module Configuration

Core dependencies:

| Dependency | Version | Purpose |
| --- | --- | --- |
| `cosmos-sdk` | v0.50.14 | Blockchain framework |
| `ibc-go` | v8.7.0 | IBC protocol |
| `interchain-security` | v6.4.1 | Consumer chain support |
| `wasmd` | v0.54.0 | CosmWasm VM |
| `cometbft` | v0.38.21 | Consensus engine |

**Sources:** [go.mod1-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L49)

### Custom Forks

Stride maintains forks for specific fixes:

**Sources:** [go.mod228-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L228-L249)

---

## Summary

The Stride application architecture follows Cosmos SDK patterns while extending them for liquid staking functionality:

1. **StrideApp** extends `BaseApp` with 30+ module keepers
2. **Initialization** follows strict dependency ordering across 4 stages
3. **Store organization** uses persistent, transient, and memory stores
4. **Module manager** orchestrates lifecycle hooks and message routing
5. **Upgrade system** enables seamless on-chain upgrades with state migrations
6. **IBC middleware** composes transfer and ICA functionality through layered stacks
7. **Consumer chain** integration requires specific ICS configuration
8. **Testing infrastructure** supports both unit and IBC integration tests

The application structure enables modular development while maintaining security through capability-based access control and proper keeper isolation.

**Sources:** [app/app.go1-1152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1-L1152) [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486) [app/ante\_handler.go1-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L1-L73)
