# Epochs and Time-Based Operations

Relevant source files

- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This document explains how Stride uses epochs to batch and trigger time-based operations across the liquid staking system. Epochs provide predictable boundaries for operations like delegation, reward claiming, unbonding, and redemption rate updates. This architecture enables efficient batching of cross-chain operations and deterministic execution timing.

For information about the specific operations triggered during epochs (such as delegation and reward reinvestment), see [Epoch-Driven Operations](/5-5-epoch-driven-operations). For details on how ICA callbacks work after epoch-triggered operations complete, see [ICA Callback System](/5-6-ica-callback-system).

## Epoch Types

Stride defines three distinct epoch types, each serving different operational purposes. The epoch durations vary between mainnet and development environments to facilitate testing.

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### Epoch Duration Configuration

| Epoch Type | Mainnet Duration | Dockernet Duration | Primary Purpose |
| --- | --- | --- | --- |
| `DAY_EPOCH` | 24 hours | 120 seconds | Unbonding lifecycle management |
| `STRIDE_EPOCH` | 6 hours | 20 seconds | Core liquid staking operations |
| `MINT_EPOCH` | 30 minutes | 30 minutes | Reward token auctions |

The shorter dockernet durations enable rapid integration testing while maintaining the same operation logic as mainnet.

**Sources:** [x/stakeibc/keeper/hooks.go16-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L99)

## Epoch Tracker System

Each epoch type maintains an `EpochTracker` that stores the current epoch number, duration, and timing information. The epoch tracker is updated at the beginning of each epoch through the `UpdateEpochTracker` function.

The epoch tracker serves two critical functions:

1. **Operation Sequencing**: The epoch number determines which operations execute via modulo arithmetic
2. **Timeout Calculation**: The `NextEpochStartTime` is used to calculate ICA transaction timeouts with a buffer

**Sources:** [x/stakeibc/keeper/hooks.go22-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L22-L26) [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)

## Epoch Hook System

The stakeibc module implements the `epochstypes.EpochHooks` interface to receive callbacks when epochs start and end. The hook registration occurs during module initialization.

The `BeforeEpochStart` hook is where all epoch-triggered operations execute. The `AfterEpochEnd` hook is currently unused but available for future functionality.

**Sources:** [x/stakeibc/keeper/hooks.go18-125](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L125)

### Hook Implementation Structure

The hooks are implemented through a wrapper struct that satisfies the `epochstypes.EpochHooks` interface:

**Sources:** [x/stakeibc/keeper/hooks.go104-125](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L104-L125)

## STRIDE\_EPOCH Operations

The STRIDE\_EPOCH is the workhorse of the liquid staking system, executing the majority of cross-chain operations. Operations are controlled by interval parameters that use modulo arithmetic for flexible scheduling.

**Sources:** [x/stakeibc/keeper/hooks.go38-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L38-L95)

### Always-Executed Operations

These operations run at the beginning of every STRIDE\_EPOCH regardless of epoch number:

| Operation | Function | Purpose |
| --- | --- | --- |
| **Claim Rewards** | `ClaimAccruedStakingRewards` | Submit ICA transactions to claim staking rewards on all host zones |
| **Create Deposit Records** | `CreateDepositRecordsForEpoch` | Create new deposit records for the current epoch to track incoming deposits |
| **Set Withdrawal Address** | `SetWithdrawalAddress` | Ensure withdrawal addresses are configured correctly on host zones |
| **Sweep Unbonded** | `SweepUnbondedTokensAllHostZones` | Check for completed unbondings and transfer tokens to redemption accounts |
| **Transfer Rewards** | `TransferAllRewardTokens` | Transfer reward tokens according to configured trade routes |

**Sources:** [x/stakeibc/keeper/hooks.go46-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L46-L94)

### Interval-Controlled Operations

These operations execute based on modulo arithmetic: `epochNumber % interval == 0`. This provides fine-grained control over operation frequency without creating new epoch types.

#### Interval Parameters

| Parameter | Default Value | Purpose |
| --- | --- | --- |
| `depositInterval` | 1 | Transfer deposits from controller to delegation accounts |
| `delegationInterval` | 1 | Delegate tokens to validators on host zones |
| `reinvestInterval` | 1 | Reinvest claimed rewards into staked positions |
| `redemptionRateInterval` | 1 | Update redemption rates for all host zones |

All default values are 1, meaning these operations execute every STRIDE\_EPOCH by default. These can be adjusted via governance to reduce operation frequency if needed.

**Sources:** [x/stakeibc/types/params.go11-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L17) [x/stakeibc/keeper/hooks.go41-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L41-L74)

### Rebalancing Special Case

The rebalancing operation uses a hardcoded interval defined by the constant `StrideEpochsPerDayEpoch = 4`. This ensures rebalancing happens once per day on mainnet (every 4 \* 6 hours = 24 hours).

The rebalancing is deliberately scheduled to avoid overlapping with DAY\_EPOCH operations. On mainnet, the stride epoch overlaps with the day epoch when `epochNumber % 4 == 1`, so rebalancing triggers when `epochNumber % 4 == 0` (the epoch before unbonding).

**Sources:** [x/stakeibc/keeper/hooks.go16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L16) [x/stakeibc/keeper/hooks.go76-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L76-L83)

## DAY\_EPOCH Operations

The DAY\_EPOCH (24 hours on mainnet) manages the unbonding lifecycle across all host zones. Unbonding requires coordination of multiple records and state transitions.

**Sources:** [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

### Epoch Unbonding Records

Each DAY\_EPOCH creates a new `EpochUnbondingRecord` that tracks unbonding operations across all host zones for that epoch. The record structure supports parallel unbonding across multiple chains:

The `HostZoneUnbonding` status field tracks the progression through the unbonding lifecycle, from initiation through claiming.

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go16-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L16-L160)

### Unbonding Lifecycle States

The unbonding process progresses through multiple states over time:

| State | Description | Trigger |
| --- | --- | --- |
| `UNBONDING_NOT_STARTED` | Initial state when record is created | Record creation |
| `UNBONDING_IN_PROGRESS` | Undelegation ICA transaction submitted | `InitiateAllHostZoneUnbondings` |
| `UNBONDING_COMPLETE` | Undelegation period finished | Callback after unbonding period |
| `EXIT_TRANSFER_IN_PROGRESS` | Transferring tokens to redemption account | `SweepUnbondedTokensAllHostZones` |
| `EXIT_TRANSFER_COMPLETE` | Tokens in redemption account | Transfer callback |
| `CLAIMABLE` | Ready for users to claim | State transition |

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go142-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L142-L160)

## MINT\_EPOCH Operations

The MINT\_EPOCH (30 minutes on all networks) handles the auction of accumulated reward tokens in the reward collector account.

This operation is simpler than the other epoch types and has a single focused responsibility: converting accumulated reward tokens into native tokens through automated auctions.

**Sources:** [x/stakeibc/keeper/hooks.go96-98](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L96-L98)

## Interval Parameter Management

The interval parameters that control operation frequency are stored in the stakeibc module's parameter store and can be modified through governance proposals.

### Parameter Definitions

**Sources:** [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50)

### Parameter Validation Rules

Each interval parameter must satisfy validation constraints:

| Parameter | Constraint | Validation Function |
| --- | --- | --- |
| All intervals | Must be positive (> 0) | `isPositive` |
| `BufferSize` | Must be positive, typically 5 (20% of epoch) | `isPositive` |
| `IcaTimeoutNanos` | Must be positive | `isPositive` |

The parameters undergo validation both when the module initializes and when governance proposals attempt to update them.

**Sources:** [x/stakeibc/types/params.go200-284](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L200-L284)

### Retrieving Interval Parameters in Code

Operations retrieve their interval parameters at the start of each STRIDE\_EPOCH:

**Sources:** [x/stakeibc/keeper/hooks.go40-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L40-L44)

## ICA Timeout Management with Epochs

Epoch timing directly influences ICA transaction timeout calculation. The timeout must be set before the next epoch begins to avoid operations spanning multiple epochs.

### Timeout Calculation Formula

```
ICA Timeout = NextEpochStartTime - BufferSize
BufferSize = EpochDuration / BufferSizeParam
BufferSizeParam = 5 (default, meaning 20% buffer)
```

The buffer prevents ICA transactions from timing out due to network delays or block production variance.

### Timeout Validation

The timeout calculation includes several safety checks:

1. **Epoch tracker exists**: The specified epoch type must have a valid tracker
2. **Buffer size valid**: Buffer size must not exceed the epoch duration
3. **Positive timeout**: The calculated timeout must be positive

If any validation fails, the operation returns an error and the ICA transaction is not submitted.

**Sources:** [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)

### Example Timeout Scenarios

**Mainnet STRIDE\_EPOCH (6 hours = 21,600 seconds):**

- Epoch duration: 21,600,000,000,000 nanoseconds
- Buffer size (20%): 4,320,000,000,000 nanoseconds
- If next epoch starts at: T + 21,600,000,000,000
- ICA timeout set to: T + 17,280,000,000,000

**Dockernet STRIDE\_EPOCH (20 seconds):**

- Epoch duration: 20,000,000,000 nanoseconds
- Buffer size (20%): 4,000,000,000 nanoseconds
- If next epoch starts at: T + 20,000,000,000
- ICA timeout set to: T + 16,000,000,000

The shorter dockernet epochs require more precise timeout management but follow the same calculation logic.

**Sources:** [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134) [x/stakeibc/types/params.go21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L21-L21)

## Interchain Query Timeout Management

While ICA transactions use epoch-based timeouts, Interchain Queries (ICQ) use a different timeout mechanism based on a configured duration relative to submission time.

### ICQ Timeout Policies

Each query can specify how timeouts should be handled:

| Policy | Behavior | Use Case |
| --- | --- | --- |
| `REJECT_QUERY_RESPONSE` | Discard the query, no retry | Non-critical queries |
| `RETRY_QUERY_REQUEST` | Resubmit query with new timeout | Important queries that should eventually succeed |
| `EXECUTE_QUERY_CALLBACK` | Execute callback even though timed out | Queries where stale data is acceptable |

The timeout policy allows different queries to have different reliability requirements based on their criticality.

**Sources:** [x/interchainquery/keeper/msg\_server.go114-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L114-L135) [x/interchainquery/keeper/keeper.go52-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L87)

### ICQ Query Lifecycle

**Sources:** [x/interchainquery/keeper/keeper.go52-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L103) [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214) [x/interchainquery/keeper/abci.go14-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L14-L49)

## Summary

Stride's epoch system provides a deterministic and efficient framework for time-based operations:

- **Three epoch types** serve distinct purposes: DAY\_EPOCH for unbonding, STRIDE\_EPOCH for liquid staking operations, MINT\_EPOCH for reward auctions
- **Interval parameters** with modulo arithmetic enable flexible operation scheduling without new epoch types
- **Epoch trackers** maintain timing information used for both operation sequencing and ICA timeout calculation
- **Hook system** provides clean integration points for epoch-triggered operations
- **Timeout management** ensures operations complete within epoch boundaries using calculated buffers

This architecture enables Stride to batch cross-chain operations efficiently while maintaining predictable execution timing across multiple host zones.

**Sources:** [x/stakeibc/keeper/hooks.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L183) [x/stakeibc/types/params.go1-292](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L1-L292) [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)
