# CLI Commands

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This document provides a comprehensive reference for all Command Line Interface (CLI) commands available in the `stakeibc` module. These commands enable users to interact with Stride's liquid staking functionality, administrators to manage host zones and validators, and operators to maintain system health.

For information about the underlying message types and transaction processing, see [Transaction Processing](/4-5-transaction-processing). For details on the liquid staking flow, see [Liquid Staking Flow](/5-1-liquid-staking-flow).

## Command Organization

All `stakeibc` commands are invoked through the `strided tx stakeibc` subcommand. The commands are registered in the `GetTxCmd()` function, which serves as the central registry for all transaction commands in the module.

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

### Message Flow Architecture

CLI commands generate message types that are processed by the message server:

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/keeper/msg\_server.go1-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L348)

## End User Commands

These commands are intended for users performing liquid staking operations.

### liquid-stake

Stakes native tokens from a host zone and mints stTokens.

**Syntax:**

```
strided tx stakeibc liquid-stake [amount] [hostDenom] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of native tokens to stake (e.g., "1000000") |
| `hostDenom` | String | Native denomination on the host zone (e.g., "uatom") |

**Behavior:**

1. Converts the amount string to `sdkmath.Int` type
2. Constructs `MsgLiquidStake` with user address, amount, and host denom
3. Validates the message via `ValidateBasic()`
4. Broadcasts transaction to the network

**Example:**

**Message Type:** `MsgLiquidStake` contains `Creator` (user address), `Amount`, and `HostDenom` fields.

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96) [x/stakeibc/types/tx.pb.go157-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L157-L209)

---

### lsm-liquid-stake

Liquid stakes LSM (Liquid Staking Module) tokenized shares.

**Syntax:**

```
strided tx stakeibc lsm-liquid-stake [amount] [lsm-token-denom] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of LSM tokens to liquid stake |
| `lsm-token-denom` | String | IBC denomination of LSM tokenized shares |

**Behavior:**

1. Parses amount as `sdkmath.Int`
2. Creates `MsgLSMLiquidStake` with LSM token IBC denomination
3. Transaction may be asynchronous if validator slash check is required
4. Response includes `TransactionComplete` flag indicating completion status

**Example:**

**Response:** Returns `MsgLSMLiquidStakeResponse` with `transaction_complete` boolean indicating whether the transaction completed immediately or requires ICQ callback.

**Sources:** [x/stakeibc/client/cli/tx.go98-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L98-L130) [x/stakeibc/keeper/msg\_server.go332-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L332-L348)

---

### redeem-stake

Burns stTokens to initiate redemption of native tokens.

**Syntax:**

```
strided tx stakeibc redeem-stake [amount] [hostZoneID] [receiver] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of stTokens to redeem |
| `hostZoneID` | String | Chain ID of the host zone (e.g., "cosmoshub-4") |
| `receiver` | String | Address to receive native tokens after unbonding |

**Behavior:**

1. Burns stTokens from user's account
2. Creates user redemption record
3. Native tokens will be claimable after unbonding period
4. Receiver address must be valid bech32 address

**Example:**

**Unbonding Period:** Tokens become claimable after the host zone's unbonding period (typically 21 days on mainnet).

**Sources:** [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [x/stakeibc/types/tx.pb.go448-507](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L448-L507)

---

### claim-undelegated-tokens

Claims native tokens after the unbonding period completes.

**Syntax:**

```
strided tx stakeibc claim-undelegated-tokens [host-zone] [epoch] [receiver] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `epoch` | Uint64 | Epoch number when redemption was initiated |
| `receiver` | String | Receiver address specified during redemption |

**Behavior:**

1. Looks up user redemption record by `{chain_id}.{epoch}.{receiver}` key
2. Verifies unbonding period has completed
3. Transfers native tokens from redemption ICA to receiver via IBC
4. Removes the user redemption record

**Example:**

**Record Key:** User redemption records use composite key format: `{hostZoneId}.{epochNumber}.{receiver}`.

**Sources:** [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294) [x/stakeibc/types/tx.pb.go630-697](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L630-L697)

---

## Administrative Commands

These commands require elevated privileges and are used to configure and manage host zones and validators.

### register-host-zone

Registers a new host zone for liquid staking.

**Syntax:**

```
strided tx stakeibc register-host-zone [connection-id] [host-denom] [bech32prefix] \
  [ibc-denom] [channel-id] [unbonding-period] [lsm-enabled] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `connection-id` | String | IBC connection ID to the host zone |
| `host-denom` | String | Native denom on host zone (e.g., "uatom") |
| `bech32prefix` | String | Bech32 prefix for host zone addresses (e.g., "cosmos") |
| `ibc-denom` | String | IBC denom of native token on Stride |
| `channel-id` | String | IBC transfer channel ID |
| `unbonding-period` | Uint64 | Unbonding period in seconds |
| `lsm-enabled` | Bool | Whether LSM liquid staking is enabled |

**Optional Flags:**

| Flag | Type | Description | Default |
| --- | --- | --- | --- |
| `--min-redemption-rate` | Dec | Minimum outer redemption rate bound | "0" |
| `--max-redemption-rate` | Dec | Maximum outer redemption rate bound | "0" |
| `--community-pool-treasury-address` | String | Optional treasury address | "" |
| `--max-messages-per-ica-tx` | Uint64 | Max ICA messages per transaction | 0 |

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221) [x/stakeibc/types/tx.pb.go546-559](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L546-L559)

---

### add-validators

Adds validators to a host zone's validator set.

**Syntax:**

```
strided tx stakeibc add-validators [host-zone] [validator-list-file] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `validator-list-file` | String | Path to JSON file containing validators |

**JSON File Format:**

**Behavior:**

1. Parses validator list from JSON file
2. Adds each validator to host zone
3. Submits ICQ to query validator sharesToTokens rate
4. Validates total validator weights don't exceed weight cap

**Example:**

**Weight Cap:** Validators are subject to a 10% weight cap to prevent excessive concentration. The cap is enforced after all validators in the message are added.

**Sources:** [x/stakeibc/client/cli/tx.go329-372](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L372) [x/stakeibc/keeper/msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L107)

---

### change-validator-weight

Updates the weight of a single validator.

**Syntax:**

```
strided tx stakeibc change-validator-weight [host-zone] [address] [weight] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `address` | String | Validator operator address |
| `weight` | Uint64 | New delegation weight |

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go375-415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L375-L415)

---

### change-validator-weights

Updates weights for multiple validators simultaneously.

**Syntax:**

```
strided tx stakeibc change-validator-weights [host-zone] [validator-weight-file] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `validator-weight-file` | String | Path to JSON file with weight updates |

**JSON File Format:**

**Example:**

**Validation:** After updating weights, the system checks that no validator exceeds the weight cap.

**Sources:** [x/stakeibc/client/cli/tx.go427-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L427-L471) [x/stakeibc/keeper/msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L120-L152)

---

### delete-validator

Removes a validator from a host zone.

**Syntax:**

```
strided tx stakeibc delete-validator [host-zone] [address] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `address` | String | Validator operator address to remove |

**Behavior:**

1. Verifies validator has zero delegation
2. Removes validator from host zone's validator list
3. Cleans up associated state

**Example:**

**Prerequisite:** Validator must have zero delegated tokens before removal.

**Sources:** [x/stakeibc/client/cli/tx.go473-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L473-L502) [x/stakeibc/keeper/msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L109-L118)

---

## Operational Commands

These commands are used for system maintenance and operational tasks.

### rebalance-validators

Rebalances delegations across validators to match target weights.

**Syntax:**

```
strided tx stakeibc rebalance-validators [host-zone] [num-to-rebalance] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `num-to-rebalance` | Uint64 | Number of validators to rebalance |

**Behavior:**

1. Calculates target delegation amounts based on validator weights
2. Identifies validators over/under their target allocations
3. Submits ICA redelegation messages to rebalance
4. Processes specified number of validators per invocation

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go296-327](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L296-L327) [x/stakeibc/keeper/msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L154-L162)

---

### restore-interchain-account

Restores a closed ICA channel by re-registering the interchain account.

**Syntax:**

```
strided tx stakeibc restore-interchain-account [chain-id] [connection-id] [account-owner] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `connection-id` | String | IBC connection ID |
| `account-owner` | String | Account owner identifier |

**Account Owner Formats:**

- **Host Zone ICA:** `{chainId}.{accountType}`
  - Example: `cosmoshub-4.DELEGATION`
- **Trade Route ICA:** `{chainId}.{rewardDenom}-{hostDenom}.{accountType}`
  - Example: `dydx-mainnet-1.uusdc-udydx.CONVERTER_TRADE`

**Valid Account Types:** `DELEGATION`, `FEE`, `WITHDRAWAL`, `REDEMPTION`, `CONVERTER_UNWIND`, `CONVERTER_TRADE`

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548)

---

### close-delegation-channel

Closes a delegation ICA channel (admin-only operation).

**Syntax:**

```
strided tx stakeibc close-delegation-channel [chain-id] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |

**Example:**

**Use Case:** Used when a delegation channel needs to be closed for maintenance or migration.

**Sources:** [x/stakeibc/client/cli/tx.go550-583](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L550-L583)

---

### update-delegation

Manually triggers an update of validator delegation state.

**Syntax:**

```
strided tx stakeibc update-delegation [chainid] [valoper] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `valoper` | String | Validator operator address |

**Behavior:**
Submits an ICQ to update the validator's sharesToTokens exchange rate.

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go585-614](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L585-L614)

---

### calibrate-delegation

Calibrates delegation amounts for a validator based on sharesToTokens rate.

**Syntax:**

```
strided tx stakeibc calibrate-delegation [chainid] [valoper] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `valoper` | String | Validator operator address |

**Behavior:**

1. Queries current sharesToTokens rate
2. Recalculates delegation amount based on shares
3. Updates validator state with calibrated amounts

**Example:**

**Use Case:** Corrects delegation tracking when sharesToTokens rate changes significantly.

**Sources:** [x/stakeibc/client/cli/tx.go616-645](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L616-L645)

---

### clear-balance

Transfers accumulated fee tokens from fee ICA to Stride.

**Syntax:**

```
strided tx stakeibc clear-balance [chain-id] [amount] [channel-id] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `amount` | Int | Amount of tokens to transfer |
| `channel-id` | String | IBC transfer channel ID |

**Behavior:**

1. Constructs IBC transfer message from fee ICA
2. Transfers tokens to Stride fee account
3. Uses configurable timeout parameter `KeyFeeTransferTimeoutNanos`

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go647-681](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L647-L681) [x/stakeibc/keeper/msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L164-L209)

---

### set-redemption-rate-bounds

Updates the inner redemption rate bounds for a host zone.

**Syntax:**

```
strided tx stakeibc set-redemption-rate-bounds [chainid] [min-bound] [max-bound] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `min-bound` | Dec | Minimum inner redemption rate |
| `max-bound` | Dec | Maximum inner redemption rate |

**Behavior:**

1. Validates bounds are within outer bounds (governance-controlled)
2. Updates `MinInnerRedemptionRate` and `MaxInnerRedemptionRate`
3. Host zone is halted if redemption rate exceeds these bounds

**Example:**

**Bounds Hierarchy:**

- **Outer bounds:** Set via governance, cannot be exceeded by inner bounds
- **Inner bounds:** Set via this command, trigger halting if violated

**Sources:** [x/stakeibc/client/cli/tx.go683-714](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L683-L714)

---

### resume-host-zone

Resumes a halted host zone.

**Syntax:**

```
strided tx stakeibc resume-host-zone [chainid] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone to resume |

**Behavior:**
Sets the `Halted` flag to `false`, allowing liquid staking operations to resume.

**Example:**

**Prerequisite:** The underlying issue that caused the halt (e.g., redemption rate violation) must be resolved first.

**Sources:** [x/stakeibc/client/cli/tx.go716-743](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L716-L743)

---

### set-rebate

Registers or updates a community pool rebate configuration.

**Syntax:**

```
strided tx stakeibc set-rebate [chain-id] [rebate-rate] [liquid-staked-sttoken-amount] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `rebate-rate` | Dec | Rebate percentage as decimal (e.g., 0.2 for 20%) |
| `liquid-staked-sttoken-amount` | Int | Amount liquid staked (in stTokens) |

**Behavior:**

1. Creates or updates `CommunityPoolRebate` for the host zone
2. If rebate rate is 0.0 or liquid stake amount is 0, deletes the rebate
3. Rebate applies to community pool liquid staking fees

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go745-788](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L745-L788)

---

### toggle-trade-controller

Grants or revokes trading permissions for trade ICA controllers.

**Syntax:**

```
strided tx stakeibc toggle-trade-controller [trade-chain-id] [grant|revoke] [address] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `trade-chain-id` | String | Chain ID where trading occurs |
| `permission-change` | Enum | Either "grant" or "revoke" |
| `address` | String | Address to grant/revoke permissions |

**Optional Flags:**

| Flag | Type | Description | Default |
| --- | --- | --- | --- |
| `--legacy` | Bool | Use legacy Osmosis gamm swap message | false |

**Behavior:**

1. Submits ICA transaction with authz grant/revoke message
2. Grants allow specified address to execute trades on behalf of trade ICA
3. Legacy flag switches between modern and legacy swap messages

**Example:**

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838)

---

## Command Registration Flow

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

---

## Message Type Mapping

The table below maps CLI commands to their corresponding message types and handler functions:

| CLI Command | Message Type | Handler Function | File Reference |
| --- | --- | --- | --- |
| `liquid-stake` | `MsgLiquidStake` | `msgServer.LiquidStake()` | [msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L222-L307) |
| `lsm-liquid-stake` | `MsgLSMLiquidStake` | `msgServer.LSMLiquidStake()` | [msg\_server.go332-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L332-L348) |
| `redeem-stake` | `MsgRedeemStake` | `msgServer.RedeemStake()` | [msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L309-L312) |
| `claim-undelegated-tokens` | `MsgClaimUndelegatedTokens` | `msgServer.ClaimUndelegatedTokens()` | [handler.go42-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L42-L44) |
| `register-host-zone` | `MsgRegisterHostZone` | `msgServer.RegisterHostZone()` | [msg\_server.go40-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L40-L43) |
| `add-validators` | `MsgAddValidators` | `msgServer.AddValidators()` | [msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L87-L107) |
| `change-validator-weight` | `MsgChangeValidatorWeights` | `msgServer.ChangeValidatorWeight()` | [msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L120-L152) |
| `delete-validator` | `MsgDeleteValidator` | `msgServer.DeleteValidator()` | [msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L109-L118) |
| `rebalance-validators` | `MsgRebalanceValidators` | `msgServer.RebalanceValidators()` | [msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L154-L162) |
| `restore-interchain-account` | `MsgRestoreInterchainAccount` | `msgServer.RestoreInterchainAccount()` | [handler.go57-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L57-L59) |
| `close-delegation-channel` | `MsgCloseDelegationChannel` | `msgServer.CloseDelegationChannel()` | [handler.go51-53](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L51-L53) |
| `update-delegation` | `MsgUpdateValidatorSharesExchRate` | `msgServer.UpdateValidatorSharesExchRate()` | [handler.go60-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L60-L62) |
| `calibrate-delegation` | `MsgCalibrateDelegation` | `msgServer.CalibrateDelegation()` | [handler.go63-65](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L63-L65) |
| `clear-balance` | `MsgClearBalance` | `msgServer.ClearBalance()` | [msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L164-L209) |
| `set-redemption-rate-bounds` | `MsgUpdateInnerRedemptionRateBounds` | `msgServer.UpdateInnerRedemptionRateBounds()` | [handler.go66-68](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L66-L68) |
| `resume-host-zone` | `MsgResumeHostZone` | `msgServer.ResumeHostZone()` | [handler.go69-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L69-L71) |
| `set-rebate` | `MsgSetCommunityPoolRebate` | `msgServer.SetCommunityPoolRebate()` | [handler.go81-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L81-L83) |
| `toggle-trade-controller` | `MsgToggleTradeController` | `msgServer.ToggleTradeController()` | [handler.go84-86](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L84-L86) |

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/handler.go17-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L17-L92) [x/stakeibc/keeper/msg\_server.go1-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L348)

---

## Command Categories and Access Control

**Access Notes:**

- **Public Commands:** Any user with tokens can execute
- **Admin Commands:** Require governance approval or admin key
- **Operational Commands:** Typically require operator privileges, some require admin

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/types/codec.go12-38](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L12-L38)

---

## Common Flags

All commands support standard Cosmos SDK transaction flags:

| Flag | Description |
| --- | --- |
| `--from` | Name or address of private key with which to sign |
| `--chain-id` | Chain ID of Stride network |
| `--fees` | Fees to pay for transaction |
| `--gas` | Gas limit for transaction |
| `--gas-prices` | Gas prices in decimal format |
| `--node` | RPC node to connect to |
| `--broadcast-mode` | Transaction broadcast mode (sync, async, block) |
| `--yes` | Skip confirmation prompt |

**Example with flags:**

**Sources:** Cosmos SDK standard transaction flags

---

## Error Handling

Common error types returned by CLI commands:

| Error | Cause | Resolution |
| --- | --- | --- |
| `ErrInvalidToken` | Invalid denomination or IBC denom | Verify denom format and host zone registration |
| `ErrHostZoneNotFound` | Host zone doesn't exist | Check chain ID and ensure host zone is registered |
| `ErrHaltedHostZone` | Host zone is halted | Wait for admin to resume host zone |
| `ErrRedemptionRateOutsideSafetyBounds` | Redemption rate exceeded bounds | Contact admin to resolve rate issue |
| `ErrValidatorNotFound` | Validator doesn't exist | Verify validator address and host zone |
| `ErrInsufficientFunds` | Insufficient balance | Check account balance |

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)
