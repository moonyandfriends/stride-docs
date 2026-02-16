# Trade Routes

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Overview

Trade Routes is a system within the StakeIBC module that enables automated conversion of reward tokens earned from liquid staking back into the host zone's native tokens. When users liquid stake assets, the host zone validators earn staking rewards, which may be denominated in tokens different from the native host zone token. Trade Routes facilitates converting these reward tokens (e.g., USDC on Osmosis) back to the native staking token (e.g., ATOM) through automated trading operations on decentralized exchanges.

This system uses Interchain Accounts (ICA) to execute trades on remote chains and manages permissions through Cosmos SDK's authz module to allow designated addresses to trade on behalf of Stride-controlled accounts.

For information about the broader reward collection process, see [Epoch-Driven Operations](/5-5-epoch-driven-operations). For ICA callback handling after trades complete, see [ICA Callback System](/5-6-ica-callback-system).

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838) [proto/stride/stakeibc/tx.proto42-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L42-L51)

## System Architecture

Trade Routes operates through a coordinated system of Interchain Accounts and permission management to facilitate cross-chain token conversions.

### Trade Route Lifecycle

**Sources:** [proto/stride/stakeibc/tx.proto42-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L42-L51) [x/stakeibc/handler.go72-80](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L72-L80)

### ICA Account Structure for Trade Routes

Trade Routes utilize specialized ICA accounts on the trading chain (e.g., Osmosis) to custody and convert reward tokens:

| Account Type | Owner Format | Purpose |
| --- | --- | --- |
| CONVERTER\_TRADE | `{chainId}.{rewardDenom}-{hostDenom}.CONVERTER_TRADE` | Holds reward tokens and executes swap transactions |
| CONVERTER\_UNWIND | `{chainId}.{rewardDenom}-{hostDenom}.CONVERTER_UNWIND` | Receives native tokens after swap and transfers back to Stride |

**Example:** For converting USDC rewards to DYDX on dYdX mainnet:

- Trade ICA Owner: `dydx-mainnet-1.uusdc-udydx.CONVERTER_TRADE`
- Unwind ICA Owner: `dydx-mainnet-1.uusdc-udydx.CONVERTER_UNWIND`

**Sources:** [x/stakeibc/client/cli/tx.go517-519](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L517-L519)

## Trade Controller Permissions

### Permission Management System

The `MsgToggleTradeController` message manages trading permissions through the following flow:

1. **Grant Permission**: Submits an ICA transaction to the trading chain that executes `MsgGrant` from the authz module, allowing a specified address to execute swap messages on behalf of the trade ICA
2. **Revoke Permission**: Submits an ICA transaction that executes `MsgRevoke` to remove trading permissions from an address

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838) [x/stakeibc/types/tx.pb.go36-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L36-L61)

### ToggleTradeController Message Structure

**Message Fields:**

- `creator`: Address submitting the transaction (must be authorized admin)
- `chain_id`: Trading chain identifier (e.g., "osmosis-1")
- `permission_change`: Either `GRANT` (0) or `REVOKE` (1)
- `address`: The address receiving or losing trade permissions
- `legacy`: Boolean flag to use legacy Osmosis swap message from GAMM module

**Sources:** [proto/stride/stakeibc/tx.proto290-329](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L290-L329) [x/stakeibc/types/tx.pb.go36-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L36-L61)

## CLI Commands

### Toggle Trade Controller

**Parameters:**

- `trade-chain-id`: Chain ID of the trading chain (e.g., "osmosis-1")
- `grant|revoke`: Permission change action
- `address`: Address to grant or revoke permissions

**Flags:**

- `--legacy`: Use legacy Osmosis swap message from gamm module

**Example - Grant Permissions:**

**Example - Revoke Permissions:**

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838)

## Trade Route Messages

### Message Service Definitions

The following RPC methods are available for managing trade routes:

| RPC Method | Message Type | Purpose |
| --- | --- | --- |
| CreateTradeRoute | MsgCreateTradeRoute | Establish a new reward token conversion path |
| DeleteTradeRoute | MsgDeleteTradeRoute | Remove an existing trade route |
| UpdateTradeRoute | MsgUpdateTradeRoute | Modify trade route parameters |
| ToggleTradeController | MsgToggleTradeController | Grant or revoke trading permissions |

**Sources:** [proto/stride/stakeibc/tx.proto42-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L42-L51) [x/stakeibc/types/codec.go29-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L29-L31)

### Handler Registration

**Sources:** [x/stakeibc/handler.go72-86](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L72-L86)

## Integration with Liquid Staking

Trade Routes integrate with the broader liquid staking workflow:

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838)

## Restore Interchain Account

If an ICA channel closes, trade route accounts can be restored using the standard ICA restoration mechanism with the proper owner format:

**For Trade Route Accounts:**

The account owner format distinguishes trade route ICAs from host zone ICAs through the inclusion of the token pair (`{rewardDenom}-{hostDenom}`) in the owner string.

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548)

## Codec Registration

All trade route message types are registered in the module codec for proper serialization:

**Sources:** [x/stakeibc/types/codec.go29-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L29-L35)
