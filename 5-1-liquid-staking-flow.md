# Liquid Staking Flow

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

This document provides a detailed walkthrough of the liquid staking process from the user's perspective, covering the complete flow from token deposit to delegation on the host chain. It describes both the immediate user transaction (`MsgLiquidStake`) and the subsequent epoch-driven operations that execute delegations via Interchain Accounts.

For information about the underlying liquid staking concepts and redemption rates, see [Liquid Staking Overview](/3-1-liquid-staking-overview). For LSM tokenized share liquid staking, see [LSM Liquid Staking](/5-2-lsm-liquid-staking). For the reverse process of unstaking, see [Redemption and Claiming](/5-3-redemption-and-claiming). For details on epoch mechanics, see [Epoch-Driven Operations](/5-5-epoch-driven-operations).

---

## High-Level Liquid Staking Flow

The liquid staking process consists of two phases: (1) **Immediate User Transaction** where stTokens are minted, and (2) **Epoch-Driven Delegation** where the native tokens are delegated on the host chain.

### Complete Flow Diagram

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307) [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

---

## Phase 1: User Transaction (MsgLiquidStake)

The immediate user-facing transaction that exchanges native tokens for stTokens.

### Message Structure

The `MsgLiquidStake` message contains three fields:

| Field | Type | Description |
| --- | --- | --- |
| `creator` | string | Bech32 address of the user |
| `amount` | sdkmath.Int | Amount of native tokens to liquid stake |
| `host_denom` | string | Native denomination on host chain (e.g. "uatom") |

**Sources:** [proto/stride/stakeibc/tx.proto78-88](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L88) [x/stakeibc/types/tx.pb.go157-208](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L157-L208)

### CLI Command

Example:

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96)

### Transaction Execution Flow

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### Validation Checks

The liquid stake handler performs extensive validation before executing the transaction:

1. **Host Zone Lookup** - Retrieves host zone by `host_denom` field

   - [x/stakeibc/keeper/msg\_server.go226-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L226-L229)
2. **Halted Status Check** - Ensures the host zone is not halted

   - [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234)
3. **Address Validation** - Validates user and deposit addresses

   - [x/stakeibc/keeper/msg\_server.go237-244](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L237-L244)
4. **Redemption Rate Safety Bounds** - Verifies redemption rate is within acceptable range

   - [x/stakeibc/keeper/msg\_server.go247-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L247-L250)
5. **Deposit Record Existence** - Confirms a deposit record exists for the current epoch

   - [x/stakeibc/keeper/msg\_server.go253-260](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L253-L260)
6. **Token Denomination Validation** - Ensures the token is an IBC token

   - [x/stakeibc/keeper/msg\_server.go263-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L263-L267)
7. **Sufficient Balance Check** - Verifies user has enough tokens

   - [x/stakeibc/keeper/msg\_server.go270-273](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L270-L273)
8. **Non-Zero stToken Check** - Ensures liquid stake amount produces at least 1 stToken

   - [x/stakeibc/keeper/msg\_server.go276-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L280)

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### State Changes

The `LiquidStake` transaction modifies the following state:

| State | Action | Location |
| --- | --- | --- |
| User Balance | Transfer `nativeCoin` from user to `depositAddress` | Bank module |
| Module Account | Mint `stCoin` to stakeibc module | Bank module |
| User Balance | Transfer `stCoin` to user | Bank module |
| DepositRecord | Increment `Amount` by liquid stake amount | Records module |

The stToken calculation formula:

```
stAmount = floor(amount / redemptionRate)
```

Where:

- `amount` = number of native tokens being liquid staked
- `redemptionRate` = current redemption rate (increases over time with rewards)
- `stAmount` = number of stTokens to mint

**Sources:** [x/stakeibc/keeper/msg\_server.go276-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L280) [x/stakeibc/keeper/msg\_server.go282-300](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L282-L300)

---

## Phase 2: Epoch-Driven Delegation

After users liquid stake, their tokens are held in the deposit address on Stride until the next epoch boundary, when they are transferred and delegated on the host chain.

### Deposit Record Lifecycle

**Sources:** [x/stakeibc/keeper/hooks.go39-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L39-L99)

### STRIDE\_EPOCH Hook Operations

The `BeforeEpochStart` hook executes on every STRIDE\_EPOCH (6 hours on mainnet, 20 seconds on dockernet). It performs operations at configurable intervals using modulo arithmetic:

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### Transfer Phase (epochNumber % depositInterval == 0)

When the transfer interval is reached, tokens are moved from the Stride deposit address to the host chain delegation ICA.

**Operation:** `TransferExistingDepositsToHostZones`

**Process:**

1. Iterate through all deposit records with status `TRANSFER`
2. For each record, initiate an IBC transfer from `depositAddress` to `delegationIcaAddress`
3. Update deposit record status to `DELEGATION`

**ICA Message:**

- Not an ICA message, this is a standard IBC transfer using the transfer module

**Sources:** [x/stakeibc/keeper/hooks.go62-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L62-L64)

### Delegation Phase (epochNumber % delegationInterval == 0)

When the delegation interval is reached, tokens in the delegation ICA are delegated to validators according to their weights.

**Operation:** `StakeExistingDepositsOnHostZones`

**ICA Messages:** Multiple `MsgDelegate` messages, one per validator

**Callback:** `DelegateCallback` - updates validator delegation amounts and host zone total delegations

**Sources:** [x/stakeibc/keeper/hooks.go67-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L67-L69)

---

## Delegation Distribution by Validator Weight

When delegating tokens, the system distributes the amount across validators proportionally to their weights.

### Weight-Based Distribution Formula

```
validatorDelegation = floor(totalDelegation × validatorWeight / totalWeight)
```

### Example Calculation

Given:

- Total tokens to delegate: 1,000,000 uatom
- Validator A weight: 10
- Validator B weight: 20
- Validator C weight: 30
- Total weight: 60

Delegation amounts:

- Validator A: 1,000,000 × 10 / 60 = 166,666 uatom
- Validator B: 1,000,000 × 20 / 60 = 333,333 uatom
- Validator C: 1,000,000 × 30 / 60 = 500,000 uatom

**Note:** Rounding differences may result in a small amount of dust that doesn't get delegated in a given epoch.

**Sources:** The weight-based calculation logic is implemented in the delegation distribution functions.

---

## State Tracking: DepositRecord

The `DepositRecord` tracks pending liquid stake amounts through the delegation lifecycle.

### DepositRecord Structure

| Field | Type | Description |
| --- | --- | --- |
| `id` | uint64 | Unique identifier |
| `amount` | sdkmath.Int | Total amount pending delegation |
| `denom` | string | Token denomination (e.g. "uatom") |
| `host_zone_id` | string | Chain ID of the host zone |
| `status` | DepositRecord\_Status | Current status in the flow |
| `deposit_epoch_number` | uint64 | Epoch when deposits began accumulating |
| `source` | DepositRecord\_Source | Origin of the deposit (STRIDE or ICA) |

### Status Progression

| Status | Meaning |
| --- | --- |
| `TRANSFER` | Tokens are on Stride, awaiting transfer to host zone |
| `DELEGATION` | Tokens have been transferred to host zone, awaiting delegation |
| `DELEGATION_QUEUE` | Delegation ICA transaction has been queued |
| `DELEGATION_IN_PROGRESS` | Delegation ICA transaction has been submitted |

**Sources:** The DepositRecord status model is defined in the records module protobuf files.

---

## Cross-Chain Communication

The delegation process requires cross-chain communication using Interchain Accounts (ICA).

### ICA Account Types

Stride maintains multiple ICA accounts on each host zone:

| Account Type | Purpose | Used In Liquid Staking Flow |
| --- | --- | --- |
| `DELEGATION` | Execute staking and unstaking operations | Yes - delegates tokens |
| `WITHDRAWAL` | Collect staking rewards | No - used in reward claiming |
| `REDEMPTION` | Receive unbonded tokens | No - used in redemption flow |
| `FEE` | Collect protocol fees | No |

**Sources:** [x/stakeibc/types/host\_zone.pb.go88-97](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L88-L97)

### ICA Transaction Flow

**Sources:** [x/stakeibc/keeper/hooks.go67-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L67-L69) Cross-chain communication architecture

---

## Redemption Rate Impact

The redemption rate is the exchange rate between native tokens and stTokens. It starts at 1.0 and increases over time as staking rewards accrue.

### Redemption Rate Updates

The redemption rate is updated every `redemptionRateInterval` epochs (default: every epoch).

**Formula:**

```
newRedemptionRate = (totalDelegations + totalRedemptions) / stTokenSupply
```

Where:

- `totalDelegations` = total tokens delegated on the host zone
- `totalRedemptions` = tokens pending redemption in unbonding
- `stTokenSupply` = total supply of stTokens

### Example Over Time

| Time | Native Tokens | stToken Supply | Redemption Rate | User Receives for 1000 native |
| --- | --- | --- | --- | --- |
| Day 0 | 1,000,000 | 1,000,000 | 1.0 | 1,000 stTokens |
| Day 30 | 1,050,000 | 1,000,000 | 1.05 | 952 stTokens |
| Day 60 | 1,100,000 | 1,000,000 | 1.10 | 909 stTokens |

As the redemption rate increases, users receive fewer stTokens for the same amount of native tokens, but each stToken is worth more native tokens when redeemed.

**Sources:** [x/stakeibc/keeper/hooks.go57-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L57-L59)

---

## Integration with Other Modules

The liquid staking flow integrates with several other modules:

### Records Module

**Purpose:** Tracks deposit records and epoch unbonding records

**Key Functions:**

- `GetTransferDepositRecordByEpochAndChain()` - retrieves the current epoch's deposit record
- `SetDepositRecord()` - updates deposit record state
- `GetAllDepositRecord()` - retrieves all deposit records for processing

**Sources:** [x/stakeibc/keeper/msg\_server.go257-260](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L257-L260) [x/stakeibc/keeper/msg\_server.go299-300](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L299-L300)

### Bank Module

**Purpose:** Manages token transfers and minting

**Key Functions:**

- `GetBalance()` - checks user token balance
- `SendCoins()` - transfers native tokens from user to deposit address
- `MintCoins()` - mints stTokens to module account
- `SendCoinsFromModuleToAccount()` - transfers stTokens to user

**Sources:** [x/stakeibc/keeper/msg\_server.go270-273](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L270-L273) [x/stakeibc/keeper/msg\_server.go282-296](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L282-L296)

### Epochs Module

**Purpose:** Triggers time-based operations

**Key Functions:**

- `BeforeEpochStart()` - hook called at the start of each epoch
- Provides epoch number and identifier

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### ICAController Module

**Purpose:** Submits cross-chain transactions

**Key Functions:**

- Used internally by `SubmitTxsStrideEpoch()` to send ICA messages

**Sources:** Cross-chain communication uses the ICA controller for all host zone interactions

### ICACallbacks Module

**Purpose:** Handles asynchronous ICA transaction callbacks

**Key Functions:**

- `DelegateCallback` - processes successful delegation acknowledgements

**Sources:** The callback system is integral to ICA transaction completion

---

## Error Handling and Edge Cases

### Host Zone Halted

If a host zone is halted (due to redemption rate bounds being exceeded or deprecation), liquid staking transactions will fail immediately.

**Check:** [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234)

**Error:** `ErrHaltedHostZone`

### Redemption Rate Out of Bounds

If the redemption rate is outside the safety bounds, liquid staking is rejected to prevent potential exploits.

**Check:** [x/stakeibc/keeper/msg\_server.go247-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L247-L250)

**Error:** `ErrRedemptionRateOutsideSafetyBounds`

### Insufficient Balance

If the user doesn't have enough tokens to complete the liquid stake, the transaction fails.

**Check:** [x/stakeibc/keeper/msg\_server.go270-273](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L270-L273)

**Error:** `ErrInsufficientFunds`

### Zero stToken Output

If the liquid stake amount is too small (due to redemption rate), resulting in 0 stTokens, the transaction is rejected.

**Check:** [x/stakeibc/keeper/msg\_server.go276-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L280)

**Error:** `ErrInsufficientLiquidStake`

### Missing Deposit Record

If there's no deposit record for the current epoch, the liquid stake fails. This would indicate a system error.

**Check:** [x/stakeibc/keeper/msg\_server.go257-260](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L257-L260)

**Error:** `ErrNotFound`

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

---

## Complete Flow Summary

### User Perspective Timeline

| Step | Actor | Action | Timeframe |
| --- | --- | --- | --- |
| 1 | User | IBC transfer native tokens to Stride | ~1 minute |
| 2 | User | Submit `MsgLiquidStake` transaction | Immediate |
| 3 | User | Receive stTokens | Immediate |
| 4 | System | Tokens accumulate in deposit record | Until next epoch |
| 5 | System | Transfer to host zone delegation ICA | Next `depositInterval` epoch |
| 6 | System | Delegate to validators on host zone | Next `delegationInterval` epoch |
| 7 | System | Callback updates state | ~1 minute after delegation |

### Key Timing Parameters (Mainnet)

| Parameter | Default Value | Description |
| --- | --- | --- |
| `STRIDE_EPOCH` | 6 hours | Epoch duration |
| `redemptionRateInterval` | 1 | Update rate every epoch |
| `depositInterval` | 1 | Transfer deposits every epoch |
| `delegationInterval` | 1 | Delegate every epoch |
| `reinvestInterval` | 1 | Reinvest rewards every epoch |

**Note:** On dockernet, `STRIDE_EPOCH` is 20 seconds for testing purposes.

**Sources:** [x/stakeibc/keeper/hooks.go16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L16-L16) [x/stakeibc/keeper/hooks.go41-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L41-L44)
