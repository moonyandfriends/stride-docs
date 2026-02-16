# LSM Liquid Staking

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

This page documents the LSM (Liquid Staking Module) liquid staking functionality in Stride, which allows users to exchange tokenized delegation shares from LSM-enabled Cosmos chains for stTokens. This is an alternative to the standard liquid staking flow documented in [Liquid Staking Flow](/5-1-liquid-staking-flow), which uses native tokens.

LSM liquid staking is specifically designed for chains that have enabled the Cosmos SDK's Liquid Staking Module, which allows delegators to tokenize their staked positions into transferable tokens.

For information about:

- Standard liquid staking with native tokens, see [Liquid Staking Flow](/5-1-liquid-staking-flow)
- Redemption of stTokens, see [Redemption and Claiming](/5-3-redemption-and-claiming)
- General liquid staking concepts, see [Liquid Staking Overview](/3-1-liquid-staking-overview)

---

## Overview

LSM liquid staking enables users to convert LSM tokenized shares into Stride's stTokens in a single transaction, providing instant liquidity for already-staked positions without requiring a full unbonding period on the host chain.

### Key Differences from Standard Liquid Staking

| Aspect | Standard Liquid Staking | LSM Liquid Staking |
| --- | --- | --- |
| Input Token | Native tokens (e.g., ATOM) | LSM tokenized shares |
| Transaction Phases | Single-phase | Two-phase (Start → Finish) |
| Safety Check | Redemption rate bounds | Validator slash checking via ICQ |
| Record Type | DepositRecord | LSMTokenDepositRecord |
| Processing | Immediate | May require validator query |

### LSM Token Format

LSM tokens follow the denomination format: `{validatorAddress}/{recordId}`. When transferred via IBC to Stride, they become IBC vouchers with the standard `ibc/` prefix.

**Sources:** [x/stakeibc/keeper/msg\_server.go314-388](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L314-L388)

---

## Transaction Flow

**Diagram: LSM Liquid Staking Two-Phase Transaction Flow**

The transaction is split into two phases to accommodate validator slash checking:

1. **Start Phase**: Validates the request and creates an LSM token deposit record
2. **Finish Phase**: Completes the transaction by minting stTokens and initiating detokenization

**Sources:** [x/stakeibc/keeper/msg\_server.go332-388](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L332-L388) [x/stakeibc/keeper/lsm\_liquid\_stake.go137-197](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L137-L197)

---

## Message Structure

### MsgLSMLiquidStake

**Diagram: LSM Liquid Stake Message Structure**

The `TransactionComplete` field in the response indicates whether the transaction finished synchronously (`true`) or requires an ICQ callback to complete (`false`).

**Sources:** [x/stakeibc/types/tx.pb.go254-349](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L254-L349) [proto/stride/stakeibc/tx.proto96-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L96-L107)

---

## Start Phase Implementation

### Validation Steps

The `StartLSMLiquidStake` function performs the following validations:

**Diagram: LSM Liquid Stake Validation Steps**

**Sources:** [x/stakeibc/keeper/lsm\_liquid\_stake.go7-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L7-L135)

### Key Functions

| Function | Location | Purpose |
| --- | --- | --- |
| `StartLSMLiquidStake` | [x/stakeibc/keeper/lsm\_liquid\_stake.go7-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L7-L135) | Initiates LSM liquid stake transaction |
| `ParseLSMTokenDenom` | [x/stakeibc/keeper/lsm\_liquid\_stake.go199-233](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L199-L233) | Extracts validator address from LSM token denom |
| `GetValidatorFromLSMTokenDenom` | [x/stakeibc/keeper/lsm\_liquid\_stake.go235-279](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L235-L279) | Retrieves validator object from parsed denom |

---

## LSM Token Deposit Records

LSM deposits are tracked separately from standard deposits using the `LSMTokenDeposit` record type.

**Diagram: LSM Token Deposit Record Structure**

### Status Lifecycle

| Status | Description | Next Status |
| --- | --- | --- |
| `TRANSFER_IN_PROGRESS` | LSM tokens being transferred to Stride | `DEPOSIT_PENDING` or `TRANSFER_FAILED` |
| `DEPOSIT_PENDING` | Awaiting validator slash check | `DETOKENIZATION_QUEUE` |
| `DETOKENIZATION_QUEUE` | Ready to be detokenized | `DETOKENIZATION_IN_PROGRESS` |
| `DETOKENIZATION_IN_PROGRESS` | ICA detokenization transaction submitted | `DETOKENIZED` |
| `DETOKENIZED` | Tokens converted back to native delegation | N/A (record complete) |

**Sources:** [x/records/types/records.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/types/records.pb.go) [x/stakeibc/keeper/lsm\_liquid\_stake.go281-365](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L281-L365)

---

## Finish Phase Implementation

The `FinishLSMLiquidStake` function completes the transaction by minting stTokens for the user.

### Process Flow

**Diagram: Finish Phase Sequence**

The key steps are:

1. **Calculate stToken Amount**: Uses the current redemption rate, just like standard liquid staking
2. **Mint stTokens**: New stTokens are minted to the module account
3. **Transfer to User**: stTokens are sent to the user's address
4. **Update Record**: LSM deposit status advances to prepare for detokenization
5. **Queue Detokenization**: Record is added to the pending detokenizations list

**Sources:** [x/stakeibc/keeper/lsm\_liquid\_stake.go454-577](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L454-L577)

---

## Validator Slash Checking

To protect against slashed validators, Stride periodically queries the validator's shares-to-tokens rate via ICQ.

### Slash Check Trigger Logic

**Diagram: Validator Slash Check Decision Flow**

### Key Parameters

| Parameter | Purpose | Set By |
| --- | --- | --- |
| `ValidatorSlashQueryThreshold` | Percentage threshold for triggering queries | Module params |
| `SlashQueryCheckpoint` | Delegation amount at which query is needed | Calculated from total delegations × threshold |
| `SlashQueryProgressTracker` | Cumulative LSM deposits since last query | Updated on each deposit |

The validator is queried when the cumulative LSM deposits reach the checkpoint threshold, ensuring that large deposits don't proceed without verifying the validator hasn't been slashed.

**Sources:** [x/stakeibc/keeper/lsm\_liquid\_stake.go137-197](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L137-L197) [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

---

## Detokenization Process

After stTokens are minted, the LSM tokens must be converted back to native delegations on the host chain through a process called detokenization.

### ICA Detokenization Transaction

**Diagram: Detokenization Sequence**

### Detokenization Message

The `MsgRedeemTokensForShares` message is the host chain's staking module message that converts LSM tokens back to native delegations:

```
MsgRedeemTokensForShares {
  DelegatorAddress: <delegation ICA address>
  Amount: <LSM token amount>
}
```

This transaction is batched and executed during epoch processing via the delegation ICA account.

**Sources:** [x/stakeibc/keeper/lsm\_liquid\_stake.go579-688](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L579-L688)

---

## CLI Commands

### lsm-liquid-stake

Converts LSM tokenized shares to stTokens.

**Parameters:**

- `amount`: Amount of LSM tokens to liquid stake
- `lsm-token-denom`: The IBC denomination of the LSM token on Stride (starts with `ibc/`)

**Example:**

**Response Fields:**

- `transaction_complete`: Boolean indicating if the transaction finished immediately (`true`) or requires an ICQ callback (`false`)

**Sources:** [x/stakeibc/client/cli/tx.go98-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L98-L130)

---

## Host Zone Configuration

For LSM liquid staking to be available on a host zone, the following must be configured:

**Diagram: LSM Host Zone Configuration Requirements**

The `lsm_liquid_stake_enabled` flag is set during host zone registration via the `MsgRegisterHostZone` message.

**Sources:** [x/stakeibc/types/host\_zone.pb.go144](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L144-L144) [proto/stride/stakeibc/host\_zone.proto136](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L136-L136)

---

## Error Handling

### Common Error Conditions

| Error | Condition | Error Code |
| --- | --- | --- |
| `ErrInvalidLSMTokenBaseDenom` | LSM token denom format is invalid | Validation failure |
| `ErrLSMLiquidStakeDisabled` | Host zone has LSM disabled | Host zone check |
| `ErrValidatorNotFound` | Validator address from LSM token not found | Validator lookup |
| `ErrInvalidLSMTokenBaseDenom` | Cannot parse validator address from denom | Token parsing |
| `ErrRedemptionRateOutsideSafetyBounds` | Redemption rate exceeds safety bounds | Rate validation |

**Sources:** [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go) [x/stakeibc/keeper/lsm\_liquid\_stake.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go)

---

## Integration with Epoch System

LSM detokenization is triggered automatically during Stride epoch processing.

**Diagram: LSM Detokenization in Epoch Processing**

The detokenization process runs alongside normal delegation operations, ensuring that LSM tokens are converted back to native delegations efficiently.

**Sources:** [x/stakeibc/keeper/hooks.go66-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L66-L69) [x/stakeibc/keeper/lsm\_liquid\_stake.go579-688](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go#L579-L688)

---

## Data Flow Summary

**Diagram: End-to-End LSM Liquid Staking Data Flow**

**Sources:** [x/stakeibc/keeper/lsm\_liquid\_stake.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go) [x/stakeibc/keeper/msg\_server.go332-388](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L332-L388)
