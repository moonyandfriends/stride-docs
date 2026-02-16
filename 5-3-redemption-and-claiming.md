# Redemption and Claiming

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
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This page documents the process by which users redeem their stTokens to receive native tokens back from host zones. Redemption is a multi-stage asynchronous process involving burning stTokens on Stride, creating unbonding records, waiting through the host zone's unbonding period, and finally claiming the native tokens. This process is the inverse of liquid staking.

For information about liquid staking and minting stTokens, see [Liquid Staking Flow](/5-1-liquid-staking-flow).
For information about the epoch-driven operations that process redemptions, see [Epoch-Driven Operations](/5-5-epoch-driven-operations).
For information about ICA callbacks used during redemption, see [ICA Callback System](/5-6-ica-callback-system).

---

## Overview

Redemption and claiming is fundamentally a **two-transaction process** from the user's perspective:

1. **Redemption (`MsgRedeemStake`)**: User burns stTokens which are converted to an unbonding record
2. **Claiming (`MsgClaimUndelegatedTokens`)**: After unbonding completes, user claims native tokens

Between these two user actions, Stride automatically handles:

- Epoch-triggered undelegation on the host zone via ICA
- Tracking unbonding completion through time-based records
- Sweeping unbonded tokens to prepare them for claiming
- IBC transfer of native tokens back to users

**Sources**: [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [proto/stride/stakeibc/tx.proto19-22](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L19-L22)

---

## Step 1: Redeeming stTokens

### Message Structure

Users initiate redemption by submitting `MsgRedeemStake` via CLI or transaction:

| Field | Type | Description |
| --- | --- | --- |
| `creator` | string | Address of the user redeeming tokens (Stride address) |
| `amount` | Int | Amount of stTokens to redeem (e.g., amount of stATOM) |
| `host_zone` | string | Chain ID of the host zone (e.g., "cosmoshub-4") |
| `receiver` | string | Address to receive native tokens on host zone (e.g., cosmos1...) |

**Sources**: [proto/stride/stakeibc/tx.proto123-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L123-L135) [x/stakeibc/types/tx.pb.go448-507](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L448-L507)

### Redemption Process Flow

**Sources**: [x/stakeibc/keeper/msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L309-L312) [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258)

### Redemption Validation

The redemption handler performs several critical validations:

1. **Host Zone Validation**

   - Host zone must exist
   - Host zone must not be halted (`halted == false`)
   - `redemptions_enabled` must be true
2. **Redemption Rate Safety**

   - Current redemption rate must be within configured bounds
   - If rate exceeds `min_inner_redemption_rate` or `max_inner_redemption_rate`, zone is halted
3. **User Balance**

   - User must have sufficient stToken balance
   - stTokens must be valid IBC tokens (e.g., "stuatom")
4. **Receiver Address**

   - Must be a valid address on the target host zone
   - Uses host zone's `bech32prefix` for validation

**Sources**: [x/stakeibc/keeper/msg\_server.go222-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L312)

### Key Data Structures Created

#### UserRedemptionRecord

Tracks individual user redemptions with the following lifecycle:

- Created when user submits `MsgRedeemStake`
- Updated when unbonding completes to set `is_claimable = true`
- Deleted when user successfully claims tokens

#### EpochUnbondingRecord

Aggregates all redemptions for a specific epoch across all host zones:

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go16-161](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L16-L161) [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

---

## Step 2: Epoch-Driven Unbonding

### Initiating Unbondings (DAY\_EPOCH)

Every `DAY_EPOCH` (24 hours on mainnet, 120s on dockernet), `InitiateAllHostZoneUnbondings` processes queued redemptions:

**Sources**: [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

### Undelegation ICA Transaction

The undelegation is performed via Interchain Accounts:

| Component | Details |
| --- | --- |
| **ICA Account** | `redemption_ica_address` on host zone |
| **Message Type** | `MsgUndelegate` (cosmos-sdk staking module) |
| **Validators** | Undelegates from validators according to their weights |
| **Callback** | `UndelegateCallback` registered via `icacallbacks` module |
| **Timeout** | Configured via `KeyICATimeoutNanos` parameter |

The undelegation message is sent to the host zone's delegation ICA account, which then undelegates from validators.

**Sources**: [x/stakeibc/keeper/hooks.go29-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L29-L31)

### Undelegation Callback Processing

When the ICA transaction completes, `UndelegateCallback` is invoked:

The callback:

1. Retrieves the relevant `HostZoneUnbonding` record
2. Calculates `unbonding_time = ctx.BlockTime() + host_zone.unbonding_period`
3. Updates status to `UNBONDING_IN_PROGRESS`
4. Stores the updated record

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go132-139](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L132-L139)

### Sweeping Unbonded Tokens (STRIDE\_EPOCH)

Every `STRIDE_EPOCH` (6 hours on mainnet, 20s on dockernet), `SweepUnbondedTokensAllHostZones` checks for completed unbondings:

**Sources**: [x/stakeibc/keeper/hooks.go86-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L86-L87)

### Redemption Callback Processing

When token transfers complete, `RedemptionCallback` updates records to claimable:

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go142-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L142-L160)

---

## Step 3: Claiming Undelegated Tokens

### Message Structure

After the unbonding period completes and tokens are marked as claimable, users submit `MsgClaimUndelegatedTokens`:

| Field | Type | Description |
| --- | --- | --- |
| `creator` | string | Address submitting the claim transaction |
| `host_zone_id` | string | Chain ID of the host zone (e.g., "cosmoshub-4") |
| `epoch` | uint64 | Epoch number when redemption was initiated |
| `receiver` | string | Receiver address (must match redemption) |

**Key Insight**: The combination of `(host_zone_id, epoch, receiver)` uniquely identifies a `UserRedemptionRecord`.

**Sources**: [proto/stride/stakeibc/tx.proto169-180](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L169-L180) [x/stakeibc/types/tx.pb.go630-697](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L630-L697)

### Claiming Process Flow

**Sources**: [x/stakeibc/keeper/msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L309-L312) [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294)

### Claim Validation

The claim process performs the following validations:

1. **Record Existence**

   - `UserRedemptionRecord` must exist for `{host_zone_id}.{epoch}.{receiver}`
2. **Claimable Status**

   - Record's `is_claimable` must be `true`
   - Ensures unbonding period has completed
3. **Receiver Match**

   - Receiver in message must match receiver in record
   - Prevents unauthorized claiming
4. **Balance Availability**

   - Host zone's `redemption_ica_address` must have sufficient balance
   - Verified via ICQ balance queries

**Sources**: [x/stakeibc/keeper/msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L309-L312)

### Final Transfer Mechanism

The claiming transaction triggers an IBC transfer:

| Component | Value |
| --- | --- |
| **Source Chain** | Host zone (e.g., cosmoshub-4) |
| **Source Address** | `host_zone.redemption_ica_address` |
| **Destination Chain** | User's original chain (may be Stride or host zone) |
| **Destination Address** | `receiver` specified in redemption |
| **Token** | Native host zone token (e.g., uatom) |
| **Amount** | `user_redemption_record.native_token_amount` |
| **Channel** | `host_zone.transfer_channel_id` |

**Sources**: [x/stakeibc/types/host\_zone.pb.go72-278](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L72-L278)

---

## Complete Redemption Lifecycle

**Sources**: [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

---

## Record Status Progression

### HostZoneUnbonding Status Flow

| Status | Description | Trigger |
| --- | --- | --- |
| `UNBONDING_QUEUE` | Redemptions queued, waiting for unbonding | Created on user redemption |
| `UNBONDING_IN_PROGRESS` | Undelegation ICA sent, waiting for unbonding period | `InitiateAllHostZoneUnbondings` (DAY\_EPOCH) |
| `EXIT_TRANSFER_QUEUE` | Unbonding complete, queued for transfer | `SweepUnbondedTokensAllHostZones` checks time |
| `EXIT_TRANSFER_IN_PROGRESS` | Transfer ICA sent to user | `SweepUnbondedTokensAllHostZones` (STRIDE\_EPOCH) |
| `CLAIMABLE` | Ready for user to claim | `RedemptionCallback` on transfer completion |

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go132-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L132-L160)

### UserRedemptionRecord Lifecycle

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go87-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L87-L100)

---

## Key Implementation Details

### Redemption Rate Calculation

When users redeem stTokens, the native token amount is calculated using the current redemption rate:

```
native_token_amount = st_token_amount × redemption_rate
```

Example:

- User redeems 100 stATOM
- Current redemption rate: 1.15
- Native tokens to receive: 100 × 1.15 = 115 ATOM

The redemption rate increases over time due to staking rewards, so users receive more native tokens than their original deposit.

**Sources**: [x/stakeibc/keeper/msg\_server.go276](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L276)

### Unbonding Period Configuration

Each host zone has a configured `unbonding_period` in days:

| Network | Unbonding Period |
| --- | --- |
| Mainnet (Cosmos Hub) | 21 days |
| Testnet | Varies (often 1-3 days) |
| Dockernet | 240 seconds (4 minutes) |

The unbonding period is set during host zone registration and can be updated via governance.

**Sources**: [x/stakeibc/types/host\_zone.pb.go85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L85-L85)

### Batching by Epoch

Redemptions are batched by epoch, which provides several benefits:

1. **Efficiency**: Multiple user redemptions processed in a single ICA transaction
2. **Predictability**: Users know when their unbonding will be initiated (next DAY\_EPOCH)
3. **Gas Optimization**: Reduces ICA transaction costs on host zones
4. **State Management**: Simplifies tracking of unbonding progress

**Sources**: [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

---

## CLI Commands

### Redeem stTokens

**Parameters**:

- `amount`: Amount of stTokens to redeem (integer, e.g., 1000000 for 1 stATOM)
- `hostZoneID`: Chain ID of the host zone (e.g., "cosmoshub-4")
- `receiver`: Address on host zone to receive native tokens

**Example**:

**Sources**: [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258)

### Claim Undelegated Tokens

**Parameters**:

- `host-zone`: Chain ID of the host zone
- `epoch`: Epoch number when redemption was initiated
- `receiver`: Receiver address (must match original redemption)

**Example**:

**Sources**: [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294)

### Query User Redemption Record

This query returns the status of a specific redemption, including whether it's claimable.

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go87-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L87-L100)

---

## Safety Mechanisms

### Redemption Rate Bounds

Redemptions are automatically halted if the redemption rate exceeds safety bounds:

| Bound Type | Set By | Description |
| --- | --- | --- |
| `min_redemption_rate` | Governance | Absolute minimum rate (outer bound) |
| `max_redemption_rate` | Governance | Absolute maximum rate (outer bound) |
| `min_inner_redemption_rate` | Admin | Operational minimum (must be ≥ min outer) |
| `max_inner_redemption_rate` | Admin | Operational maximum (must be ≤ max outer) |

If the current redemption rate violates inner bounds, the host zone is halted:

- `halted = true` is set on the host zone
- All redemptions (and liquid stakes) are blocked
- Zone must be manually resumed after investigating the issue

**Sources**: [x/stakeibc/types/host\_zone.pb.go123-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L123-L134)

### Redemptions Enabled Flag

Each host zone has a `redemptions_enabled` boolean flag:

- When `false`: Redemptions blocked without halting liquid staking
- Allows selective disabling of redemptions (e.g., during upgrades)
- Can be toggled by governance or admin

**Sources**: [x/stakeibc/types/host\_zone.pb.go139](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L139-L139)

### ICA Account Safety

All redemption-related ICA transactions use dedicated accounts:

| Account | Purpose | Risk Mitigation |
| --- | --- | --- |
| `delegation_ica_address` | Performs undelegations | Separate from delegation account |
| `redemption_ica_address` | Holds unbonded tokens | Isolated from active stake |

This separation ensures that redemption operations cannot interfere with active staking operations.

**Sources**: [x/stakeibc/types/host\_zone.pb.go95-97](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L95-L97)

---

## Error Handling

### Common Failure Scenarios

#### Host Zone Halted

```
Error: halted host zone found for denom (uatom)
```

**Cause**: Redemption rate exceeded safety bounds
**Resolution**: Admin must investigate and resume host zone

#### Record Not Found

```
Error: UserRedemptionRecord not found for epoch X
```

**Cause**: Invalid epoch number or receiver address
**Resolution**: Query records to find correct epoch

#### Tokens Not Claimable

```
Error: Redemption not claimable yet
```

**Cause**: Unbonding period not completed
**Resolution**: Wait for unbonding to complete (check `unbonding_time`)

#### ICA Timeout

```
Error: ICA transaction timeout
```

**Cause**: Host zone unresponsive or relayer issues
**Resolution**: Automatic retry via `RetryICQRequest`

**Sources**: [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234)

---

## Module Integration

### Records Module

The `records` module stores all redemption-related data structures:

| Structure | Key | Purpose |
| --- | --- | --- |
| `UserRedemptionRecord` | `{chainId}.{epoch}.{receiver}` | Individual user redemptions |
| `EpochUnbondingRecord` | `{epochNumber}` | Aggregated epoch redemptions |
| `HostZoneUnbonding` | Within EpochUnbondingRecord | Per-zone unbonding status |

**Sources**: [x/records/keeper/epoch\_unbonding\_record.go16-161](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L16-L161)

### Epochs Module

The `epochs` module triggers redemption processing:

| Epoch Type | Interval (Mainnet) | Redemption Operations |
| --- | --- | --- |
| `DAY_EPOCH` | 24 hours | `InitiateAllHostZoneUnbondings` |
| `STRIDE_EPOCH` | 6 hours | `SweepUnbondedTokensAllHostZones` |

**Sources**: [x/stakeibc/keeper/hooks.go28-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L87)

### ICACallbacks Module

Registers and executes callbacks for asynchronous ICA operations:

| Callback | Purpose | Trigger |
| --- | --- | --- |
| `UndelegateCallback` | Handle completed undelegations | ICA MsgUndelegate ACK |
| `RedemptionCallback` | Handle completed token transfers | ICA MsgSend ACK |

**Sources**: [x/stakeibc/keeper/hooks.go28-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L87)

### InterchainQuery Module

Though not directly used in redemption flow, ICQ monitors host zone state:

- Validator balances
- Delegation amounts
- Redemption ICA account balances

These queries inform when tokens are ready for sweeping.

**Sources**: [x/interchainquery/keeper/keeper.go52-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L103)

---

## Relationship to Other Flows

**Sources**: [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)
