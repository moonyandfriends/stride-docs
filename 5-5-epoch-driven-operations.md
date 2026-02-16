# Epoch-Driven Operations

Relevant source files

- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/rebalance.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go)

## Purpose and Scope

This document describes Stride's epoch-driven operation system, which batches and schedules liquid staking operations at predictable time intervals. Epochs are time-based triggers that execute critical operations such as delegation, reward claiming, unbonding, and redemption processing across all host zones.

For information about the liquid staking lifecycle itself, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For details on ICA callback handling after epoch operations complete, see [ICA Callback System](/5-6-ica-callback-system). For validator weight distribution and rebalancing specifics, see [Validator Management](/5-4-validator-management).

**Sources:** [x/stakeibc/keeper/hooks.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L183)

---

## Overview

Stride uses three distinct epoch types to orchestrate liquid staking operations:

| Epoch Type | Mainnet Duration | Dockernet Duration | Primary Purpose |
| --- | --- | --- | --- |
| `DAY_EPOCH` | 24 hours | 120 seconds | Unbonding lifecycle management |
| `STRIDE_EPOCH` | 6 hours | 20 seconds | Delegation, rewards, transfers |
| `MINT_EPOCH` | 30 minutes | N/A | Reward token auctions |

The epoch module emits epoch events at these intervals, and the `stakeibc` module registers hooks to execute operations when each epoch starts. This batching approach enables predictable, gas-efficient operations across multiple host chains.

**Sources:** [x/stakeibc/keeper/hooks.go16-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L99)

---

## Epoch Hook Architecture

**Sources:** [x/stakeibc/keeper/hooks.go18-125](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L125)

---

## Epoch Tracker System

Before executing operations, the `BeforeEpochStart` hook updates the epoch tracker for the given epoch type. The epoch tracker maintains a running counter of how many times each epoch has occurred.

The returned `epochNumber` is used throughout the hook to determine which interval-based operations should run using modulo arithmetic (e.g., `epochNumber % redemptionRateInterval == 0`).

**Sources:** [x/stakeibc/keeper/hooks.go22-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L22-L26)

---

## DAY\_EPOCH Operations

The `DAY_EPOCH` runs once per day on mainnet (every 120 seconds on dockernet) and manages the unbonding lifecycle. All operations run unconditionally on every day epoch.

### Operation Details

| Operation | Function | Purpose |
| --- | --- | --- |
| **Initiate Unbondings** | `InitiateAllHostZoneUnbondings()` | Processes user redemption records, aggregates them by host zone, and submits ICA undelegation messages to each host chain |
| **Cleanup Records** | `CleanupEpochUnbondingRecords()` | Removes epoch unbonding records that have completed their unbonding period and tokens have been transferred |
| **Create Record** | `CreateEpochUnbondingRecord()` | Creates an empty epoch unbonding record for the current epoch to collect new redemptions |

**Sources:** [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

---

## STRIDE\_EPOCH Operations

The `STRIDE_EPOCH` runs every 6 hours on mainnet (every 20 seconds on dockernet) and handles the majority of liquid staking operations. Operations are divided into **always-run** and **interval-based** categories.

### Always-Run Operations

These operations execute on every stride epoch regardless of the epoch number:

**Sources:** [x/stakeibc/keeper/hooks.go46-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L46-L94)

### Interval-Based Operations

These operations only execute when `epochNumber % interval == 0`. The intervals are configurable module parameters:

**Default Interval Values:**

| Parameter | Default Value | Meaning |
| --- | --- | --- |
| `redemptionRateInterval` | 1 | Every stride epoch |
| `depositInterval` | 1 | Every stride epoch |
| `delegateInterval` | 1 | Every stride epoch |
| `reinvestInterval` | 1 | Every stride epoch |
| `StrideEpochsPerDayEpoch` | 4 | Every 4 stride epochs |

The modulo-based scheduling allows fine-grained control over operation frequency without creating new epoch types. For example, setting `depositInterval = 2` would only transfer deposits every other stride epoch (every 12 hours on mainnet).

**Sources:** [x/stakeibc/keeper/hooks.go40-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L40-L94)

### Rebalancing Coordination

The rebalancing operation has special timing constraints defined by the constant `StrideEpochsPerDayEpoch = 4`:

On mainnet, the stride epoch overlaps with the day epoch when `epochNumber % 4 == 1`. Rebalancing triggers when `epochNumber % 4 == 0` (the epoch before unbonding) to avoid redelegation failures caused by concurrent unbonding operations.

**Sources:** [x/stakeibc/keeper/hooks.go76-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L76-L83) [x/stakeibc/keeper/rebalance.go33-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L33-L59)

---

## MINT\_EPOCH Operations

The `MINT_EPOCH` runs every 30 minutes and handles reward token auctions:

This epoch type is used less frequently and primarily for the reward token conversion mechanism.

**Sources:** [x/stakeibc/keeper/hooks.go96-98](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L96-L98)

---

## Operation Execution Flow

Each epoch operation follows a similar pattern of iterating over active host zones and submitting ICA transactions:

**Sources:** [x/stakeibc/keeper/hooks.go128-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L128-L153)

---

## Detailed Operation Breakdown

### SetWithdrawalAddress

Ensures that staking rewards on each host chain are sent to the withdrawal ICA account:

**Sources:** [x/stakeibc/keeper/hooks.go128-139](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L128-L139)

### ClaimAccruedStakingRewards

Withdraws accumulated staking rewards from each validator on each host chain:

**Sources:** [x/stakeibc/keeper/hooks.go142-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L142-L153)

### UpdateRedemptionRates

Calculates the new redemption rate for each host zone based on current delegations and stToken supply:

```
redemptionRate = totalDelegation / stTokenSupply
```

This rate increases over time as staking rewards compound, allowing stToken holders to redeem more native tokens than they originally deposited.

**Sources:** [x/stakeibc/keeper/hooks.go57-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L57-L59)

### TransferExistingDepositsToHostZones

Transfers accumulated deposits from the Stride chain to each host zone's delegation ICA account via IBC:

**Sources:** [x/stakeibc/keeper/hooks.go62-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L62-L64)

### StakeExistingDepositsOnHostZones

Delegates transferred tokens to validators according to their weights:

**Sources:** [x/stakeibc/keeper/hooks.go67-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L67-L69)

### ReinvestRewards

Re-delegates claimed staking rewards to compound returns:

**Sources:** [x/stakeibc/keeper/hooks.go72-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L72-L74)

### RebalanceAllHostZones

Rebalances validator delegations to match target weights after LSM liquid stakes or validator weight changes:

**Key Constraints:**

- Can only run once per unbonding period to avoid redelegation conflicts
- Skips host zones where `dayEpochNumber % (unbondingPeriod + 1) != 0`
- The `+1` prevents race conditions when redelegations haven't fully completed

The rebalancing algorithm pairs surplus validators (having too much stake) with deficit validators (having too little stake) and generates redelegation messages to equalize them according to their target weights.

**Sources:** [x/stakeibc/keeper/hooks.go81-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L81-L83) [x/stakeibc/keeper/rebalance.go19-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L19-L267)

### SweepUnbondedTokensAllHostZones

Checks previous epoch unbonding records to see if unbonding periods have completed, then transfers tokens from the delegation ICA to the redemption ICA:

**Sources:** [x/stakeibc/keeper/hooks.go87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L87-L87)

### TransferAllRewardTokens

Executes trade route transfers to move reward tokens through swap chains and back to Stride:

**Sources:** [x/stakeibc/keeper/hooks.go94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L94-L94)

---

## Integration with ICA Callbacks

Most epoch operations submit ICA transactions with registered callbacks. When the ICA transaction completes, the callback updates state and handles success/failure:

**Callback Types Used in Epoch Operations:**

| Operation | Callback ID | Purpose |
| --- | --- | --- |
| StakeExistingDepositsOnHostZones | `delegate` | Update deposit records and validator delegations |
| ReinvestRewards | `reinvest` | Update validator delegations with reinvested amounts |
| RebalanceAllHostZones | `rebalance` | Clear delegation changes in progress flags |
| ClaimAccruedStakingRewards | `claimreward` | Log completion (no state changes) |
| SweepUnbondedTokens | `redemption` | Mark tokens as transferred to redemption ICA |

For detailed callback implementations, see [ICA Callbacks Module](/5-6-ica-callback-system).

**Sources:** [x/stakeibc/keeper/hooks.go46-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L46-L94)

---

## Error Handling

All epoch operations include error handling that logs failures without halting the epoch processing:

This design ensures that a failure on one host zone doesn't prevent operations from executing on other host zones. The relayer will retry failed ICA transactions based on the configured timeout and retry policies.

**Sources:** [x/stakeibc/keeper/hooks.go133-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L133-L153)

---

## Timing Configuration Summary

| Environment | DAY\_EPOCH | STRIDE\_EPOCH | Operations per Day |
| --- | --- | --- | --- |
| **Mainnet** | 24 hours | 6 hours | 4 stride epochs, 1 day epoch |
| **Dockernet** | 120 seconds | 20 seconds | 6 stride epochs, 1 day epoch |

On mainnet, this results in:

- **4 stride epochs per day** (every 6 hours)
- **1 day epoch per day** (every 24 hours)
- Redemption rate updates: 4 times per day (default interval = 1)
- Delegations: 4 times per day (default interval = 1)
- Rebalancing: 1 time per day (when epochNumber % 4 == 0 and unbonding period conditions met)

**Sources:** [x/stakeibc/keeper/hooks.go16-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L99)

---

## Key Code Entities

| Entity | Location | Purpose |
| --- | --- | --- |
| `Keeper.BeforeEpochStart` | [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) | Main epoch hook entry point |
| `Hooks` struct | [x/stakeibc/keeper/hooks.go104-125](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L104-L125) | Implements `epochstypes.EpochHooks` interface |
| `StrideEpochsPerDayEpoch` | [x/stakeibc/keeper/hooks.go16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L16) | Constant defining rebalance frequency |
| `UpdateEpochTracker` | Referenced in hooks.go:22 | Increments epoch counter |
| `ClaimAccruedStakingRewards` | [x/stakeibc/keeper/hooks.go142-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L142-L153) | Withdraws rewards on all host zones |
| `RebalanceAllHostZones` | [x/stakeibc/keeper/rebalance.go33-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L33-L59) | Rebalances validator weights |

**Sources:** [x/stakeibc/keeper/hooks.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L183) [x/stakeibc/keeper/rebalance.go1-268](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L1-L268)
