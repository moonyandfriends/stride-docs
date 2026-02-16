# Data Structures

Relevant source files

- [x/icacallbacks/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go)
- [x/icacallbacks/types/callbacks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/icacallbacks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go)
- [x/stakeibc/types/callbacks.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)

This page provides a comprehensive reference for the key protobuf message definitions and Go structs used throughout the Stride blockchain. These data structures form the foundation of Stride's liquid staking system, representing host zones, validators, deposit records, unbonding records, callbacks, and query state.

For information about how these structures are used in liquid staking workflows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For details on callback execution, see [ICA Callback System](/5-6-ica-callback-system).

## HostZone

The `HostZone` structure represents a blockchain that Stride supports for liquid staking. Each host zone contains configuration, ICA addresses, validators, and operational state.

**Field Reference**

| Field | Type | Description |
| --- | --- | --- |
| `chain_id` | string | Unique chain identifier (e.g. "cosmoshub-4") |
| `connection_id` | string | IBC connection ID for ICA/ICQ communication |
| `bech32_prefix` | string | Address prefix for the host chain |
| `transfer_channel_id` | string | IBC channel for token transfers |
| `host_denom` | string | Native token denomination on host chain |
| `ibc_denom` | string | IBC denomination of host token on Stride |
| `delegation_ica_address` | string | ICA for delegation operations |
| `fee_ica_address` | string | ICA for fee collection |
| `withdrawal_ica_address` | string | ICA for reward withdrawal |
| `redemption_ica_address` | string | ICA for unbonding/redemption |
| `deposit_address` | string | Stride address for receiving deposits |
| `validators` | []\*Validator | List of validators for this host zone |
| `redemption_rate` | Dec | Current redemption rate (stTokens to native) |
| `last_redemption_rate` | Dec | Previous redemption rate (for safety checks) |
| `unbonding_period` | uint64 | Unbonding period in seconds |
| `halted` | bool | Whether the host zone is halted |
| `redemptions_enabled` | bool | Whether redemptions are allowed |

**Sources:** [x/stakeibc/keeper/host\_zone.go23-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L23-L294)

## Validator

The `Validator` structure represents a validator on a host chain that Stride delegates to. Each validator has a weight determining its share of delegations.

| Field | Type | Description |
| --- | --- | --- |
| `address` | string | Validator operator address on host chain |
| `name` | string | Validator moniker/name |
| `weight` | uint64 | Relative weight for delegation distribution |
| `delegation` | Int | Current delegated amount to this validator |
| `slash_query_in_progress` | bool | Whether a slash query is pending |
| `shares_to_tokens_rate` | Dec | Conversion rate for LSM tokenized shares |
| `delegation_changes_in_progress` | Int | Pending delegation changes |
| `undelegation_changes_in_progress` | Int | Pending undelegation changes |

**Sources:** [x/stakeibc/keeper/host\_zone.go231-281](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L231-L281) [proto/stride/stakeibc/validator.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/validator.proto)

## Records Module Data Structures

### DepositRecord

Tracks deposits waiting to be transferred and delegated to a host zone. Each deposit record is associated with a specific epoch.

| Field | Type | Description |
| --- | --- | --- |
| `id` | uint64 | Unique identifier for the deposit record |
| `host_zone_id` | string | Chain ID of the destination host zone |
| `amount` | Int | Amount of tokens to deposit |
| `denom` | string | Token denomination |
| `status` | Status | Current processing status |
| `deposit_epoch_number` | uint64 | Epoch when deposit was created |
| `source` | Source | Whether deposit came from Stride or host ICA |

**Status Values:**

- `TRANSFER_QUEUE`: Waiting to be transferred
- `TRANSFER_IN_PROGRESS`: Transfer IBC packet in flight
- `DELEGATION_QUEUE`: On host chain, waiting to delegate
- `DELEGATION_IN_PROGRESS`: Delegation ICA in progress

**Sources:** [x/records/keeper/deposit\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/deposit_record.go) [proto/stride/records/deposit\_record.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/deposit_record.proto)

### EpochUnbondingRecord

Represents all unbonding activity for a single day epoch across all host zones. Contains `HostZoneUnbonding` records for each chain.

**EpochUnbondingRecord Fields**

| Field | Type | Description |
| --- | --- | --- |
| `epoch_number` | uint64 | Day epoch when unbonding was initiated |
| `host_zone_unbondings` | []\*HostZoneUnbonding | Unbonding records per host zone |

**HostZoneUnbonding Fields**

| Field | Type | Description |
| --- | --- | --- |
| `host_zone_id` | string | Chain ID |
| `native_token_amount` | Int | Total native tokens to unbond |
| `denom` | string | Token denomination |
| `status` | Status | Current unbonding status |
| `unbonding_time` | uint64 | Unix timestamp when unbonding completes |
| `user_redemption_records` | []string | Associated user redemption record IDs |
| `st_token_amount` | Int | Total stTokens being redeemed |

**Status Flow:** `UNBONDING_QUEUE` → `UNBONDING_IN_PROGRESS` → `EXIT_TRANSFER_QUEUE` → `EXIT_TRANSFER_IN_PROGRESS` → `CLAIMABLE`

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go1-161](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L1-L161) [proto/stride/records/epoch\_unbonding\_record.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/epoch_unbonding_record.proto)

### UserRedemptionRecord

Tracks an individual user's redemption request, linking them to an epoch unbonding record.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Format: "{hostZoneId}.{epochNumber}.{receiver}" |
| `receiver` | string | User's address to receive tokens |
| `st_token_amount` | Int | Amount of stTokens burned |
| `native_token_amount` | Int | Native tokens user will receive |
| `denom` | string | Host zone denomination |
| `host_zone_id` | string | Chain ID |
| `epoch_number` | uint64 | Day epoch when redemption initiated |
| `claim_is_pending` | bool | Whether tokens are ready to claim |

**Sources:** [proto/stride/records/user\_redemption\_record.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/user_redemption_record.proto)

### LSMTokenDeposit

Tracks deposits of LSM (Liquid Staking Module) tokenized shares, which require special handling including validator slash checks.

| Field | Type | Description |
| --- | --- | --- |
| `chain_id` | string | Host zone chain ID |
| `denom` | string | LSM token denomination on host chain |
| `ibc_denom` | string | IBC denomination on Stride |
| `stride_address` | string | Depositor's Stride address |
| `validator_address` | string | Validator that issued tokenized shares |
| `amount` | Int | Amount of LSM shares |
| `status` | Status | Current processing status |
| `st_token_amount` | Int | stTokens to mint after conversion |

**Sources:** [proto/stride/records/lsm\_token\_deposit.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/lsm_token_deposit.proto)

## ICA Callback Data Structures

ICA callbacks store context needed to process acknowledgements from interchain account transactions. Each callback type has specific data requirements.

### Callback Registration Pattern

**Sources:** [x/stakeibc/keeper/icacallbacks.go1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L1-L28)

### DelegateCallback

Stores information for processing delegation acknowledgements, including how the delegation was split across validators.

| Field | Type | Description |
| --- | --- | --- |
| `host_zone_id` | string | Chain ID |
| `deposit_record_id` | uint64 | ID of the deposit record being delegated |
| `split_delegations` | []\*SplitDelegation | How delegation was split across validators |

**SplitDelegation:**

- `validator`: Validator address
- `amount`: Amount delegated to this validator

**Sources:** [x/stakeibc/types/callbacks.pb.go119-177](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L119-L177)

### UndelegateCallback

Stores unbonding context including which validators were undelegated from and which epoch unbonding records to update.

| Field | Type | Description |
| --- | --- | --- |
| `host_zone_id` | string | Chain ID |
| `split_undelegations` | []\*SplitUndelegation | Undelegations by validator |
| `epoch_unbonding_record_ids` | []uint64 | Epoch records to update on success |

**SplitUndelegation:**

- `validator`: Validator address
- `native_token_amount`: Native tokens undelegated from this validator

**Sources:** [x/stakeibc/types/callbacks.pb.go291-349](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L291-L349)

### ReinvestCallback

Tracks reward reinvestment operations, storing the amount being reinvested.

| Field | Type | Description |
| --- | --- | --- |
| `reinvest_amount` | Coin | Amount and denom of rewards being reinvested |
| `host_zone_id` | string | Chain ID |

**Sources:** [x/stakeibc/types/callbacks.pb.go239-289](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L239-L289)

### RedemptionCallback

Stores epoch unbonding record IDs to update when redemption IBC transfers complete.

| Field | Type | Description |
| --- | --- | --- |
| `host_zone_id` | string | Chain ID |
| `epoch_unbonding_record_ids` | []uint64 | Epoch records to update to CLAIMABLE status |

**Sources:** [x/stakeibc/types/callbacks.pb.go351-401](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L351-L401)

### RebalanceCallback

Tracks validator rebalancing operations (redelegations between validators).

| Field | Type | Description |
| --- | --- | --- |
| `host_zone_id` | string | Chain ID |
| `rebalancings` | []\*Rebalancing | List of redelegations |

**Rebalancing:**

- `src_validator`: Source validator address
- `dst_validator`: Destination validator address
- `amt`: Amount to redelegate

**Sources:** [x/stakeibc/types/callbacks.pb.go403-506](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L403-L506)

### ClaimCallback

Stores user redemption context for claim operations (transferring unbonded tokens to users).

| Field | Type | Description |
| --- | --- | --- |
| `user_redemption_record_id` | string | ID of user's redemption record |
| `chain_id` | string | Host zone chain ID |
| `epoch_number` | uint64 | Epoch number |

**Sources:** [x/stakeibc/types/callbacks.pb.go179-237](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L179-L237)

### DetokenizeSharesCallback

Tracks LSM detokenization operations (converting tokenized shares back to native delegations).

| Field | Type | Description |
| --- | --- | --- |
| `deposit` | \*LSMTokenDeposit | Complete LSM token deposit being detokenized |

**Sources:** [x/stakeibc/types/callbacks.pb.go508-550](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L508-L550)

## ICQ Data Structures

### Query

The `Query` structure represents an interchain query request and its lifecycle.

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Unique query ID (SHA256 hash of query params) |
| `chain_id` | string | Target chain ID |
| `connection_id` | string | IBC connection for query |
| `query_type` | string | Protobuf query path (e.g. "cosmos.bank.v1beta1.Query/Balance") |
| `request_data` | []byte | Serialized query request parameters |
| `callback_module` | string | Module that will receive the callback |
| `callback_id` | string | Specific callback function to invoke |
| `callback_data` | []byte | Serialized context data for callback |
| `timeout_timestamp` | uint64 | Unix nanoseconds when query expires |
| `timeout_duration` | Duration | How long query is valid |
| `timeout_policy` | TimeoutPolicy | How to handle timeout |
| `submission_height` | uint64 | IBC client height when submitted |
| `request_sent` | bool | Whether event was emitted to relayer |

**Timeout Policies:**

- `REJECT_QUERY_RESPONSE`: Silently discard timed-out response
- `RETRY_QUERY_REQUEST`: Resubmit query with new ID
- `EXECUTE_QUERY_CALLBACK`: Execute callback even on timeout

**Query ID Generation:**

```
If forceUnique:
    queryKey = GetQueryUID(ctx)  // Incremental counter
Else:
    queryKey = callbackModule + connectionId + chainId + queryType + callbackId + requestData

id = SHA256(queryKey)
```

**Sources:** [x/interchainquery/keeper/queries.go23-117](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L23-L117) [x/interchainquery/keeper/keeper.go52-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L87) [proto/stride/interchainquery/v1/query.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/interchainquery/v1/query.proto)

### ICQ Callback Registration

Similar to ICA callbacks, ICQ queries use a callback registry pattern.

**Sources:** [x/interchainquery/keeper/keeper.go38-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L38-L45)

## Helper and Utility Structures

### ICAAccountType Enum

Identifies the type of interchain account.

**Values:**

- `DELEGATION`: For staking operations (delegate, redelegate)
- `FEE`: For collecting protocol fees
- `WITHDRAWAL`: For claiming staking rewards
- `REDEMPTION`: For undelegating and transferring to users
- `COMMUNITY_POOL_DEPOSIT`: For community pool deposits
- `COMMUNITY_POOL_RETURN`: For returning community pool tokens

**Sources:** [proto/stride/stakeibc/ica\_account.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/ica_account.proto)

### CallbackData

Stores callback context in the ICA callbacks module, linking IBC packets to their callbacks.

**Key Generation:** `{portId}.{channelId}.{sequence}`

| Field | Type | Description |
| --- | --- | --- |
| `callback_id` | string | Identifies which callback function to invoke |
| `callback_args` | []byte | Serialized callback-specific data structure |

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95) [proto/stride/icacallbacks/callback\_data.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/icacallbacks/callback_data.proto)

### AcknowledgementResponse

Wrapper for ICA acknowledgements, parsed from IBC packet acks.

| Field | Type | Description |
| --- | --- | --- |
| `status` | Status | Success, failure, or timeout |
| `msg_responses` | []byte | Encoded message responses from ICA |
| `error` | string | Error message if failed |

**Sources:** [proto/stride/icacallbacks/packet.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/icacallbacks/packet.proto)

## Data Structure Relationships

### Liquid Staking Data Flow

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [x/stakeibc/types/callbacks.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go)

### ICQ Query Lifecycle

**Sources:** [x/interchainquery/keeper/keeper.go52-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L103) [x/interchainquery/keeper/abci.go14-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L14-L49) [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214)

### Record Status State Machines

**DepositRecord States:**

**HostZoneUnbonding States:**

**Sources:** [proto/stride/records/deposit\_record.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/deposit_record.proto) [proto/stride/records/epoch\_unbonding\_record.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/records/epoch_unbonding_record.proto)

This reference covers the core data structures used throughout Stride's liquid staking implementation. Each structure is designed for specific stages of the liquid staking lifecycle, with clear status transitions and callback mechanisms to handle asynchronous cross-chain operations.
