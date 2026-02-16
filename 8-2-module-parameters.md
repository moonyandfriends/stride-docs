# Module Parameters

Relevant source files

- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

This page documents all configurable parameters for the `stakeibc` module. These parameters control timing intervals for epoch-driven operations, safety bounds for redemption rates, timeout values for cross-chain operations, and various operational limits.

For information about how these parameters are used in epoch-triggered operations, see [Epoch-Driven Operations](/5-5-epoch-driven-operations). For details on redemption rate safety bounds, see [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds).

## Parameter Overview

The `stakeibc` module defines 16 configurable parameters that control various aspects of the liquid staking system. All parameters are stored as `uint64` values and are managed through the Cosmos SDK params module.

Sources: [x/stakeibc/types/params.go10-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L50)

## Complete Parameter Reference

The following table lists all parameters with their default values, units, and validation constraints:

| Parameter | Default Value | Unit | Description | Validation Rule |
| --- | --- | --- | --- | --- |
| `deposit_interval` | 1 | epochs | Frequency of deposit transfers to host zones | Must be > 0 |
| `delegate_interval` | 1 | epochs | Frequency of delegation operations on host chains | Must be > 0 |
| `reinvest_interval` | 1 | epochs | Frequency of reward reinvestment | Must be > 0 |
| `rewards_interval` | 1 | epochs | Frequency of reward claiming | Must be > 0 |
| `redemption_rate_interval` | 1 | epochs | Frequency of redemption rate updates | Must be > 0 |
| `stride_commission` | 10 | percentage (÷100) | Stride protocol commission rate | Must be ≤ 100 (i.e., ≤ 100%) |
| `ica_timeout_nanos` | 600000000000 | nanoseconds | Timeout for ICA transactions (10 min) | Must be > 0 |
| `buffer_size` | 5 | divisor | Epoch timeout buffer (1/5 = 20%) | Must be > 0 |
| `ibc_timeout_blocks` | 300 | blocks | IBC transfer timeout (~30 min) | Must be > 0 |
| `fee_transfer_timeout_nanos` | 1800000000000 | nanoseconds | Fee transfer timeout (30 min) | Must be ≥ 10 min and ≤ 1 hour |
| `max_stake_ica_calls_per_epoch` | 100 | count | Maximum ICA calls per epoch | Must be > 0 |
| `default_min_redemption_rate_threshold` | 90 | percentage (÷100) | Default minimum redemption rate (0.90) | Must be ≥ 75 (i.e., ≥ 0.75) |
| `default_max_redemption_rate_threshold` | 150 | percentage (÷100) | Default maximum redemption rate (1.50) | Must be ≤ 1000 (i.e., ≤ 10.0) |
| `ibc_transfer_timeout_nanos` | 1800000000000 | nanoseconds | IBC transfer timeout (30 min) | Must be ≥ 10 min and ≤ 1 hour |
| `validator_slash_query_threshold` | 1 | percentage | TVL threshold to trigger slash query | Must be > 0 |
| `validator_weight_cap` | 10 | percentage | Maximum weight for a single validator | Must be > 0 and ≤ 100 |

Sources: [x/stakeibc/types/params.go10-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L50) [x/stakeibc/types/params.pb.go28-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L28-L46)

## Parameter Categories and Usage

Sources: [x/stakeibc/types/params.go10-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L96)

## Timing Parameters

Timing parameters control the frequency of epoch-driven operations. All timing intervals are measured in **STRIDE epochs**, not blocks. The default value of 1 means the operation executes every STRIDE epoch.

### deposit\_interval

- **Default**: 1 epoch
- **Purpose**: Controls how frequently deposit records are transferred from Stride to host zones via ICA
- **Usage**: Used in modulo arithmetic during epoch hooks: `epochNumber % depositInterval`
- **Validation**: Must be a positive integer

### delegate\_interval

- **Default**: 1 epoch
- **Purpose**: Controls how frequently delegations are submitted to host zone validators
- **Usage**: Used in modulo arithmetic during epoch hooks: `epochNumber % delegateInterval`
- **Validation**: Must be a positive integer

### reinvest\_interval

- **Default**: 1 epoch
- **Purpose**: Controls how frequently claimed rewards are re-delegated (compounded)
- **Usage**: Used in modulo arithmetic during epoch hooks: `epochNumber % reinvestInterval`
- **Validation**: Must be a positive integer

### rewards\_interval

- **Default**: 1 epoch
- **Purpose**: Controls how frequently rewards are claimed from host zones
- **Usage**: Used in modulo arithmetic during epoch hooks: `epochNumber % rewardsInterval`
- **Validation**: Must be a positive integer

### redemption\_rate\_interval

- **Default**: 1 epoch
- **Purpose**: Controls how frequently redemption rates are recalculated
- **Usage**: Used in modulo arithmetic during epoch hooks: `epochNumber % redemptionRateInterval`
- **Validation**: Must be a positive integer

Sources: [x/stakeibc/types/params.go12-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L12-L17) [x/stakeibc/types/params.go123-126](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L123-L126)

## Timeout Parameters

Timeout parameters define how long the system waits for cross-chain operations to complete before considering them failed.

Sources: [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)

### ica\_timeout\_nanos

- **Default**: 600000000000 (10 minutes)
- **Purpose**: Base timeout value for ICA transactions (not directly used; actual timeout is calculated dynamically)
- **Validation**: Must be a positive integer
- **Note**: Actual ICA timeout is calculated based on epoch timing using `GetICATimeoutNanos()` function

### buffer\_size

- **Default**: 5 (represents 1/5 = 20% of epoch duration)
- **Purpose**: Defines the buffer before epoch end when ICA transactions should timeout
- **Usage**: Timeout is calculated as: `nextEpochStartTime - (epochDuration / bufferSize)`
- **Validation**: Must be a positive integer, must be less than epoch duration

### ibc\_timeout\_blocks

- **Default**: 300 blocks (~30 minutes at 6s block time)
- **Purpose**: Timeout for IBC transfer packets measured in blocks
- **Validation**: Must be a positive integer

### fee\_transfer\_timeout\_nanos

- **Default**: 1800000000000 (30 minutes)
- **Purpose**: Timeout specifically for fee-related IBC transfers
- **Validation**: Must be between 10 minutes (600000000000) and 1 hour (3600000000000)

### ibc\_transfer\_timeout\_nanos

- **Default**: 1800000000000 (30 minutes)
- **Purpose**: Timeout for standard IBC transfers
- **Validation**: Must be between 10 minutes (600000000000) and 1 hour (3600000000000)

Sources: [x/stakeibc/types/params.go20-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L20-L23) [x/stakeibc/types/params.go27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L27-L27) [x/stakeibc/types/params.go38-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L38-L40) [x/stakeibc/types/params.go142-158](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L142-L158)

## Safety Parameters

Safety parameters enforce bounds and thresholds to protect users and the protocol from extreme conditions.

Sources: [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167)

### default\_min\_redemption\_rate\_threshold

- **Default**: 90 (represents 0.90 when divided by 100)
- **Purpose**: Default minimum acceptable redemption rate for all host zones
- **Usage**: If a host zone's redemption rate falls below this threshold, the host zone is halted
- **Validation**: Must be ≥ 75 (i.e., 0.75)
- **Override**: Can be overridden per host zone via `HostZone.min_redemption_rate`

### default\_max\_redemption\_rate\_threshold

- **Default**: 150 (represents 1.50 when divided by 100)
- **Purpose**: Default maximum acceptable redemption rate for all host zones
- **Usage**: If a host zone's redemption rate exceeds this threshold, the host zone is halted
- **Validation**: Must be ≤ 1000 (i.e., 10.0)
- **Override**: Can be overridden per host zone via `HostZone.max_redemption_rate`

### validator\_slash\_query\_threshold

- **Default**: 1 (represents 1% of TVL)
- **Purpose**: Threshold to determine when to submit an ICQ to check if a validator was slashed
- **Usage**: If a validator's delegation change exceeds this percentage of total TVL, a slash query is triggered
- **Validation**: Must be a positive integer

### validator\_weight\_cap

- **Default**: 10 (represents 10%)
- **Purpose**: Maximum weight (delegation percentage) any single validator can have
- **Usage**: Used during validator weight calculations and rebalancing operations
- **Validation**: Must be > 0 and ≤ 100
- **Note**: Applied only when there are at least 10 validators (`MinValidatorsBeforeWeightCapCheck`)

Sources: [x/stakeibc/types/params.go24-25](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L24-L25) [x/stakeibc/types/params.go28-29](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L28-L29) [x/stakeibc/types/params.go48-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L48-L49) [x/stakeibc/types/params.go175-198](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L175-L198) [x/stakeibc/keeper/host\_zone.go19-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L19-L21)

## Operational Parameters

### stride\_commission

- **Default**: 10 (represents 10% when divided by 100)
- **Purpose**: The commission rate that Stride protocol takes from staking rewards
- **Usage**: Applied when calculating reward distribution and fee collection
- **Validation**: Must be ≤ 100 (i.e., cannot exceed 100%)
- **Note**: Stored as integer that must be divided by 100 to get actual percentage

### max\_stake\_ica\_calls\_per\_epoch

- **Default**: 100
- **Purpose**: Maximum number of ICA delegation calls that can be submitted in a single epoch
- **Usage**: Prevents overwhelming the ICA controller with too many simultaneous transactions
- **Validation**: Must be a positive integer

Sources: [x/stakeibc/types/params.go19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L19-L19) [x/stakeibc/types/params.go26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L26-L26) [x/stakeibc/types/params.go224-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L224-L234)

## Parameter Access and Management

Sources: [x/stakeibc/keeper/keeper.go33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L33-L33) [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134) [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167)

### Querying Parameters

Parameters can be queried using the standard Cosmos SDK params query:

This returns all parameters in their current state.

### Updating Parameters

Parameters can only be updated through governance proposals. The process is:

1. Submit a parameter change proposal
2. Community voting period
3. If approved, parameters are updated automatically

Individual parameters are accessed in code using the `GetParam()` function with the appropriate key constant (e.g., `KeyBufferSize`, `KeyStrideCommission`).

Sources: [x/stakeibc/types/params.go31-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L31-L50)

## Parameter Validation Rules

All parameters undergo validation when set or updated. The validation is performed by the `Params.Validate()` function and individual validator functions.

Sources: [x/stakeibc/types/params.go200-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L200-L234) [x/stakeibc/types/params.go237-285](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L237-L285)

### Validation Summary

| Validator Function | Applicable Parameters | Constraints |
| --- | --- | --- |
| `isPositive()` | Most interval and count parameters | Must be > 0 |
| `isCommission()` | `stride_commission` | Must be ≤ 100 |
| `isPercentage()` | `validator_weight_cap` | Must be between 0 and 100 |
| `validTimeoutNanos()` | `fee_transfer_timeout_nanos`, `ibc_transfer_timeout_nanos` | Must be ≥ 10 min and ≤ 1 hour |
| `validMinRedemptionRateThreshold()` | `default_min_redemption_rate_threshold` | Must be ≥ 75 |
| `validMaxRedemptionRateThreshold()` | `default_max_redemption_rate_threshold` | Must be ≤ 1000 |
| `validValidatorWeightCap()` | `validator_weight_cap` | Must be positive and a valid percentage |

Sources: [x/stakeibc/types/params.go200-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L200-L234)

## Default Parameter Initialization

Default parameters are set during module initialization and genesis. The `DefaultParams()` function returns a complete set of parameters with safe defaults suitable for production use.

Sources: [x/stakeibc/types/params.go11-30](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L30) [x/stakeibc/types/params.go98-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L98-L118)

## Parameter Usage in Keeper

The keeper accesses parameters through the `paramstore` subspace. Key functions include:

### GetParam()

Retrieves a single parameter by key. Used throughout the keeper for dynamic parameter access.

### GetICATimeoutNanos()

Dynamically calculates ICA timeout based on epoch timing and the `buffer_size` parameter:

```
timeoutNanos = epochTracker.NextEpochStartTime - (epochTracker.Duration / bufferSize)
```

This ensures ICA transactions timeout before the epoch ends, preventing state inconsistencies.

### GetOuterSafetyBounds()

Returns the outer redemption rate bounds for a host zone. Uses module parameters as defaults but allows per-zone overrides via `HostZone.min_redemption_rate` and `HostZone.max_redemption_rate`.

### GetInnerSafetyBounds()

Returns the inner redemption rate bounds for a host zone. These are tighter bounds within the outer bounds, defined by `HostZone.min_inner_redemption_rate` and `HostZone.max_inner_redemption_rate`.

Sources: [x/stakeibc/keeper/keeper.go113-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L167)

## Error Handling

Parameter-related errors are defined in the errors module:

| Error Code | Error Name | Description |
| --- | --- | --- |
| 1521 | `ErrParamNotFound` | Requested parameter does not exist |

Invalid parameters during validation return descriptive error messages indicating which constraint was violated.

Sources: [x/stakeibc/types/errors.go29](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L29-L29)
