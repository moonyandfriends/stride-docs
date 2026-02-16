# Overview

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
- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This documentation covers the Stride blockchain codebase, a specialized Cosmos SDK application chain that provides liquid staking services for Proof-of-Stake blockchains in the Cosmos ecosystem. This page provides a high-level introduction to Stride's architecture, core components, and how they work together to enable cross-chain liquid staking.

For detailed setup instructions, see [Getting Started](/2-getting-started). For in-depth explanations of liquid staking concepts, see [Core Concepts](/3-core-concepts). For implementation details of specific modules, see [StakeIBC Module](/5-stakeibc-module) and [Architecture](/4-architecture).

**Sources:** Table of contents structure, [go.mod1-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L49)

## What is Stride?

Stride is a **Cosmos SDK blockchain** (version 0.50.14) that enables users to liquid stake tokens from other Cosmos chains. The codebase is located at `github.com/Stride-Labs/stride/v31` and implements a modular architecture where the `stakeibc` module serves as the core liquid staking engine.

When users liquid stake tokens (e.g., ATOM from Cosmos Hub), Stride:

1. Accepts native tokens via IBC transfer
2. Mints liquid staked tokens (e.g., stATOM) at the current redemption rate
3. Stakes the native tokens on the host chain using **Interchain Accounts (ICA)**
4. Compounds staking rewards automatically
5. Allows redemption back to native tokens after an unbonding period

The redemption rate increases over time as staking rewards accrue, meaning stTokens become worth more native tokens.

**Sources:** [go.mod1-3](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L3) [app/app.go198-200](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L198-L200) high-level diagrams

## Core Application Structure

The `StrideApp` struct defined in [app/app.go252-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L252-L331) extends Cosmos SDK's `BaseApp` and contains all keeper instances. The application uses a three-layer architecture:

| Layer | Components | Purpose |
| --- | --- | --- |
| **Cosmos SDK Core** | auth, bank, staking, distribution, gov, ibc | Baseline blockchain functionality |
| **IBC Middleware** | ibc-hooks, ratelimit, packet-forward | Enhanced cross-chain capabilities |
| **Stride Custom** | stakeibc, epochs, records, icacallbacks, autopilot | Liquid staking implementation |

**Sources:** [app/app.go252-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L252-L331) [go.mod7-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L7-L49) Diagram 1

## Key Modules and Their Roles

### Module Initialization and Dependencies

### Core Module Responsibilities

**`x/stakeibc`** - The liquid staking engine ([x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)):

- Manages `HostZone` configurations (chain ID, connection ID, validators, redemption rates)
- Processes `MsgLiquidStake` and `MsgRedeemStake` transactions
- Orchestrates cross-chain operations via ICA
- Triggered by epochs to perform delegation, reward claiming, and unbonding

**`x/epochs`** - Time-based operation scheduler ([x/stakeibc/keeper/hooks.go16-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L17)):

- Defines epoch types: `STRIDE_EPOCH` (6h mainnet), `DAY_EPOCH` (24h mainnet), `MINT_EPOCH` (30m)
- Triggers `BeforeEpochStart` hooks in stakeibc
- Enables batched, predictable operations

**`x/records`** - Persistent state tracking ([x/records/keeper/epoch\_unbonding\_record.go17-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L17-L21)):

- Stores `DepositRecord` for pending deposits
- Stores `EpochUnbondingRecord` for unbonding tracking
- Stores `UserRedemptionRecord` for user claims
- Stores `LSMTokenDeposit` for Liquid Staking Module deposits

**`x/icacallbacks`** - Asynchronous callback registry:

- Registers callback handlers for ICA transaction responses
- Routes callbacks to appropriate modules (e.g., `DelegateCallback`, `UndelegateCallback`)

**`x/interchainquery`** - Cross-chain state queries ([x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214)):

- Submits ICQ requests with merkle proof verification
- Invokes registered callbacks with query results
- Handles query timeouts with configurable policies

**`x/autopilot`** - Automated liquid staking flows:

- Processes IBC transfer memos to automatically trigger liquid staking
- Enables seamless UX for users transferring tokens to Stride

**Sources:** [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36) [x/stakeibc/keeper/hooks.go16-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L99) [x/stakeibc/types/expected\_keepers.go1-70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L1-L70) [x/records/keeper/epoch\_unbonding\_record.go17-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L17-L21) [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214) Diagram 7

## Epoch-Driven Operations

Stride uses an epoch-based architecture where operations are triggered at regular intervals rather than on every block. The `BeforeEpochStart` hook in [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) coordinates all liquid staking operations:

**Configurable Intervals** (modulo arithmetic pattern in [x/stakeibc/keeper/hooks.go41-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L41-L77)):

- `redemptionRateInterval` - How often to update redemption rates (default: every epoch)
- `depositInterval` - How often to transfer deposits to host zones (default: every epoch)
- `delegationInterval` - How often to delegate on host chains (default: every epoch)
- `reinvestInterval` - How often to reinvest rewards (default: every epoch)

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [x/stakeibc/keeper/hooks.go16-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L17) Diagram 3

## Cross-Chain Communication Architecture

Stride communicates with host chains using two primary mechanisms: **Interchain Accounts (ICA)** for executing transactions and **Interchain Queries (ICQ)** for reading state.

### ICA Account Types

Each host zone maintains multiple ICA accounts for different purposes (defined in `HostZone` proto at [proto/stride/stakeibc/host\_zone.proto1-150](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L1-L150)):

| ICA Type | Field Name | Purpose |
| --- | --- | --- |
| **Delegation** | `delegation_ica_address` | Receives deposits, executes `MsgDelegate` |
| **Withdrawal** | `withdrawal_ica_address` | Claims staking rewards via `MsgWithdrawDelegatorReward` |
| **Redemption** | `redemption_ica_address` | Executes `MsgUndelegate`, transfers to users |
| **Fee** | `fee_ica_address` | Collects protocol fees |
| **Community Pool Deposit** | `community_pool_deposit_ica_address` | Special account for community pool operations |
| **Community Pool Return** | `community_pool_return_ica_address` | Returns community pool tokens |

### ICQ Verification Flow

The ICQ system at [x/interchainquery/keeper/msg\_server.go35-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L35-L112) verifies merkle proofs against IBC light client consensus states:

1. Query submitted with `SubmitICQRequest()` at [x/interchainquery/keeper/keeper.go52-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L87)
2. ICQ relayer emits query as event (end blocker at [x/interchainquery/keeper/abci.go15-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L15-L40))
3. Off-chain relayer queries host chain and submits `MsgSubmitQueryResponse`
4. Stride verifies merkle proof using `VerifyKeyProof()` at [x/interchainquery/keeper/msg\_server.go35-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L35-L112)
5. If valid, invokes registered callback at [x/interchainquery/keeper/msg\_server.go138-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L138-L166)

**Sources:** [app/app.go284](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L284-L284) [app/app.go310](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L310-L310) [proto/stride/stakeibc/host\_zone.proto1-150](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L1-L150) [x/interchainquery/keeper/keeper.go52-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L87) [x/interchainquery/keeper/msg\_server.go35-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L35-L112) [x/interchainquery/keeper/abci.go15-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L15-L40) Diagram 4

## Transaction Flow Examples

### Liquid Staking Transaction Path

### Redemption Transaction Path

**Sources:** [x/stakeibc/keeper/msg\_server.go1-1000](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L1000) [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96) [proto/stride/stakeibc/tx.proto1-400](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L1-L400) Diagram 2

## Upgrade System

Stride has undergone 30+ upgrades (v2 through v31), each with a dedicated upgrade handler registered in [app/upgrades.go65-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L485)

### Upgrade Handler Pattern

Each upgrade is defined in `app/upgrades/vX/upgrades.go` with:

- `UpgradeName` constant
- `CreateUpgradeHandler()` function
- Store migrations, parameter updates, data transformations

Example from [app/upgrades/v28/upgrades.go22-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L22-L46):

```
UpgradeName = "v28"
CreateUpgradeHandler returns upgradetypes.UpgradeHandler
  - Runs mm.RunMigrations() for consensus version bumps
  - Calls custom migration functions (e.g., UpdateRedemptionRateBounds)
  - Executes governance proposals (e.g., ExecuteProp262)
```

### Store Upgrades

The upgrade coordinator at [app/upgrades.go415-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L415-L485) handles store additions/deletions:

| Upgrade | Store Changes |
| --- | --- |
| v3 | Added: `claim` |
| v7 | Added: `ratelimit`, `autopilot` |
| v12 | Added: `consumer` (Interchain Security) |
| v19 | Added: `wasm`, `stakedym` |
| v23 | Added: `ibcwasm`, `airdrop` |
| v26 | Added: `icqoracle`, `strdburner`, `auction` |

**Sources:** [app/upgrades.go65-485](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L65-L485) [app/upgrades/v28/upgrades.go1-200](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L200) Diagram 6

## Testing Infrastructure

Stride provides three development environments:

### 1. LocalStride ([page 2.2](/2-2-running-localstride))

Two modes defined in build system:

- **Clean mode**: Fresh 2-node testnet
- **State-export mode**: Forks mainnet state using `testnetify.py`

### 2. DockerNet ([page 2.3](/2-3-running-dockernet))

Multi-chain environment with:

- 3x Stride nodes
- 3x Gaia, Juno, Osmosis, Evmos, dYdX, Noble nodes each
- Hermes relayer (ICQ support)
- 6x Go relayers (IBC connections)
- BATS integration tests ([dockernet/tests/integration\_tests.bats](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats))

### 3. Unit Tests

Helper at [app/apptesting/test\_helpers.go60-102](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L60-L102) provides:

- `AppTestHelper` struct with App, Ctx, TestAccs
- IBC testing support via `ibctesting.Coordinator`
- Mock ICA account generation

**Sources:** [app/apptesting/test\_helpers.go60-102](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L60-L102) Diagram 5

## CLI and Transaction Interface

All user-facing transactions are defined in [x/stakeibc/client/cli/tx.go32-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L61):

```
GetTxCmd() returns cobra.Command with subcommands:
  - CmdLiquidStake() - liquid-stake [amount] [hostDenom]
  - CmdRedeemStake() - redeem-stake [amount] [hostZoneID] [receiver]
  - CmdClaimUndelegatedTokens() - claim-undelegated-tokens [host-zone] [epoch] [receiver]
  - CmdRegisterHostZone() - register-host-zone [...params]
  - CmdAddValidators() - add-validators [host-zone] [validator-list-file]
  - CmdChangeValidatorWeight() - change-validator-weight [host-zone] [address] [weight]
  - ... (additional admin commands)
```

Message handlers implement the `Msg` service interface defined in [proto/stride/stakeibc/tx.proto14-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L14-L40) and processed by [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)

**Sources:** [x/stakeibc/client/cli/tx.go32-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L61) [proto/stride/stakeibc/tx.proto14-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L14-L40) [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)

## Module Versioning and Dependencies

Current version: **v31** (from [go.mod1](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L1))

Key dependencies:

- **Cosmos SDK**: v0.50.14 ([go.mod25](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L25-L25))
- **IBC Go**: v8.7.0 ([go.mod32](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L32-L32))
- **CosmWasm**: v0.54.0 ([go.mod20](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L20-L20))
- **Interchain Security**: v6.4.1 ([go.mod34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L34-L34))
- **CometBFT**: v0.38.21 ([go.mod22](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L22-L22))

Custom forks in [go.mod228-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L228-L249):

- `github.com/evmos/vesting` → Stride fork with additional account validation
- `github.com/spf13/cast` → Stride fork with extra error checking

**Sources:** [go.mod1-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L249)

## Navigating This Documentation

This documentation is organized into the following sections:

- **[Getting Started](/2-getting-started)** - Build, install, and run Stride locally

  - [Building and Installing](/2-1-building-and-installing)
  - [Running LocalStride](/2-2-running-localstride)
  - [Running DockerNet](/2-3-running-dockernet)
- **[Core Concepts](/3-core-concepts)** - Fundamental liquid staking concepts

  - [Liquid Staking Overview](/3-1-liquid-staking-overview)
  - [Host Zones](/3-2-host-zones)
  - [Epochs and Time-Based Operations](/3-3-epochs-and-time-based-operations)
  - [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds)
  - [Interchain Accounts (ICA)](/3-5-interchain-accounts-ica)
  - [Interchain Queries (ICQ)](/3-6-interchain-queries-icq)
- **[Architecture](/4-architecture)** - Detailed system architecture

  - [Application Structure](/4-1-application-structure)
  - [Module Overview](/4-2-module-overview)
  - [IBC Middleware Stack](/4-3-ibc-middleware-stack)
  - [Keeper Dependencies](/4-4-keeper-dependencies)
  - [Transaction Processing](/4-5-transaction-processing)
- **[StakeIBC Module](/5-stakeibc-module)** - Core liquid staking implementation

  - [Liquid Staking Flow](/5-1-liquid-staking-flow)
  - [LSM Liquid Staking](/5-2-lsm-liquid-staking)
  - [Redemption and Claiming](/5-3-redemption-and-claiming)
  - [Validator Management](/5-4-validator-management)
  - [Epoch-Driven Operations](/5-5-epoch-driven-operations)
  - [ICA Callback System](/5-6-ica-callback-system)
  - [Trade Routes](/5-7-trade-routes)
  - [Autopilot Module](/5-8-autopilot-module)
- **[Development and Testing](/6-development-and-testing)** - Developer workflows

  - [Build System](/6-1-build-system)
  - [Testing Infrastructure](/6-2-testing-infrastructure)
  - [DockerNet Integration Tests](/6-3-dockernet-integration-tests)
  - [State-Export Testing](/6-4-state-export-testing)
  - [CI/CD Pipeline](/6-5-cicd-pipeline)
- **[Upgrades and Maintenance](/7-upgrades-and-maintenance)** - Chain upgrades

  - [Upgrade System](/7-1-upgrade-system)
  - [Writing Upgrade Handlers](/7-2-writing-upgrade-handlers)
  - [Testing Upgrades](/7-3-testing-upgrades)
  - [Version Management](/7-4-version-management)
- **[Reference](/8-reference)** - Complete API reference

  - [CLI Commands](/8-1-cli-commands)
  - [Module Parameters](/8-2-module-parameters)
  - [Error Types](/8-3-error-types)
  - [Data Structures](/8-4-data-structures)
  - [External Dependencies](/8-5-external-dependencies)

**Sources:** Table of contents JSON structure
