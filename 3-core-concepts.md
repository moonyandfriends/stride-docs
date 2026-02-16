# Core Concepts

Relevant source files

- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This page introduces the fundamental architectural concepts required to understand Stride's liquid staking system. It provides a high-level overview of how Stride coordinates cross-chain staking operations using Cosmos SDK modules and IBC protocols.

For detailed implementation of specific liquid staking flows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For epoch-driven operation details, see [Epoch-Driven Operations](/5-5-epoch-driven-operations). For testing and development setup, see [Getting Started](/2-getting-started).

## Architectural Overview

Stride implements liquid staking by coordinating several key concepts that work together to enable cross-chain delegation and token management:

**Sources:** [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go) [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48) [x/stakeibc/keeper/host\_zone.go23-42](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L23-L42)

## Host Zones

A **Host Zone** represents a remote blockchain where Stride performs liquid staking operations. Each host zone is registered with connection details, ICA addresses, and validator sets.

### Host Zone Data Structure

| Field | Type | Purpose |
| --- | --- | --- |
| `ChainId` | `string` | Unique identifier (e.g., "cosmoshub-4") |
| `ConnectionId` | `string` | IBC connection ID |
| `HostDenom` | `string` | Native token denomination (e.g., "uatom") |
| `IbcDenom` | `string` | IBC-transferred token denom on Stride |
| `RedemptionRate` | `Dec` | Current stToken:native exchange rate |
| `DelegationIcaAddress` | `string` | ICA for delegation operations |
| `WithdrawalIcaAddress` | `string` | ICA for reward withdrawal |
| `RedemptionIcaAddress` | `string` | ICA for undelegation operations |
| `FeeIcaAddress` | `string` | ICA for fee collection |
| `Validators` | `[]*Validator` | Set of validators with weights |
| `Halted` | `bool` | Emergency stop flag |

The `Keeper` manages host zones through these key functions:

**Sources:** [x/stakeibc/keeper/host\_zone.go23-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L23-L84) [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)

## Epochs and Time-Based Operations

Stride uses **epochs** as discrete time boundaries that trigger batched operations. This design enables predictable, gas-efficient execution of liquid staking operations across multiple chains.

### Epoch Types

| Epoch Type | Mainnet Duration | Testnet Duration | Purpose |
| --- | --- | --- | --- |
| `STRIDE_EPOCH` | 6 hours | 20 seconds | Deposit processing, delegation, rewards |
| `DAY_EPOCH` | 24 hours | 120 seconds | Unbonding initiation, record cleanup |
| `MINT_EPOCH` | 30 minutes | N/A | Reward token auctions |

### Epoch Hook System

The `BeforeEpochStart` hook in the `stakeibc` module triggers operations when epochs begin:

The modulo-based scheduling (e.g., `epochNumber % depositInterval == 0`) allows fine-grained control over operation frequency using configurable interval parameters.

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [x/stakeibc/types/params.go10-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L49)

## Interchain Accounts (ICA)

**Interchain Accounts** enable Stride to control accounts on remote chains via IBC messages. Each host zone has multiple ICA addresses, each with a specific purpose:

### ICA Account Types

### ICA Transaction Flow

1. **Stride submits ICA transaction**: `SubmitICATx()` or `SubmitICATxWithoutCallback()`
2. **IBC packet sent**: ICA controller serializes messages into IBC packet
3. **Host executes transaction**: ICA host module executes messages on behalf of ICA account
4. **Acknowledgment returned**: Success/error acknowledgment sent back via IBC
5. **Callback executed**: If callback registered, `ICACallbacksKeeper` invokes callback handler

The `Keeper` structure stores references to the ICA controller:

```
type Keeper struct {
    ICAControllerKeeper icacontrollerkeeper.Keeper
    ICACallbacksKeeper  icacallbackskeeper.Keeper
    // ... other keepers
}
```

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48) [x/icacallbacks/keeper](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper) [app/app.go ICA module setup](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go ICA module setup)

## Interchain Queries (ICQ)

**Interchain Queries** enable Stride to read state from remote chains with cryptographic proof verification. This is critical for obtaining validator information, account balances, and delegation amounts.

### ICQ Query Flow

### Query Validation and Proof Verification

The `VerifyKeyProof` function ensures query responses are trustworthy:

1. **Retrieve consensus state**: Get IBC light client state at proof height
2. **Validate proof height**: Ensure proof is newer than query submission
3. **Verify merkle proof**: Check proof against consensus state root
4. **Return verified data**: Only pass verified data to callbacks

Query structure includes timeout handling:

| Timeout Policy | Behavior |
| --- | --- |
| `REJECT_QUERY_RESPONSE` | Ignore the query, no retry |
| `RETRY_QUERY_REQUEST` | Re-submit query with new ID |
| `EXECUTE_QUERY_CALLBACK` | Execute callback with empty result |

**Sources:** [x/interchainquery/keeper/msg\_server.go34-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L34-L112) [x/interchainquery/keeper/keeper.go52-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L103) [x/interchainquery/keeper/abci.go14-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L14-L49)

## Redemption Rate and Safety Bounds

The **redemption rate** is the exchange rate between stTokens and native tokens. It increases over time as staking rewards accrue.

### Redemption Rate Formula

```
redemption_rate = total_native_tokens / total_sttoken_supply
```

Where:

- `total_native_tokens` = delegated + undelegating + available on host
- `total_sttoken_supply` = all minted stTokens in circulation

### Safety Bounds System

Stride implements two layers of safety bounds to protect against exploits:

The keeper provides functions to retrieve these bounds:

- `GetOuterSafetyBounds(ctx, zone)`: Returns global min/max thresholds
- `GetInnerSafetyBounds(ctx, zone)`: Returns more restrictive per-zone thresholds

If redemption rate moves outside inner bounds, the host zone is automatically halted to prevent further operations until manual intervention.

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [x/stakeibc/types/params.go10-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L49) [x/stakeibc/types/errors.go35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L35-L35)

## Records Module

The **records module** tracks the state of deposits, unbondings, and redemptions throughout their lifecycle. It provides persistence for multi-epoch operations.

### Record Types

### Epoch Unbonding Record Lifecycle

1. **Creation**: `CreateEpochUnbondingRecord()` during `DAY_EPOCH`
2. **Population**: Users redeeming stTokens add to the record
3. **Unbonding initiated**: `InitiateAllHostZoneUnbondings()` triggers ICA undelegations
4. **Status tracking**: Record progresses through states (UNBONDING\_QUEUE → UNBONDING\_IN\_PROGRESS → CLAIMABLE → CLAIMED)
5. **Cleanup**: Old records removed by `CleanupEpochUnbondingRecords()`

The records keeper provides status update functions:

- `SetHostZoneUnbondingStatus()`: Updates status across multiple epoch records
- `GetHostZoneUnbondingByChainId()`: Retrieves specific host zone unbonding
- `AddHostZoneToEpochUnbondingRecord()`: Adds or updates host zone unbonding

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go16-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L16-L160) [x/records/types](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/types)

## Module Parameters

The `stakeibc` module uses configurable parameters to control operation frequency and safety thresholds:

### Key Parameters

| Parameter | Default | Purpose |
| --- | --- | --- |
| `DepositInterval` | 1 epoch | Frequency of deposit transfers |
| `DelegateInterval` | 1 epoch | Frequency of delegations |
| `ReinvestInterval` | 1 epoch | Frequency of reward reinvestment |
| `RedemptionRateInterval` | 1 epoch | Frequency of redemption rate updates |
| `StrideCommission` | 10% | Protocol fee on staking rewards |
| `BufferSize` | 5 | ICA timeout buffer (1/5 of epoch) |
| `DefaultMinRedemptionRateThreshold` | 90 | Min redemption rate (as percentage) |
| `DefaultMaxRedemptionRateThreshold` | 150 | Max redemption rate (as percentage) |
| `ValidatorWeightCap` | 10% | Max weight for single validator |

Parameters are accessed via `k.GetParam(ctx, types.KeyParameterName)` and used in epoch hooks to determine which operations to execute.

**Sources:** [x/stakeibc/types/params.go10-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L96) [x/stakeibc/types/params.pb.go28-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L28-L46)

## System Integration

These core concepts work together to enable the complete liquid staking flow:

This integration demonstrates how epochs coordinate asynchronous operations, ICA/ICQ enable cross-chain control, host zones define operational parameters, and records track multi-step state transitions.

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go) [x/records/keeper](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper)
