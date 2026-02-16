# StakeIBC Module

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

The StakeIBC module is Stride's core liquid staking engine. It manages liquid staking zones (host zones) for multiple Cosmos chains, enabling users to stake native tokens (e.g., ATOM, OSMO) and receive liquid staked tokens (stTokens) in return. The module coordinates cross-chain operations using Interchain Accounts (ICA) to delegate tokens, claim rewards, and process redemptions on host chains.

This page covers the module's architecture, data structures, transaction types, epoch-driven operations, and safety mechanisms. For detailed information about specific subsystems:

- Liquid staking flow: see [Liquid Staking Flow](/5-1-liquid-staking-flow)
- LSM integration: see [LSM Liquid Staking](/5-2-lsm-liquid-staking)
- Redemption process: see [Redemption and Claiming](/5-3-redemption-and-claiming)
- Validator operations: see [Validator Management](/5-4-validator-management)
- Epoch operations: see [Epoch-Driven Operations](/5-5-epoch-driven-operations)
- ICA callbacks: see [ICA Callback System](/5-6-ica-callback-system)
- Trade routes: see [Trade Routes](/5-7-trade-routes)
- Autopilot: see [Autopilot Module](/5-8-autopilot-module)

## Module Architecture

### Keeper Structure

The StakeIBC keeper is the central component that orchestrates all liquid staking operations. It maintains dependencies on multiple other keepers to perform its functions.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

The keeper structure contains:

- `cdc`: Codec for serialization
- `storeKey`: KV store key for persistence
- `paramstore`: Parameter storage
- `authority`: Governance authority address
- References to all dependent keepers listed above

### Module Initialization

The StakeIBC module is initialized in the main application with all required keeper dependencies. The keeper registers epoch hooks to trigger periodic operations and ICA callback handlers for asynchronous cross-chain transactions.

**Sources:** [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91)

## Core Data Structures

### HostZone

The `HostZone` is the primary data structure representing a liquid staking zone for a specific blockchain.

**Key Fields:**

| Field | Type | Purpose |
| --- | --- | --- |
| `chain_id` | string | Unique identifier for the host chain |
| `connection_id` | string | IBC connection ID (Stride side) |
| `transfer_channel_id` | string | IBC transfer channel ID |
| `ibc_denom` | string | IBC denomination of host token on Stride |
| `host_denom` | string | Native denomination on host chain |
| `validators` | Validator[] | List of validators to delegate to |
| `delegation_ica_address` | string | ICA for staking operations |
| `withdrawal_ica_address` | string | ICA for reward collection |
| `redemption_ica_address` | string | ICA for receiving unbonded tokens |
| `fee_ica_address` | string | ICA for fee collection |
| `total_delegations` | Int | Total tokens delegated on host zone |
| `redemption_rate` | Dec | Current stToken to native token exchange rate |
| `min_redemption_rate` | Dec | Minimum allowed redemption rate (governance) |
| `max_redemption_rate` | Dec | Maximum allowed redemption rate (governance) |
| `min_inner_redemption_rate` | Dec | Minimum rate before halting (admin) |
| `max_inner_redemption_rate` | Dec | Maximum rate before halting (admin) |
| `halted` | bool | Whether the host zone is halted |
| `lsm_liquid_stake_enabled` | bool | Whether LSM liquid staking is enabled |

**Sources:** [x/stakeibc/types/host\_zone.pb.go71-154](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L154) [proto/stride/stakeibc/host\_zone.proto26-148](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L26-L148)

### Validator

The `Validator` structure represents a validator on a host zone that Stride delegates to.

| Field | Type | Purpose |
| --- | --- | --- |
| `name` | string | Human-readable validator name |
| `address` | string | Validator operator address |
| `weight` | uint64 | Relative delegation weight |
| `delegation_amt` | Int | Current delegation amount |
| `slash_query_in_progress` | bool | Whether a slash query is pending |
| `slash_query_checkpoint` | Int | Delegation amount at last query |
| `shares_to_tokens_rate` | Dec | Validator's share exchange rate |
| `internal_exchange_rate` | ValidatorExchangeRate | Detailed exchange rate info |

**Sources:** [proto/stride/stakeibc/validator.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/validator.proto)

### Module Parameters

The StakeIBC module has configurable parameters that control operation intervals and limits:

| Parameter | Default | Description |
| --- | --- | --- |
| `deposit_interval` | 1 | Epochs between deposit transfers |
| `delegate_interval` | 1 | Epochs between delegations |
| `redemption_rate_interval` | 1 | Epochs between rate updates |
| `reinvest_interval` | 1 | Epochs between reward reinvestment |
| `stride_commission` | 10 | Commission percentage (10 = 10%) |
| `buffer_size` | 5 | ICA timeout buffer (1/5 of epoch) |
| `ibc_timeout_blocks` | 300 | IBC transfer timeout in blocks |
| `ica_timeout_nanos` | 600000000000 | ICA transaction timeout (10 min) |
| `default_min_redemption_rate_threshold` | 90 | Default min rate (90 = 0.9) |
| `default_max_redemption_rate_threshold` | 150 | Default max rate (150 = 1.5) |
| `max_stake_ica_calls_per_epoch` | 100 | Max ICA delegation calls per epoch |
| `validator_slash_query_threshold` | 1 | TVL % threshold for slash queries |
| `validator_weight_cap` | 10 | Max validator weight (10 = 10%) |

**Sources:** [x/stakeibc/types/params.go11-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L49) [x/stakeibc/types/params.pb.go28-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L28-L46)

## User Transaction Types

The StakeIBC module exposes several message types that users and administrators can submit.

**Sources:** [x/stakeibc/client/cli/tx.go32-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L61) [proto/stride/stakeibc/tx.proto14-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L14-L56)

### MsgLiquidStake

Exchanges native tokens for stTokens at the current redemption rate.

**Fields:**

- `creator`: User's Stride address
- `amount`: Amount of native tokens to stake
- `host_denom`: Native denomination on host chain (e.g., "uatom")

**CLI Command:**

```
strided tx stakeibc liquid-stake <amount> <host-denom>
```

**Response:**

- Returns the amount of stTokens minted

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96) [proto/stride/stakeibc/tx.proto78-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L94) [x/stakeibc/keeper/msg\_server.go222-285](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L285)

### MsgLSMLiquidStake

Liquid stakes LSM (Liquid Staking Module) tokenized shares from the Cosmos Hub.

**Fields:**

- `creator`: User's Stride address
- `amount`: Amount of LSM tokens
- `lsm_token_ibc_denom`: IBC denomination of LSM token on Stride

**CLI Command:**

```
strided tx stakeibc lsm-liquid-stake <amount> <lsm-token-denom>
```

**Sources:** [x/stakeibc/client/cli/tx.go98-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L98-L130) [proto/stride/stakeibc/tx.proto96-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L96-L107)

### MsgRedeemStake

Burns stTokens to initiate unbonding of native tokens on the host zone.

**Fields:**

- `creator`: User's Stride address
- `amount`: Amount of stTokens to redeem
- `host_zone`: Host zone chain ID
- `receiver`: Address to receive native tokens (on host chain)

**CLI Command:**

```
strided tx stakeibc redeem-stake <amount> <host-zone> <receiver>
```

**Sources:** [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [proto/stride/stakeibc/tx.proto123-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L123-L135)

### MsgClaimUndelegatedTokens

Claims native tokens after the unbonding period has completed.

**Fields:**

- `creator`: User's Stride address
- `host_zone_id`: Host zone chain ID
- `epoch`: Epoch number when redemption was initiated
- `receiver`: Address to receive tokens

**CLI Command:**

```
strided tx stakeibc claim-undelegated-tokens <host-zone> <epoch> <receiver>
```

**Sources:** [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294) [proto/stride/stakeibc/tx.proto169-180](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L169-L180)

### MsgRegisterHostZone

Registers a new host zone for liquid staking (admin only).

**Fields:**

- `connection_id`: IBC connection ID
- `bech32prefix`: Address prefix for host chain
- `host_denom`: Native denom on host
- `ibc_denom`: IBC denom on Stride
- `transfer_channel_id`: Transfer channel ID
- `unbonding_period`: Unbonding period in seconds
- `min_redemption_rate`: Minimum outer redemption rate bound
- `max_redemption_rate`: Maximum outer redemption rate bound
- `lsm_liquid_stake_enabled`: Enable LSM support
- `community_pool_treasury_address`: Optional treasury address
- `max_messages_per_ica_tx`: Max ICA messages per transaction

**CLI Command:**

```
strided tx stakeibc register-host-zone <connection-id> <host-denom> <bech32prefix> \
  <ibc-denom> <channel-id> <unbonding-period> <lsm-enabled> \
  --min-redemption-rate <rate> --max-redemption-rate <rate>
```

**Sources:** [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221) [proto/stride/stakeibc/tx.proto138-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L138-L167)

### MsgAddValidators

Adds validators to a host zone (admin only).

**Fields:**

- `creator`: Admin address
- `host_zone`: Host zone chain ID
- `validators`: Array of validators with name, address, and weight

**CLI Command:**

```
strided tx stakeibc add-validators <host-zone> <validator-list-file>
```

The validator list file should be JSON:

**Sources:** [x/stakeibc/client/cli/tx.go329-372](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L372) [proto/stride/stakeibc/tx.proto192-199](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L192-L199)

### MsgChangeValidatorWeights

Changes the delegation weight for one or more validators (admin only).

**Fields:**

- `creator`: Admin address
- `host_zone`: Host zone chain ID
- `validator_weights`: Array of address/weight pairs

**CLI Commands:**

Single validator:

```
strided tx stakeibc change-validator-weight <host-zone> <address> <weight>
```

Multiple validators:

```
strided tx stakeibc change-validator-weights <host-zone> <validator-weight-file>
```

**Sources:** [x/stakeibc/client/cli/tx.go374-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L374-L471) [proto/stride/stakeibc/tx.proto202-213](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L202-L213)

### MsgDeleteValidator

Removes a validator from a host zone (admin only).

**Fields:**

- `creator`: Admin address
- `host_zone`: Host zone chain ID
- `val_addr`: Validator address to remove

**CLI Command:**

```
strided tx stakeibc delete-validator <host-zone> <address>
```

**Sources:** [x/stakeibc/client/cli/tx.go473-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L473-L502) [proto/stride/stakeibc/tx.proto215-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L215-L221)

### MsgRebalanceValidators

Manually triggers validator rebalancing (admin only).

**Fields:**

- `creator`: Admin address
- `host_zone`: Host zone chain ID
- `num_rebalance`: Number of validators to rebalance

**CLI Command:**

```
strided tx stakeibc rebalance-validators <host-zone> <num-to-rebalance>
```

**Sources:** [x/stakeibc/client/cli/tx.go296-327](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L296-L327) [proto/stride/stakeibc/tx.proto182-190](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L182-L190)

### Administrative Messages

Additional administrative messages include:

- `MsgRestoreInterchainAccount`: Restores a closed ICA channel
- `MsgCloseDelegationChannel`: Closes a delegation ICA channel
- `MsgUpdateValidatorSharesExchRate`: Updates validator exchange rate via ICQ
- `MsgCalibrateDelegation`: Calibrates validator delegation amounts
- `MsgClearBalance`: Transfers accumulated fees from host zone
- `MsgUpdateInnerRedemptionRateBounds`: Updates inner safety bounds
- `MsgResumeHostZone`: Resumes a halted host zone
- `MsgSetCommunityPoolRebate`: Configures community pool rebates
- `MsgToggleTradeController`: Grants/revokes trade permissions
- `MsgUpdateHostZoneParams`: Updates host zone parameters (governance)
- `MsgDeprecateHostZone`: Deprecates a host zone (governance)

**Sources:** [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go) [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)

## Epoch-Driven Operations

The StakeIBC module uses the Epochs module to trigger periodic operations. Most operations are batched and executed at epoch boundaries rather than per-transaction to optimize for cross-chain efficiency.

### Epoch Types and Hook Registration

The module registers hooks for three epoch types:

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### BeforeEpochStart Hook

The `BeforeEpochStart` hook is the entry point for all epoch-driven operations:

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### Operation Intervals

Most STRIDE\_EPOCH operations support configurable intervals using modulo arithmetic:

| Operation | Parameter | Default | Check |
| --- | --- | --- | --- |
| Update Redemption Rates | `redemption_rate_interval` | 1 | `epochNumber % interval == 0` |
| Transfer Deposits | `deposit_interval` | 1 | `epochNumber % interval == 0` |
| Delegate | `delegation_interval` | 1 | `epochNumber % interval == 0` |
| Reinvest Rewards | `reinvest_interval` | 1 | `epochNumber % interval == 0` |
| Rebalance | N/A | Every 4 stride epochs | `epochNumber % 4 == 0` |

This allows fine-grained control over operation frequency without creating new epoch types.

**Sources:** [x/stakeibc/keeper/hooks.go40-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L40-L84)

### DAY\_EPOCH Operations

#### InitiateAllHostZoneUnbondings

Initiates unbonding for all host zones that have pending redemptions. Creates ICA messages to undelegate tokens from validators on the host chain.

**Sources:** [x/stakeibc/keeper/hooks.go30-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L30-L31)

#### CleanupEpochUnbondingRecords

Removes old epoch unbonding records that have completed.

**Sources:** [x/stakeibc/keeper/hooks.go32-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L32-L33)

#### CreateEpochUnbondingRecord

Creates an empty epoch unbonding record for the current epoch to track redemptions.

**Sources:** [x/stakeibc/keeper/hooks.go34-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L34-L35)

### STRIDE\_EPOCH Operations

#### ClaimAccruedStakingRewards

Claims staking rewards from all active host zones using ICA `MsgWithdrawDelegatorReward` messages.

**Sources:** [x/stakeibc/keeper/hooks.go46-47](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L46-L47) [x/stakeibc/keeper/hooks.go142-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L142-L153)

#### CreateDepositRecordsForEpoch

Creates deposit records for each host zone to track tokens that need to be delegated in this epoch.

**Sources:** [x/stakeibc/keeper/hooks.go49-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L49-L51)

#### SetWithdrawalAddress

Sets the withdrawal address for each host zone to ensure rewards are sent to the correct ICA account.

**Sources:** [x/stakeibc/keeper/hooks.go54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L54-L54) [x/stakeibc/keeper/hooks.go128-139](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L128-L139)

#### UpdateRedemptionRates

Updates the redemption rate (stToken to native token exchange rate) for all host zones based on current delegations and stToken supply. If the rate exceeds safety bounds, the host zone is halted.

**Sources:** [x/stakeibc/keeper/hooks.go57-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L57-L59)

#### TransferExistingDepositsToHostZones

Transfers deposited native tokens from Stride to host zone delegation ICA accounts via IBC transfer.

**Sources:** [x/stakeibc/keeper/hooks.go62-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L62-L64)

#### StakeExistingDepositsOnHostZones

Delegates tokens on host zones using ICA `MsgDelegate` messages, distributing across validators according to their weights.

**Sources:** [x/stakeibc/keeper/hooks.go67-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L67-L69)

#### ReinvestRewards

Reinvests claimed staking rewards by delegating them back to validators on host zones.

**Sources:** [x/stakeibc/keeper/hooks.go72-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L72-L74)

#### RebalanceAllHostZones

Rebalances delegations across validators to match target weights using ICA `MsgBeginRedelegate` messages. Runs every 4 stride epochs (not on epochs that overlap with day epochs to avoid conflicts).

**Sources:** [x/stakeibc/keeper/hooks.go76-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L76-L83)

#### SweepUnbondedTokensAllHostZones

Checks previous epochs for completed unbondings and transfers tokens from the delegation ICA to the redemption ICA.

**Sources:** [x/stakeibc/keeper/hooks.go86-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L86-L87)

#### TransferAllRewardTokens

Transfers reward tokens collected from trade routes back to Stride.

**Sources:** [x/stakeibc/keeper/hooks.go94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L94-L94)

### MINT\_EPOCH Operations

#### AuctionOffRewardCollectorBalance

Auctions off accumulated reward tokens in the fee collector account.

**Sources:** [x/stakeibc/keeper/hooks.go96-98](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L96-L98)

## Cross-Chain Communication

The StakeIBC module relies heavily on IBC infrastructure for cross-chain operations.

### Interchain Account Types

Each host zone maintains multiple ICA accounts for different functions:

**Account Owner Format:** `{chainId}.{accountType}`

Example: `cosmoshub-4.DELEGATION`

**Sources:** [x/stakeibc/types/host\_zone.pb.go89-106](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L89-L106) [proto/stride/stakeibc/host\_zone.proto44-76](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L44-L76)

### ICA Transaction Flow

**Sources:** System diagram #4 in the high-level architecture

### Interchain Query Flow

The module uses ICQ to query host chain state without requiring trust:

**Common ICQ Types:**

- Validator state queries (shares to tokens rate)
- Delegation balance queries
- Account balance queries

**Sources:** [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214) [x/interchainquery/keeper/keeper.go52-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L103)

### ICA Timeout Handling

ICA transactions have timeouts calculated based on epoch duration with a buffer:

```
timeoutNanos = epochTracker.NextEpochStartTime - (epochTracker.Duration / bufferSize)
```

Default buffer size is 5, meaning the timeout is set to 80% of the epoch duration.

**Sources:** [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134)

## Safety Mechanisms

### Redemption Rate Bounds

The redemption rate represents how many native tokens each stToken is worth. As staking rewards accrue, this rate increases. To protect against oracle manipulation or extreme slashing events, the module enforces bounds:

**Bound Levels:**

1. **Outer Bounds** (Governance controlled):
   - Set via `MsgRegisterHostZone` or governance
   - Stored in `HostZone.MinRedemptionRate` and `MaxRedemptionRate`
   - Default: 90% to 150% (0.90 to 1.50)
2. **Inner Bounds** (Admin controlled):
   - Set via `MsgUpdateInnerRedemptionRateBounds`
   - Stored in `HostZone.MinInnerRedemptionRate` and `MaxInnerRedemptionRate`
   - Must fall within outer bounds
   - Trigger halting if breached

**Helper Functions:**

```
GetOuterSafetyBounds(ctx, zone) -> (minOuter, maxOuter)
GetInnerSafetyBounds(ctx, zone) -> (minInner, maxInner)
```

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [x/stakeibc/types/host\_zone.pb.go123-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L123-L134)

### Host Zone Halting

When a host zone is halted, critical operations are blocked:

**Halted States:**

- `Halted = true`: Operations frozen
- `Deprecated = true`: Zone marked as deprecated (documentation only)

**Operations Blocked When Halted:**

- New liquid stakes
- Redemptions (depending on `RedemptionsEnabled` flag)
- Automatic epoch operations may be skipped

**Halting Triggers:**

- Redemption rate exceeds inner bounds
- Manual halt via governance (`MsgDeprecateHostZone`)
- Critical errors during operations

**Resume:**

- Admin can resume via `MsgResumeHostZone`
- Governance can adjust bounds and resume

**Sources:** [x/stakeibc/keeper/msg\_server.go67-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L67-L85) [x/stakeibc/keeper/msg\_server.go222-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L234)

### Validator Weight Cap

To prevent over-concentration of stake, validators have a weight cap (default 10%):

```
validatorMaxWeight = totalWeight * (validatorWeightCap / 100)
```

This ensures no single validator receives more than the specified percentage of total delegations.

**Check Function:** `CheckValidatorWeightsBelowCap(ctx, hostZone)`

**Sources:** [x/stakeibc/types/params.go29](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L29-L29) [x/stakeibc/keeper/msg\_server.go102-104](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L102-L104)

### Slash Query Checkpoint

When a validator's delegation amount decreases by more than the slash query threshold, an ICQ is submitted to verify the validator's shares-to-tokens rate:

```
slashCheckpoint = totalDelegations * (validatorSlashQueryThreshold / 100)
```

This helps detect and respond to validator slashing events.

**Sources:** [x/stakeibc/types/params.go28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L28-L28)

## Module Integration Points

### Message Server

The message server (`msgServer`) implements all transaction handlers:

**Sources:** [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)

### Handler Registration

The module registers handlers for:

1. **Transaction Messages:** via `NewMessageHandler` (legacy) and message server
2. **Governance Proposals:** via `NewStakeibcProposalHandler`
3. **Epoch Hooks:** via `Keeper.Hooks()`
4. **ICA Callbacks:** via `ICACallbacksKeeper`

**Sources:** [x/stakeibc/handler.go19-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L19-L107)

### Keeper Methods

Key keeper method categories:

**Host Zone Management:**

- `GetHostZone(ctx, chainId)`
- `SetHostZone(ctx, hostZone)`
- `GetAllHostZone(ctx)`
- `GetHostZoneFromHostDenom(ctx, denom)`

**Validator Management:**

- `AddValidatorToHostZone(ctx, hostZone, validator, checkWeightCap)`
- `RemoveValidatorFromHostZone(ctx, hostZone, valAddr)`
- `CheckValidatorWeightsBelowCap(ctx, hostZone)`

**Parameter Access:**

- `GetParam(ctx, key)` - Gets a module parameter
- `GetICATimeoutNanos(ctx, epochType)` - Calculates ICA timeout

**Safety Bounds:**

- `GetOuterSafetyBounds(ctx, zone)`
- `GetInnerSafetyBounds(ctx, zone)`

**Sources:** [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)

## Summary

The StakeIBC module is Stride's comprehensive liquid staking engine that:

1. **Manages Multiple Host Zones:** Supports liquid staking for multiple Cosmos chains simultaneously, each with independent configuration and safety parameters
2. **Batches Operations via Epochs:** Uses three epoch types to batch and optimize cross-chain operations:

   - DAY\_EPOCH: Unbonding operations
   - STRIDE\_EPOCH: Staking, rewards, delegation operations
   - MINT\_EPOCH: Reward auctions
3. **Coordinates Cross-Chain Actions:** Leverages ICA for executing transactions on host chains and ICQ for querying state, all verified via IBC light clients
4. **Enforces Safety Mechanisms:** Implements multiple safety layers including redemption rate bounds, validator weight caps, slash detection, and host zone halting
5. **Exposes User-Friendly APIs:** Provides simple transaction types for liquid staking and redemption while handling all the complex cross-chain coordination behind the scenes

The module serves as the foundation for Stride's liquid staking functionality, with other modules (autopilot, records, trade routes) building on top of its core capabilities.

**Sources:** High-level system architecture diagrams, [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go) [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go) [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go) [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
