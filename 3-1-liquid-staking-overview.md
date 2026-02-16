# Liquid Staking Overview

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
- [x/stakeibc/keeper/rebalance.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This document explains the fundamental mechanics of liquid staking on Stride, including how stTokens are minted, how redemption rates work, and the high-level flow of staking and redemption operations. For detailed step-by-step user flows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For in-depth information about host zone data structures and management, see [Host Zones](/3-2-host-zones). For detailed redemption rate bounds and safety mechanisms, see [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds).

---

## What is Liquid Staking

Liquid staking on Stride allows users to stake native tokens from Cosmos chains (like ATOM, OSMO, JUNO) and receive liquid staked tokens (stTokens like stATOM, stOSMO, stJUNO) in return. These stTokens:

1. **Represent staked native tokens** at a redemption rate that increases over time as staking rewards accrue
2. **Remain liquid and transferable** while the underlying tokens earn staking rewards
3. **Can be redeemed** for native tokens after an unbonding period

The core value proposition is that users earn staking rewards while maintaining liquidity through tradeable stTokens.

**Sources:** [x/stakeibc/keeper/msg\_server.go211-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L211-L307) [proto/stride/stakeibc/tx.proto78-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L94)

---

## Core Concepts

### stTokens

stTokens (e.g., stATOM, stOSMO) are minted on Stride when users deposit native tokens. The denomination follows the pattern `st{hostDenom}` where `hostDenom` is the native token's base denomination.

**Key characteristics:**

- Minted 1:1 initially (when redemption rate = 1.0)
- Amount minted decreases as redemption rate increases
- Freely transferable on Stride
- Can be used in DeFi protocols

### Redemption Rate

The redemption rate determines the exchange rate between stTokens and native tokens. It is defined as:

```
redemption_rate = total_native_staked / total_stTokens_supply
```

**Properties:**

- Starts at 1.0 when a host zone is registered
- Increases over time as staking rewards accumulate
- If redemption rate = 1.15, then 1 stATOM can be redeemed for 1.15 ATOM
- Stored on each `HostZone` in the `redemption_rate` field

### Host Zones

Host zones represent external Cosmos chains where native tokens are staked. Each host zone tracks:

- **Chain identity**: `chain_id`, `connection_id`, `host_denom`, `ibc_denom`
- **ICA addresses**: Delegation, withdrawal, redemption, fee accounts
- **Redemption rate**: Current and previous epoch rates
- **Validator set**: List of validators with weights and delegations
- **Safety bounds**: Min/max redemption rate limits

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [x/stakeibc/types/host\_zone.pb.go71-154](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L154)

---

## Liquid Staking Process

### MsgLiquidStake Transaction Flow

### Message Structure

| Field | Type | Description |
| --- | --- | --- |
| `creator` | `string` | User's Stride address |
| `amount` | `sdkmath.Int` | Amount of native tokens to stake |
| `host_denom` | `string` | Native denom (e.g., "uatom") |

**Response:**

- `st_token`: The minted stToken coin (denom + amount)

**Sources:** [proto/stride/stakeibc/tx.proto78-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L94) [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### Calculation Example

Given:

- User deposits: 1000 ATOM
- Current redemption rate: 1.15

Calculation:

```
stTokens_minted = 1000 / 1.15 = 869.565 stATOM (rounded down)
```

The user receives 869 stATOM, which represents claim to 1000 ATOM worth of staked value.

**Sources:** [x/stakeibc/keeper/msg\_server.go276-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L280)

---

## Redemption Process

### MsgRedeemStake Transaction Flow

### Redemption Calculation

Given:

- User redeems: 869 stATOM
- Current redemption rate: 1.15

Calculation:

```
native_tokens = 869 * 1.15 = 999.35 ATOM (rounded down to 999)
```

The user will receive 999 ATOM after the unbonding period completes.

**Sources:** [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [proto/stride/stakeibc/tx.proto123-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L123-L135)

---

## Epoch-Driven Architecture

Stride's liquid staking operations are triggered by three epoch types, each with different durations:

### Epoch Types and Operations

| Epoch Type | Mainnet Duration | Dockernet Duration | Primary Operations |
| --- | --- | --- | --- |
| `STRIDE_EPOCH` | 6 hours | 20 seconds | Deposits, delegations, reward claims |
| `DAY_EPOCH` | 24 hours | 120 seconds | Unbonding initiation, cleanup |
| `MINT_EPOCH` | 30 minutes | N/A | Reward auctions |

### STRIDE\_EPOCH Operations

The following operations run on `STRIDE_EPOCH` boundaries, controlled by interval parameters:

**Default intervals:**

- `redemptionRateInterval`: 1 (every STRIDE\_EPOCH)
- `depositInterval`: 1 (every STRIDE\_EPOCH)
- `delegationInterval`: 1 (every STRIDE\_EPOCH)
- `reinvestInterval`: 1 (every STRIDE\_EPOCH)

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### DAY\_EPOCH Operations

**Sources:** [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

---

## Key Data Structures

### HostZone

The `HostZone` struct is the central data structure for tracking each external chain:

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [x/stakeibc/types/host\_zone.pb.go71-154](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L154)

### DepositRecord

Tracks native tokens deposited during an epoch, awaiting delegation:

**Lifecycle:**

1. Created during `CreateDepositRecordsForEpoch()`
2. Updated as users call `MsgLiquidStake`
3. Transferred to host zone via `TransferExistingDepositsToHostZones()`
4. Delegated via `StakeExistingDepositsOnHostZones()`

**Sources:** [x/stakeibc/keeper/hooks.go49-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L49-L69)

### EpochUnbondingRecord

Aggregates all unbonding activity for a specific epoch across all host zones:

**Lifecycle:**

1. Created empty at start of `DAY_EPOCH`
2. Populated with redemption records throughout the day
3. Unbonding initiated at next `DAY_EPOCH`
4. Status transitions: `UNBONDING_QUEUE` → `UNBONDING_IN_PROGRESS` → `EXIT_TRANSFER_QUEUE` → `EXIT_TRANSFER_IN_PROGRESS` → `CLAIMABLE`

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go1-161](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L1-L161)

### UserRedemptionRecord

Tracks individual user redemptions:

**Sources:** Referenced in [x/records/keeper/epoch\_unbonding\_record.go88-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L88-L100)

---

## Safety Mechanisms

### Redemption Rate Bounds

The redemption rate is constrained by nested safety bounds to prevent manipulation:

```
MinRedemptionRate (governance)
    ├─ MinInnerRedemptionRate (admin)
    │     ├─ [Operating Range]
    │     └─ MaxInnerRedemptionRate (admin)
    └─ MaxRedemptionRate (governance)
```

**Behavior:**

- If redemption rate exceeds inner bounds → host zone is **halted**
- Outer bounds are set by governance and cannot be exceeded
- Inner bounds are adjustable by admin for operational flexibility

**Sources:** [proto/stride/stakeibc/host\_zone.proto99-126](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L99-L126) [x/stakeibc/keeper/msg\_server.go246-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L246-L250)

### Host Zone Halting

A host zone is halted (`Halted = true`) when:

1. Redemption rate exceeds inner bounds
2. Host zone is deprecated via governance

**Effects of halting:**

- `MsgLiquidStake` transactions are rejected
- Epoch operations skip the halted host zone
- Prevents further deposits to compromised chain

**Sources:** [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234) [x/stakeibc/keeper/msg\_server.go67-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L67-L84)

### Validation Checks in LiquidStake

Before minting stTokens, the handler validates:

1. **Host zone exists and not halted**: [x/stakeibc/keeper/msg\_server.go226-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L226-L234)
2. **Valid addresses**: [x/stakeibc/keeper/msg\_server.go237-244](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L237-L244)
3. **Redemption rate within bounds**: [x/stakeibc/keeper/msg\_server.go246-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L246-L250)
4. **Epoch tracker exists**: [x/stakeibc/keeper/msg\_server.go253-256](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L253-L256)
5. **Deposit record exists**: [x/stakeibc/keeper/msg\_server.go257-260](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L257-L260)
6. **Valid IBC token**: [x/stakeibc/keeper/msg\_server.go263-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L263-L267)
7. **Sufficient user balance**: [x/stakeibc/keeper/msg\_server.go270-273](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L270-L273)
8. **Non-zero stTokens minted**: [x/stakeibc/keeper/msg\_server.go277-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L277-L280)

---

## Summary

Stride's liquid staking system enables users to:

1. **Deposit** native tokens and receive tradeable stTokens
2. **Earn** staking rewards through an increasing redemption rate
3. **Redeem** stTokens for native tokens after an unbonding period

The architecture relies on:

- **Epoch-driven operations** for batched, predictable execution
- **Interchain Accounts** for remote chain control
- **Redemption rate mechanics** for value accrual
- **Safety bounds** for risk mitigation

For detailed implementation flows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For cross-chain communication details, see [Interchain Accounts](/3-5-interchain-accounts-ica) and [Interchain Queries](/3-6-interchain-queries-icq).

**Sources:** [x/stakeibc/keeper/msg\_server.go211-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L211-L307) [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146)
