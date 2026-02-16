# IBC Middleware Stack

Relevant source files

- [app/ante\_handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go)
- [app/app.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go)
- [app/apptesting/test\_helpers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go)
- [app/test\_setup.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go)
- [app/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go)
- [app/upgrades/v12/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go)
- [app/upgrades/v14/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go)
- [app/upgrades/v28/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go)
- [app/upgrades/v28/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go)
- [cmd/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/cmd/consumer.go)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

## Purpose and Scope

This document describes the Inter-Blockchain Communication (IBC) middleware stack used in Stride. The middleware stack is a series of composable layers that wrap the core IBC protocol to add enhanced functionality including WebAssembly execution hooks, rate limiting for security, and multi-hop packet forwarding. This architecture enables advanced cross-chain features while maintaining security and flexibility.

For information about how IBC is used for specific liquid staking operations, see [Interchain Accounts (ICA)](/3-5-interchain-accounts-ica). For details on IBC transfer handling and autopilot functionality, see [Autopilot Module](/5-8-autopilot-module).

## Overview

Stride's IBC middleware stack consists of three primary layers that wrap the base IBC transfer functionality. Each middleware layer intercepts IBC packets at different points in the packet lifecycle, enabling specific features while maintaining modularity and composability.

**Middleware Execution Order**: Packets flow from IBC Core through IBC Hooks, then Rate Limiting, then Packet Forward Middleware, and finally to the Transfer application. Each middleware layer can inspect, modify, or reject packets based on its specific logic.

Sources: [app/app.go101-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L101-L109) [go.mod27-29](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L27-L29)

## Middleware Layers

### IBC Hooks

The IBC Hooks middleware enables WebAssembly contract execution during IBC transfer operations. This allows developers to trigger custom logic when tokens are transferred via IBC, enabling composable cross-chain applications.

**Key Components**:

- `IBCHooksKeeper`: Manages hook registration and execution [app/app.go291](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L291-L291)
- `Ics20WasmHooks`: Implements wasm execution hooks for ICS20 transfers [app/app.go295](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L295-L295)
- `HooksICS4Wrapper`: Wraps ICS4 middleware interface [app/app.go296](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L296-L296)

**Store Key**: `ibchookstypes.StoreKey` [app/app.go406](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L406-L406)

**Module Integration**: Added in v22 upgrade [app/upgrades.go470](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L470-L470)

**Memo Format**: The IBC transfer memo field can contain a `wasm` key that specifies contract address and execution message. When present, the hooks middleware routes tokens to the contract and executes it with the provided message.

Sources: [app/app.go104-106](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L104-L106) [app/app.go291](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L291-L291) [app/app.go295-296](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L295-L296) [app/upgrades.go469-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L469-L471)

### Rate Limiting

The Rate Limiting middleware enforces transfer quotas to protect against malicious or erroneous large-value transfers. It tracks the flow of tokens across IBC channels and enforces configurable limits based on the channel's total capacity and time windows.

**Key Components**:

- `RatelimitKeeper`: Manages rate limit state and enforcement [app/app.go315](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L315-L315)
- Store Key: `ratelimittypes.StoreKey` [app/app.go394](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L394-L394)

**Module Integration**: Added in v7 upgrade [app/upgrades.go436-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L436-L438)

**Whitelisted Addresses**: The rate limit module supports whitelisting specific address pairs to bypass rate limits. This is used for system addresses like the fee collector and ICA accounts.

**Configuration Points**:

- `AddDenomToBlacklist`: Completely blocks a denom from IBC transfers [x/stakeibc/types/expected\_keepers.go51-52](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L51-L52)
- `RemoveDenomFromBlacklist`: Removes a denom from the blacklist [x/stakeibc/types/expected\_keepers.go52](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L52-L52)
- `SetWhitelistedAddressPair`: Exempts specific address pairs from rate limits [x/stakeibc/types/expected\_keepers.go53](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L53-L53)
- `RemoveWhitelistedAddressPair`: Removes whitelist exemption [x/stakeibc/types/expected\_keepers.go54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L54-L54)

Sources: [app/app.go107-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L107-L109) [app/app.go315](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L315-L315) [app/upgrades.go436-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L436-L438) [x/stakeibc/types/expected\_keepers.go50-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L50-L55)

### Packet Forward Middleware

The Packet Forward Middleware (PFM) enables multi-hop IBC transfers where packets can be routed through intermediate chains to reach their final destination. This is essential for connecting chains that don't have direct IBC channels.

**Key Components**:

- `PacketForwardKeeper`: Manages multi-hop routing state [app/app.go288](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L288-L288)
- Store Key: `packetforwardtypes.StoreKey` [app/app.go401](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L401-L401)

**Module Integration**: Added in v17 upgrade [app/upgrades.go456-459](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L456-L459)

**Memo Format**: The transfer memo includes a `forward` object specifying the next hop channel, receiver address, and optional retry configuration. The middleware intercepts packets at intermediate chains and automatically forwards them to the next destination.

**Retry Logic**: PFM includes retry mechanisms for failed forwards, storing pending forwards in state and attempting retries according to configured policies.

Sources: [app/app.go101-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L101-L103) [app/app.go288](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L288-L288) [app/upgrades.go456-459](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L456-L459)

## Middleware Stack Initialization

The middleware stack is initialized during application startup in a specific order to ensure proper wrapping and composition of middleware layers.

**Store Key Registration**: All middleware modules require dedicated KV store keys registered at application initialization [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412)

**Module Manager Registration**: Each middleware module is registered with the module manager to participate in genesis initialization, begin/end block execution, and upgrades.

**Version Map**: The middleware modules track consensus versions for coordinated upgrades across the module system.

Sources: [app/app.go371-412](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L371-L412) [app/upgrades.go426-480](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L426-L480)

## Integration with StakeIBC

The IBC middleware stack integrates closely with Stride's core liquid staking functionality through the StakeIBC module.

| Integration Point | Middleware Layer | Purpose |
| --- | --- | --- |
| Whitelisted ICA Addresses | Rate Limiting | Exempts ICA accounts from rate limits for protocol operations [x/stakeibc/keeper/host\_zone.go171-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L171-L175) |
| stToken Blacklisting | Rate Limiting | Can blacklist stTokens during emergencies [x/stakeibc/keeper/host\_zone.go178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L178-L178) |
| Autopilot Memos | IBC Hooks | Enables automatic liquid staking via transfer memos [x/stakeibc/types/expected\_keepers.go42-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L42-L44) |
| Multi-hop Deposits | Packet Forward | Users can liquid stake from chains without direct Stride connection |

**Whitelist Management**: When a host zone is registered, StakeIBC creates whitelist entries for critical address pairs:

- Deposit address ↔ Delegation ICA [x/stakeibc/keeper/host\_zone.go171](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L171-L171)
- Fee ICA ↔ Reward Collector [x/stakeibc/keeper/host\_zone.go172](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L172-L172)
- Community pool ICAs ↔ Holding addresses [x/stakeibc/keeper/host\_zone.go173-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L173-L175)

**Blacklist Management**: During host zone removal, stTokens are added to the rate limit blacklist to prevent transfers [x/stakeibc/keeper/host\_zone.go178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L178-L178)

Sources: [x/stakeibc/keeper/host\_zone.go171-179](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L171-L179) [x/stakeibc/types/expected\_keepers.go42-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L42-L44) [x/stakeibc/types/expected\_keepers.go50-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go#L50-L55)

## Upgrade History

The IBC middleware stack was added incrementally across multiple chain upgrades:

| Upgrade | Version | Middleware Added | Store Changes |
| --- | --- | --- | --- |
| v7 | 2023 Q2 | Rate Limiting | Added `ratelimittypes.StoreKey` [app/upgrades.go436-438](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L436-L438) |
| v17 | 2023 Q4 | Packet Forward | Added `packetforwardtypes.ModuleName` [app/upgrades.go456-459](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L456-L459) |
| v22 | 2024 Q1 | IBC Hooks | Added `ibchookstypes.StoreKey` [app/upgrades.go469-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L469-L471) |

**Migration Strategy**: Each middleware addition required:

1. Store key registration in `StoreUpgrades.Added`
2. Keeper initialization in upgrade handler
3. Genesis state migration if needed
4. Parameter initialization with safe defaults

**ICS Integration**: The v12 upgrade introduced Interchain Security consumer chain functionality, which required coordination with the IBC middleware stack [app/upgrades/v12/upgrades.go1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go#L1-L64)

Sources: [app/upgrades.go426-480](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L426-L480) [app/upgrades/v12/upgrades.go1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go#L1-L64)

## Testing Infrastructure

The middleware stack is tested across multiple environments:

**Unit Tests**: Individual middleware components are tested in isolation with mock keepers and IBC packets.

**Integration Tests**: DockerNet environment includes full IBC middleware stack with relayer connections to multiple chains [testutil/network/network.go1-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go#L1-L182)

**Consumer Chain Testing**: Specialized test utilities create minimal consumer genesis states with IBC configuration [testutil/consumer.go1-37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go#L1-L37)

**IBC Testing Framework**: Uses `ibctesting` package to simulate cross-chain communication [app/apptesting/test\_helpers.go178-219](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L178-L219)

**State Export Testing**: Upgrade tests use mainnet state exports to verify middleware behavior during upgrades [app/upgrades/v28/upgrades\_test.go1-272](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L1-L272)

Sources: [testutil/network/network.go1-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go#L1-L182) [testutil/consumer.go1-37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go#L1-L37) [app/apptesting/test\_helpers.go178-219](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L178-L219) [app/upgrades/v28/upgrades\_test.go1-272](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades_test.go#L1-L272)
