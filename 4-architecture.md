# Architecture

Relevant source files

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
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This page provides a comprehensive overview of Stride's blockchain architecture, covering the application structure, module system, keeper dependencies, and key subsystems. Stride is built on the Cosmos SDK v0.50.14 and implements a specialized liquid staking protocol as an Interchain Security consumer chain.

For specific architectural details, see:

- Application initialization and structure: [Application Structure](/4-1-application-structure)
- Complete module catalog and descriptions: [Module Overview](/4-2-module-overview)
- IBC middleware layer composition: [IBC Middleware Stack](/4-3-ibc-middleware-stack)
- Keeper interaction patterns: [Keeper Dependencies](/4-4-keeper-dependencies)
- Transaction validation pipeline: [Transaction Processing](/4-5-transaction-processing)

For module-specific architecture, see:

- Liquid staking implementation: [StakeIBC Module](/5-stakeibc-module)
- Time-based operation scheduling: [Epochs and Time-Based Operations](/3-3-epochs-and-time-based-operations)
- Cross-chain communication: [Interchain Accounts (ICA)](/3-5-interchain-accounts-ica) and [Interchain Queries (ICQ)](/3-6-interchain-queries-icq)

---

## Application Structure Overview

### StrideApp Composition

The `StrideApp` struct is the core application type that extends Cosmos SDK's `BaseApp` and orchestrates all modules, keepers, and state management.

**Diagram: StrideApp Core Components**

**Sources:** [app/app.go252-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L252-L331)

### Initialization Sequence

The application initialization follows a precise sequence:

1. **Store Key Creation** - Creates KV store keys for each module
2. **Keeper Instantiation** - Initializes keepers with their dependencies
3. **Module Manager Setup** - Configures module lifecycle hooks
4. **IBC Middleware Stacking** - Layers IBC middleware (hooks, rate limiting, packet forwarding)
5. **Router Registration** - Registers message and query routers
6. **Upgrade Handler Setup** - Registers all upgrade handlers (v2-v31)

**Diagram: Initialization Flow**

**Sources:** [app/app.go335-422](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L335-L422) [app/app.go434-544](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L434-L544) [app/upgrades.go65-414](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L414)

### Store Key Architecture

Stride maintains separate store keys for each module, organized by type:

| Store Type | Count | Purpose | Example Keys |
| --- | --- | --- | --- |
| **KVStoreKey** | 42 | Persistent module state | `stakeibcmoduletypes.StoreKey`, `epochsmoduletypes.StoreKey` |
| **TransientStoreKey** | 1 | Ephemeral within-block state | `paramstypes.TStoreKey` |
| **MemoryStoreKey** | 1 | In-memory capability tracking | `capabilitytypes.MemStoreKey` |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go414-415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L414-L415)

### Module Account Permissions

Module accounts have specific permissions defined in `maccPerms`:

```
Key Module Accounts:
- minttypes.ModuleName: [Minter, Burner]
- stakeibcmoduletypes.ModuleName: [Minter, Burner, Staking]
- staketiatypes.ModuleName: [Minter, Burner]
- stakedymtypes.ModuleName: [Minter, Burner]
- wasmtypes.ModuleName: [Burner]
- strdburnertypes.ModuleName: [Burner]
```

**Sources:** [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232)

---

## Module System Architecture

### Module Categories

Stride's modules are organized into three architectural layers:

**Diagram: Module Layering**

**Sources:** [app/app.go1-195](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1-L195) [app/app.go800-900](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L800-L900)

### Module Manager Configuration

The `ModuleManager` coordinates module lifecycle through ordering:

**BeginBlock Order:**

```
1. upgrade (check for upgrades)
2. capability (capability tracking)
3. mint (token inflation)
4. distribution (reward distribution)
5. slashing (validator penalties)
6. evidence (misbehavior handling)
7. staking (validator updates)
8. epochs (epoch boundaries)
9. stakeibc (liquid staking operations)
...
```

**EndBlock Order:**

```
1. crisis (invariant checks)
2. gov (proposal execution)
3. staking (validator set updates)
4. epochs (epoch completion)
5. ccvconsumer (consumer chain updates)
...
```

**Sources:** [app/app.go933-980](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L933-L980)

---

## Keeper Dependency Architecture

### Dependency Injection Pattern

Stride uses constructor-based dependency injection for keepers. Each keeper receives its dependencies as parameters during initialization.

**Diagram: StakeIBC Keeper Dependencies**

**Sources:** [x/stakeibc/keeper/keeper.go27-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L91)

### Interface-Based Keeper Contracts

Keepers depend on interfaces rather than concrete types to enable modularity and testing:

**Sources:** [x/stakeibc/types/expected\_keepers.go1-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L1-L61)

For detailed keeper interaction patterns, see [Keeper Dependencies](/4-4-keeper-dependencies).

---

## IBC Middleware Stack

Stride implements a layered IBC middleware architecture that processes packets through multiple stages:

**Diagram: IBC Middleware Layers**

**Middleware Configuration Code Location:**

- **IBCHooks setup:** [app/app.go722-728](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L722-L728)
- **RateLimit wrapping:** [app/app.go730-734](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L730-L734)
- **PacketForward wrapping:** [app/app.go687-695](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L687-L695)

For detailed middleware behavior, see [IBC Middleware Stack](/4-3-ibc-middleware-stack).

**Sources:** [app/app.go687-734](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L687-L734) [go.mod104-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L104-L109)

---

## Transaction Processing Pipeline

### AnteHandler Chain

Transactions flow through a chain of AnteHandler decorators before execution:

**Diagram: AnteHandler Decorator Chain**

**Key AnteHandler Components:**

- **Wasm Decorators:** Gas limiting and transaction counting for CosmWasm
- **Consumer Decorators:** ICS-specific message filtering (`DisabledModulesDecorator`)
- **Standard Decorators:** Signature verification, fee deduction, sequence management
- **IBC Decorators:** IBC packet and channel validation

**Sources:** [app/ante\_handler.go29-66](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L29-L66)

For detailed transaction processing, see [Transaction Processing](/4-5-transaction-processing).

---

## Upgrade System Architecture

### Upgrade Handler Registration

Stride supports seamless on-chain upgrades from v2 through v31. Each upgrade handler is registered during application initialization.

**Diagram: Upgrade Handler Flow**

**Upgrade Handler Structure:**

Each upgrade handler follows this pattern:

1. **Run Module Migrations** - Update consensus versions for modules
2. **Custom State Migrations** - Transform data structures
3. **Parameter Updates** - Adjust module parameters
4. **Store Key Management** - Add/remove/rename store keys

**Example from v28 Upgrade:**

**Sources:** [app/upgrades.go65-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L485) [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100)

### Store Migration Patterns

Store migrations are declared alongside upgrade handlers:

**Historical Store Changes:**

- **v3:** Added `claimtypes.StoreKey`
- **v5:** Deleted `authz.ModuleName`
- **v7:** Added `ratelimittypes.StoreKey`, `autopilottypes.StoreKey`
- **v12:** Added `consumertypes.ModuleName` (became consumer chain)
- **v19:** Added `wasmtypes.ModuleName`, `stakedymtypes.ModuleName`
- **v23:** Added `ibcwasmtypes.ModuleName`, `airdroptypes.ModuleName`

**Sources:** [app/upgrades.go424-480](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L480)

---

## Parameter Management

### Module Parameters

Each module maintains its own parameter subspace with validation:

**StakeIBC Parameters (Example):**

| Parameter | Default | Validation | Purpose |
| --- | --- | --- | --- |
| `DepositInterval` | 1 epoch | `> 0` | Frequency of deposit transfers |
| `DelegateInterval` | 1 epoch | `> 0` | Frequency of delegations |
| `ReinvestInterval` | 1 epoch | `> 0` | Frequency of reward reinvestment |
| `RedemptionRateInterval` | 1 epoch | `> 0` | Frequency of RR updates |
| `StrideCommission` | 10% | `<= 100` | Protocol fee percentage |
| `BufferSize` | 5 | `> 0` | ICA timeout buffer (1/5 = 20%) |
| `IbcTimeoutBlocks` | 300 | `> 0` | IBC timeout (~30 minutes) |
| `DefaultMinRedemptionRateThreshold` | 90% | `>= 75` | Lower safety bound |
| `DefaultMaxRedemptionRateThreshold` | 150% | `<= 1000` | Upper safety bound |
| `ValidatorWeightCap` | 10% | `> 0, <= 100` | Max delegation per validator |

**Parameter Access Pattern:**

**Sources:** [x/stakeibc/types/params.go1-292](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L1-L292) [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)

---

## Testing Infrastructure Architecture

### Test Application Initialization

Stride provides multiple test harnesses for different scenarios:

**Test Setup Functions:**

| Function | Purpose | IBC Enabled | Use Case |
| --- | --- | --- | --- |
| `InitStrideTestApp()` | Basic app initialization | No | Unit tests |
| `InitStrideIBCTestingApp()` | IBC-enabled with custom validator set | Yes | IBC integration tests |
| `GenesisStateWithConsumerValSet()` | Consumer chain genesis | Yes | Consumer chain tests |

**Diagram: Test Infrastructure**

**Consumer Chain Initialization:**

For tests requiring Interchain Security, Stride initializes as a consumer chain:

**Sources:** [app/test\_setup.go46-148](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go#L46-L148) [app/apptesting/test\_helpers.go86-343](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L86-L343) [testutil/consumer.go16-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go#L16-L36)

---

## Key Architectural Patterns

### 1. Capability-Based Security

Stride uses the capability module to manage IBC port bindings:

**Sources:** [app/app.go449-453](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L449-L453)

### 2. Module Account Isolation

Each module with token custody has a dedicated module account:

- `stakeibc` module account: Holds native tokens during liquid staking
- `staketia` module account: Manages Celestia-specific liquid staking
- `stakedym` module account: Manages dYdX-specific liquid staking
- `mint` module account: Token inflation source
- `strdburner` module account: STRD token burn destination

**Sources:** [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232)

### 3. Event-Driven Architecture

Stride uses hooks for cross-module communication:

**Sources:** [x/stakeibc/types/expected\_keepers.go41-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L41-L44)

### 4. Epoch-Based State Transitions

Rather than block-based execution, Stride batches operations by epochs (see [Epochs and Time-Based Operations](/3-3-epochs-and-time-based-operations)):

- **STRIDE\_EPOCH** (6h mainnet): Most liquid staking operations
- **DAY\_EPOCH** (24h mainnet): Unbonding lifecycle management
- **MINT\_EPOCH** (30m): Reward token auctions

**Sources:** Diagrams 3 and 5 from high-level system architecture

---

## Summary

Stride's architecture demonstrates several key design principles:

1. **Modularity**: Clear separation between Cosmos SDK, IBC infrastructure, and custom liquid staking logic
2. **Composability**: Middleware stacking and keeper dependency injection enable feature composition
3. **Upgradability**: Comprehensive upgrade system supporting migrations from v2 to v31
4. **Interoperability**: Deep IBC integration with ICA, ICQ, and consumer chain functionality
5. **Security**: Capability-based access control and module account isolation

For implementation details of specific subsystems, consult the child pages:

- [Application Structure](/4-1-application-structure) - Initialization and configuration
- [Module Overview](/4-2-module-overview) - Complete module catalog
- [IBC Middleware Stack](/4-3-ibc-middleware-stack) - Middleware behavior
- [Keeper Dependencies](/4-4-keeper-dependencies) - Interaction patterns
- [Transaction Processing](/4-5-transaction-processing) - AnteHandler details
