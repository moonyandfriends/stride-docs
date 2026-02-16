# Module Overview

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

This document provides a comprehensive catalog of all modules integrated into the Stride blockchain application. It covers both standard Cosmos SDK modules and custom Stride-specific modules, documenting their purposes, store keys, module accounts, and dependencies. This serves as a reference for understanding the complete module architecture of Stride.

For information about how these modules are wired together in the application initialization process, see [Application Structure](/4-1-application-structure). For details on the IBC middleware stack specifically, see [IBC Middleware Stack](/4-3-ibc-middleware-stack). For information about keeper dependencies within the stakeibc module, see [Keeper Dependencies](/4-4-keeper-dependencies).

## Complete Module Architecture

The following diagram shows all modules in the Stride application, organized by functional category:

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/upgrades.go51-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L51-L62)

## Core Cosmos SDK Modules

These modules provide fundamental blockchain functionality and are maintained by the Cosmos SDK team:

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `auth` | `authtypes.StoreKey` | Account authentication and management | - | - |
| `bank` | `banktypes.StoreKey` | Token transfers and balance tracking | - | - |
| `staking` | `stakingtypes.StoreKey` | Proof-of-Stake consensus and validator management | `stakingtypes.BondedPoolName` `stakingtypes.NotBondedPoolName` | Burner, Staking |
| `distribution` | `distrtypes.StoreKey` | Staking reward distribution | `distrtypes.ModuleName` | - |
| `gov` | `govtypes.StoreKey` | On-chain governance and proposals | `govtypes.ModuleName` | Burner |
| `slashing` | `slashingtypes.StoreKey` | Validator slashing for misbehavior | - | - |
| `mint` | `minttypes.StoreKey` | STRD token inflation (custom implementation) | `minttypes.ModuleName` | Minter, Burner |
| `params` | `paramstypes.StoreKey` | Legacy parameter management | - | - |
| `upgrade` | `upgradetypes.StoreKey` | Chain upgrade coordination | - | - |
| `evidence` | `evidencetypes.StoreKey` | Evidence of misbehavior submission | - | - |
| `feegrant` | `feegrant.StoreKey` | Transaction fee allowances | - | - |
| `crisis` | `crisistypes.StoreKey` | Invariant checking | - | - |
| `consensus` | `consensusparamtypes.StoreKey` | Consensus parameter management | - | - |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go456-543](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L456-L543)

## IBC and Cross-Chain Modules

These modules enable Inter-Blockchain Communication and cross-chain functionality:

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `ibc` | `ibcexported.StoreKey` | Core IBC protocol implementation | - | - |
| `capability` | `capabilitytypes.StoreKey` | Capability-based security for IBC | - | - |
| `transfer` | `ibctransfertypes.StoreKey` | ICS-20 token transfers | `ibctransfertypes.ModuleName` | Minter, Burner |
| `ica` | - | Interchain Accounts module aggregator | `icatypes.ModuleName` | - |
| `ica-controller` | `icacontrollertypes.StoreKey` | Control remote ICA accounts | - | - |
| `ica-host` | `icahosttypes.StoreKey` | Host ICA accounts from other chains | - | - |
| `ibc-hooks` | `ibchookstypes.StoreKey` | Execute Wasm on IBC packet receipt | - | - |
| `ratelimit` | `ratelimittypes.StoreKey` | Rate limiting for IBC transfers | - | - |
| `packet-forward` | `packetforwardtypes.StoreKey` | Multi-hop IBC packet forwarding | - | - |
| `08-wasm` | `ibcwasmtypes.ModuleName` | Wasm-based IBC light clients | - | - |
| `consumer` | `ccvconsumertypes.StoreKey` | Interchain Security consumer chain | `ccvconsumertypes.ConsumerRedistributeName` `ccvconsumertypes.ConsumerToSendToProviderName` | - |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go544-675](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L544-L675)

### IBC Module Relationships

**Sources:** [app/app.go446-453](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L446-L453) [app/app.go544-675](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L544-L675) [app/app.go266-305](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L266-L305)

## Custom Stride Modules

### Core Liquid Staking Infrastructure

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `stakeibc` | `stakeibcmoduletypes.StoreKey` | Primary liquid staking engine, manages host zones and coordinates delegation/redemption | `stakeibcmoduletypes.ModuleName` `stakeibcmoduletypes.RewardCollectorName` | Minter, Burner, Staking |
| `epochs` | `epochsmoduletypes.StoreKey` | Time-based operation triggers (DAY, STRIDE, MINT epochs) | - | - |
| `records` | `recordsmoduletypes.StoreKey` | Persistent storage for deposit, redemption, and unbonding records | - | - |
| `icacallbacks` | `icacallbacksmoduletypes.StoreKey` | Callback registry and execution for ICA transactions | - | - |
| `interchainquery` | `interchainquerytypes.StoreKey` | Trustless cross-chain state queries via ICQ | `interchainquerytypes.ModuleName` | - |

**Sources:** [app/app.go307-324](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L307-L324) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go676-843](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L676-L843)

### Liquid Staking Variants

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `staketia` | `staketiatypes.StoreKey` | Specialized liquid staking for Celestia (TIA → stTIA) | `staketiatypes.ModuleName` `staketiatypes.FeeAddress` | Minter, Burner |
| `stakedym` | `stakedymtypes.StoreKey` | Specialized liquid staking for dYdX (DYM → stDYM) | `stakedymtypes.ModuleName` `stakedymtypes.FeeAddress` | Minter, Burner |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go844-957](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L844-L957)

### User Experience and Distribution

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `autopilot` | `autopilottypes.StoreKey` | Automated liquid staking via IBC transfer memos | - | - |
| `claim` | `claimtypes.StoreKey` | Airdrop claim management with time-based vesting | `claimtypes.ModuleName` | - |
| `airdrop` | `airdroptypes.StoreKey` | Generic airdrop distribution framework | - | - |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go525-534](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L525-L534) [app/app.go958-1061](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L958-L1061)

### Oracle and Price Feeds

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `icaoracle` | `icaoracletypes.StoreKey` | Oracle system using ICA for price feed updates | `icqoracletypes.ModuleName` | - |
| `icqoracle` | `icqoracletypes.StoreKey` | Oracle system using ICQ for data queries | - | - |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232)

### Economic Infrastructure

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `mint` | `minttypes.StoreKey` | Custom STRD token inflation with epoch-based minting | `minttypes.ModuleName` | Minter, Burner |
| `auction` | `auctiontypes.StoreKey` | Auction mechanism for reward token conversion | `auctiontypes.ModuleName` | - |
| `strdburner` | `strdburnertypes.StoreKey` | Burns STRD tokens sent to module account | `strdburnertypes.ModuleName` | Burner |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go487-496](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L487-L496)

### Smart Contract Integration

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `wasm` | `wasmtypes.ModuleName` | CosmWasm smart contract execution | `wasmtypes.ModuleName` | Burner |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232) [app/app.go1062-1115](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1062-L1115)

### External Integration

| Module Name | Store Key | Purpose | Module Account | Permissions |
| --- | --- | --- | --- | --- |
| `evmos-vesting` | `evmosvestingtypes.ModuleName` | Evmos-style vesting account support | - | - |

**Sources:** [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/upgrades.go19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L19-L19)

## Module Initialization Flow

The following diagram shows the order in which modules are initialized and their relationships during app construction:

**Sources:** [app/app.go335-1208](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L335-L1208)

## Module Manager and Version Map

The `ModuleManager` coordinates module lifecycle operations. The following shows how modules are registered with their consensus versions:

**Sources:** [app/app.go1116-1183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1116-L1183)

## Module Begin/End Blockers

Modules execute logic at the beginning or end of each block. The order is critical for correctness:

**BeginBlockers Order:**

1. `mint` - Epoch-based token inflation
2. `distribution` - Reward distribution
3. `slashing` - Validator slashing
4. `evidence` - Evidence processing
5. `staking` - Validator set updates
6. `consumer` - ICS consumer operations
7. `epochs` - Epoch progression (triggers stakeibc hooks)

**EndBlockers Order:**

1. `crisis` - Invariant checks
2. `gov` - Proposal processing
3. `staking` - Validator updates finalization
4. `consumer` - ICS consumer finalization
5. `wasm` - Contract operations

**Sources:** [app/app.go1193-1208](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1193-L1208)

## Store Keys by Module

All modules that require persistent storage are allocated a dedicated store key:

| Category | Store Keys |
| --- | --- |
| Core SDK | `auth`, `bank`, `staking`, `mint`, `distribution`, `slashing`, `gov`, `params`, `upgrade`, `feegrant`, `evidence`, `crisis`, `consensus` |
| IBC | `ibc`, `capability`, `transfer`, `icacontroller`, `icahost`, `packetforward`, `ibchooks`, `08-wasm` |
| Stride Core | `stakeibc`, `epochs`, `interchainquery`, `records`, `icacallbacks`, `ratelimit`, `autopilot` |
| Stride LS Variants | `staketia`, `stakedym` |
| Stride Auxiliary | `claim`, `icaoracle`, `airdrop`, `icqoracle`, `auction`, `strdburner` |
| ICS | `consumer` |
| Evmos | `evmosvesting` |
| Wasm | `wasm` |

**Transient Store Keys:** `params` (paramstypes.TStoreKey)

**Memory Store Keys:** `capability` (capabilitytypes.MemStoreKey)

**Sources:** [app/app.go371-415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L415)

## Module Account Permissions

Module accounts with special permissions (minting, burning, staking):

**Sources:** [app/app.go209-232](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L209-L232)

## Upgrade Store Changes

The following table documents store keys that were added or deleted in each upgrade:

| Upgrade | Store Changes | Version |
| --- | --- | --- |
| v3 | Added: `claim` | [app/upgrades.go427-430](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L427-L430) |
| v5 | Deleted: `authz` | [app/upgrades.go431-434](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L431-L434) |
| v7 | Added: `ratelimit`, `autopilot` | [app/upgrades.go435-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L435-L438) |
| v10 | Added: `crisis`, `consensus` | [app/upgrades.go439-442](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L439-L442) |
| v12 | Added: `consumer` | [app/upgrades.go443-446](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L443-L446) |
| v13 | Added: `icaoracle` | [app/upgrades.go447-450](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L447-L450) |
| v14 | Added: `evmosvesting` | [app/upgrades.go451-454](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L451-L454) |
| v17 | Added: `packetforward` | [app/upgrades.go455-459](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L455-L459) |
| v18 | Added: `staketia` | [app/upgrades.go460-463](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L460-L463) |
| v19 | Added: `wasm`, `stakedym` | [app/upgrades.go464-467](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L464-L467) |
| v22 | Added: `ibchooks` | [app/upgrades.go468-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L468-L471) |
| v23 | Added: `08-wasm`, `airdrop` | [app/upgrades.go472-475](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L472-L475) |
| v26 | Added: `icqoracle`, `strdburner`, `auction` | [app/upgrades.go476-479](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L476-L479) |

**Sources:** [app/upgrades.go424-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L424-L485)

## Key Module Dependencies

The stakeibc keeper demonstrates typical module dependency patterns:

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48) [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91)

## Module Parameters

Several modules use parameter subspaces for configuration. The stakeibc module parameters include:

| Parameter | Default | Purpose |
| --- | --- | --- |
| `DepositInterval` | 1 epoch | Frequency of deposit transfers to host zones |
| `DelegateInterval` | 1 epoch | Frequency of delegation operations |
| `ReinvestInterval` | 1 epoch | Frequency of reward reinvestment |
| `RewardsInterval` | 1 epoch | Frequency of reward claims |
| `RedemptionRateInterval` | 1 epoch | Frequency of redemption rate updates |
| `StrideCommission` | 10% | Protocol commission on staking rewards |
| `IcaTimeoutNanos` | 600000000000 (10 min) | Timeout for ICA transactions |
| `BufferSize` | 5 | Buffer factor for epoch timing (1/5 = 20%) |
| `IbcTimeoutBlocks` | 300 (~30 min) | Timeout for IBC packets |
| `FeeTransferTimeoutNanos` | 1800000000000 (30 min) | Timeout for fee transfers |
| `DefaultMinRedemptionRateThreshold` | 90% | Default minimum redemption rate safety bound |
| `DefaultMaxRedemptionRateThreshold` | 150% | Default maximum redemption rate safety bound |
| `MaxStakeIcaCallsPerEpoch` | 100 | Maximum ICA calls per epoch |
| `IbcTransferTimeoutNanos` | 1800000000000 (30 min) | Timeout for IBC transfers |
| `ValidatorSlashQueryThreshold` | 1% | Threshold for querying validator slash events |
| `ValidatorWeightCap` | 10% | Maximum weight for any single validator |

**Sources:** [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50) [x/stakeibc/types/params.go99-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L99-L118)
