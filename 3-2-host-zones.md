# Host Zones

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

## Overview

A **Host Zone** is the core data structure in Stride's liquid staking system that represents a remote blockchain where users can liquid stake tokens. Each host zone corresponds to one blockchain in the Cosmos ecosystem (e.g., Cosmos Hub, Osmosis, Juno) and tracks all information necessary to manage liquid staking operations for that chain, including IBC connection details, validator sets, interchain accounts, redemption rates, and safety parameters.

This page covers the host zone data structure, lifecycle, and management operations. For information about the actual liquid staking process that uses host zones, see [Liquid Staking Overview](/3-1-liquid-staking-overview). For epoch-driven operations that act on host zones, see [Epochs and Time-Based Operations](/3-3-epochs-and-time-based-operations). For details on redemption rate calculations, see [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds).

## Host Zone Data Structure

The `HostZone` message is defined in protobuf and contains all configuration and state for a liquid staking zone. The structure is organized into several logical groups:

### Core Identifiers

| Field | Type | Description |
| --- | --- | --- |
| `chain_id` | string | Unique identifier for the host chain (e.g., "cosmoshub-4", "osmosis-1") |
| `bech32prefix` | string | Address prefix for the host chain (e.g., "cosmos", "osmo") |
| `connection_id` | string | IBC connection ID from Stride to the host zone |
| `transfer_channel_id` | string | IBC transfer channel ID from Stride to the host zone |

### Token Denominations

| Field | Type | Description |
| --- | --- | --- |
| `host_denom` | string | Native token denomination on the host chain (e.g., "uatom") |
| `ibc_denom` | string | IBC hash of the host token on Stride (e.g., "ibc/xxx...") |

### Interchain Account Addresses

Host zones maintain multiple ICA addresses on the remote chain, each with a specific purpose:

| Field | Type | Purpose |
| --- | --- | --- |
| `deposit_address` | string | Module account on Stride that holds native tokens during liquid stake |
| `delegation_ica_address` | string | ICA on host zone for staking and unstaking operations |
| `withdrawal_ica_address` | string | ICA on host zone for collecting staking rewards |
| `redemption_ica_address` | string | ICA on host zone that receives unbonded tokens |
| `fee_ica_address` | string | ICA on host zone for commission collection |
| `community_pool_deposit_ica_address` | string | ICA that receives community pool tokens for liquid staking or redemption |
| `community_pool_return_ica_address` | string | ICA that returns tokens to community pool after operations |
| `community_pool_stake_holding_address` | string | Module account on Stride for community pool liquid stakes |
| `community_pool_redeem_holding_address` | string | Module account on Stride for community pool redemptions |
| `community_pool_treasury_address` | string | Optional treasury address for community pool proceeds |

### Validators and Delegation

| Field | Type | Description |
| --- | --- | --- |
| `validators` | []\*Validator | List of validators delegated to (see [Validator Management](/5-4-validator-management)) |
| `total_delegations` | Int | Total amount of tokens delegated on the host zone |

### Redemption Rate Parameters

| Field | Type | Description |
| --- | --- | --- |
| `redemption_rate` | LegacyDec | Current redemption rate (native tokens per stToken) |
| `last_redemption_rate` | LegacyDec | Redemption rate from the previous epoch |
| `min_redemption_rate` | LegacyDec | Outer minimum bound (governance-controlled) |
| `max_redemption_rate` | LegacyDec | Outer maximum bound (governance-controlled) |
| `min_inner_redemption_rate` | LegacyDec | Inner minimum bound (admin-controlled, causes halt if exceeded) |
| `max_inner_redemption_rate` | LegacyDec | Inner maximum bound (admin-controlled, causes halt if exceeded) |

### Configuration and State

| Field | Type | Description |
| --- | --- | --- |
| `unbonding_period` | uint64 | Unbonding period in days (e.g., 21 for Cosmos Hub) |
| `max_messages_per_ica_tx` | uint64 | Maximum messages in a single ICA transaction |
| `lsm_liquid_stake_enabled` | bool | Whether Liquid Staking Module (LSM) is enabled |
| `redemptions_enabled` | bool | Whether redemptions are allowed (used during migrations) |
| `halted` | bool | Whether the host zone is halted (stops operations) |
| `deprecated` | bool | Documentation flag indicating zone is no longer in use |
| `community_pool_rebate` | \*CommunityPoolRebate | Optional fee rebate configuration |

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [x/stakeibc/types/host\_zone.pb.go71-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L153)

### Host Zone Data Structure Diagram

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146)

## Host Zone Registration

Host zones are registered through the `MsgRegisterHostZone` message, which initializes all the required infrastructure for a new liquid staking zone.

### Registration Process

**Sources:** [x/stakeibc/keeper/msg\_server.go40-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L40-L43) [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221)

### Registration Message Fields

The `MsgRegisterHostZone` includes:

- `connection_id`: IBC connection from Stride to host zone
- `host_denom`: Native token on host chain (e.g., "uatom")
- `bech32prefix`: Address prefix for host chain
- `ibc_denom`: IBC denomination on Stride
- `transfer_channel_id`: Transfer channel for tokens
- `unbonding_period`: Unbonding period in days
- `min_redemption_rate` / `max_redemption_rate`: Outer safety bounds
- `lsm_liquid_stake_enabled`: Enable LSM liquid staking
- `community_pool_treasury_address`: Optional treasury address
- `max_messages_per_ica_tx`: ICA transaction message limit

**Sources:** [proto/stride/stakeibc/tx.proto138-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L138-L166) [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221)

## Storage and Retrieval

Host zones are stored in the keeper's KV store with the chain ID as the key.

### Storage Operations

**Sources:** [x/stakeibc/keeper/host\_zone.go23-42](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L23-L42)

### Lookup Functions

The keeper provides several convenience functions for retrieving host zones:

| Function | Purpose |
| --- | --- |
| `GetHostZone(ctx, chainId)` | Returns host zone by chain ID, found bool |
| `GetActiveHostZone(ctx, chainId)` | Returns host zone if found and not halted, error otherwise |
| `GetHostZoneFromHostDenom(ctx, denom)` | Looks up host zone by native denom |
| `GetHostZoneFromIBCDenom(ctx, denom)` | Looks up host zone by IBC denom |
| `GetHostZoneFromTransferChannelID(ctx, channelID)` | Looks up host zone by transfer channel |
| `GetAllHostZone(ctx)` | Returns all registered host zones |
| `GetAllActiveHostZone(ctx)` | Returns all non-halted host zones |

**Sources:** [x/stakeibc/keeper/host\_zone.go30-195](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L30-L195)

## Halted and Deprecated States

Host zones can be in a **halted** or **deprecated** state, which affects their operation:

### Halted State

When `halted = true`, the host zone stops processing new operations:

- Liquid stakes are rejected with `ErrHaltedHostZone`
- Redemptions are blocked
- Epoch-driven operations skip the host zone

A host zone becomes halted when:

- Redemption rate exceeds inner safety bounds
- Manually set via deprecation

**Sources:** [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234) [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54)

### Deprecated State

The `deprecated` field is a documentation flag that indicates a host zone is no longer in use. Unlike `halted`, it doesn't affect functionality directly, but deprecation also sets `halted = true`.

**Sources:** [x/stakeibc/keeper/msg\_server.go66-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L66-L85) [proto/stride/stakeibc/host\_zone.proto140-144](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L140-L144)

## Interchain Account Management

Each host zone maintains multiple interchain accounts (ICAs) on the remote chain, each serving a specific purpose in the liquid staking workflow.

### ICA Architecture

**Sources:** [proto/stride/stakeibc/host\_zone.proto44-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L44-L81) [x/stakeibc/keeper/host\_zone.go134-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L134-L176)

### ICA Account Purposes

| Account | Owner String Format | Purpose |
| --- | --- | --- |
| Delegation ICA | `{chainId}.DELEGATION` | Executes delegation, undelegation, and redelegation transactions |
| Withdrawal ICA | `{chainId}.WITHDRAWAL` | Claims staking rewards from validators |
| Redemption ICA | `{chainId}.REDEMPTION` | Receives tokens after unbonding completes |
| Fee ICA | `{chainId}.FEE` | Collects protocol fees and transfers to Stride |
| Community Pool Deposit ICA | `{chainId}.COMMUNITY_POOL_DEPOSIT` | Receives tokens from community pool for staking/redemption |
| Community Pool Return ICA | `{chainId}.COMMUNITY_POOL_RETURN` | Returns processed tokens back to community pool |

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548)

### ICA Restoration

If an ICA channel is closed, it can be restored using `MsgRestoreInterchainAccount`:

Example:

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548)

## Host Zone Management Operations

### Update Parameters

The `MsgUpdateHostZoneParams` allows governance to update host zone configuration:

**Sources:** [x/stakeibc/keeper/msg\_server.go45-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L45-L64)

### Resume Halted Zone

A halted host zone (excluding deprecated zones) can be resumed using `MsgResumeHostZone`:

This sets `halted = false`, allowing operations to continue.

**Sources:** [x/stakeibc/client/cli/tx.go716-743](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L716-L743)

### Deprecate Host Zone

Governance can deprecate a host zone using `MsgDeprecateHostZone`:

This sets both `halted = true` and `deprecated = true`. Once deprecated, the zone cannot be resumed.

**Sources:** [x/stakeibc/keeper/msg\_server.go66-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L66-L85) [x/stakeibc/types/message\_deprecate\_host\_zone.go1-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go#L1-L48)

### Unregister Host Zone

The internal `UnregisterHostZone` function completely removes a host zone from state, including:

- Burning all outstanding stTokens
- Removing module accounts
- Cleaning up deposit records, epoch unbonding records, and user redemption records
- Removing rate limit whitelists

This is a destructive operation typically only used during migrations or cleanup.

**Sources:** [x/stakeibc/keeper/host\_zone.go112-184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L112-L184)

## Redemption Rate and Safety Bounds

Each host zone tracks redemption rates with inner and outer safety bounds. When the redemption rate exceeds inner bounds, the host zone is automatically halted.

### Redemption Rate Structure

The constraint hierarchy is: `min_redemption_rate ≤ min_inner_redemption_rate ≤ redemption_rate ≤ max_inner_redemption_rate ≤ max_redemption_rate`

**Sources:** [proto/stride/stakeibc/host\_zone.proto99-126](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L99-L126)

### Update Inner Bounds

Inner bounds can be updated by admins using `MsgUpdateInnerRedemptionRateBounds`:

The new bounds must still fall within the outer bounds set by governance.

**Sources:** [x/stakeibc/client/cli/tx.go683-714](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L683-L714) [proto/stride/stakeibc/tx.proto58-76](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L58-L76)

## Validator Integration

Host zones maintain a list of validators that delegations are distributed across. Each validator has a weight determining its share of delegations.

### Validator Operations

For complete details on validator management, see [Validator Management](/5-4-validator-management).

**Sources:** [x/stakeibc/keeper/msg\_server.go87-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L162)

### Target Delegation Calculation

The function `GetTargetValAmtsForHostZone` distributes a total delegation amount across validators according to their weights:

This is used during delegation and rebalancing operations to maintain the desired distribution.

**Sources:** [x/stakeibc/keeper/host\_zone.go231-281](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L231-L281)

## Community Pool Rebate

Host zones can optionally configure a community pool rebate, which provides fee rebates for large community pool liquid stakes:

### CommunityPoolRebate Structure

The rebate tracks:

- `rebate_rate`: Rebate percentage as a decimal (e.g., 0.2 = 20% rebate)
- `liquid_staked_st_token_amount`: Number of stTokens received from the community pool liquid stake

Setting both to zero effectively deletes the rebate.

**Sources:** [proto/stride/stakeibc/host\_zone.proto10-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L10-L23) [x/stakeibc/client/cli/tx.go745-788](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L745-L788)

## Host Zone State Queries

Host zones can be queried through the CLI and gRPC:

### CLI Query Examples

**Sources:** [x/stakeibc/keeper/host\_zone.go198-205](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L198-L205)

---

**Key Takeaways:**

1. **Host Zones** are the central data structure for managing liquid staking on remote chains
2. Each host zone maintains **multiple ICA addresses** for different operations (delegation, withdrawal, redemption, fees, community pool)
3. **Redemption rates** are protected by dual safety bounds (outer/inner), with inner bounds triggering automatic halts
4. Host zones track **validator sets** with weights for delegation distribution
5. Host zones can be **halted** (temporary, resumable) or **deprecated** (permanent, governance-only)
6. The **registration process** sets up all required ICAs and module accounts
7. Storage uses chain ID as the key, with multiple lookup helpers available
