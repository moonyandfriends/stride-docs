# Autopilot Module

Relevant source files

- [README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md)
- [dockernet/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md)
- [dockernet/build.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/build.sh)
- [dockernet/config.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh)
- [dockernet/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml)
- [dockernet/dockerfiles/Dockerfile.evmos](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.evmos)
- [dockernet/dockerfiles/Dockerfile.gaia](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.gaia)
- [dockernet/src/init\_chain.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/init_chain.sh)
- [dockernet/src/start\_relayers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/start_relayers.sh)
- [dockernet/tests/integration\_tests.bats](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats)
- [dockernet/tests/run\_all\_tests.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/run_all_tests.sh)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)

## Purpose and Scope

The Autopilot module provides automated liquid staking and redemption functionality via IBC transfer memos. It enables users to perform liquid staking operations in a single transaction by embedding instructions in IBC transfers, eliminating the need for multiple manual steps. Users can send native tokens directly from their host chain wallet and automatically receive stTokens, or send stTokens and automatically initiate redemption.

For information about the underlying liquid staking mechanics, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For details on redemption processing, see [Redemption and Claiming](/5-3-redemption-and-claiming).

---

## Overview

The Autopilot module intercepts IBC transfer packets that contain specially formatted JSON memos and automatically invokes StakeIBC module operations on behalf of the user. This creates a seamless user experience where complex multi-step operations (IBC transfer → liquid stake → optional IBC transfer back) are reduced to a single transaction on the source chain.

### Key Capabilities

| Capability | Description |
| --- | --- |
| **Liquid Stake** | Accept native tokens via IBC transfer and automatically mint stTokens |
| **Liquid Stake + Transfer** | Mint stTokens and IBC transfer them to a specified recipient |
| **Redeem Stake** | Accept stTokens via IBC transfer and automatically initiate redemption |
| **Error Handling** | Refund tokens to sender when autopilot operations fail |

Sources: [dockernet/tests/integration\_tests.bats257-335](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L335) [README.md109-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L109-L121)

---

## Autopilot Workflow Architecture

**Autopilot eliminates manual steps by automating the liquid staking flow**

The diagram shows how a user initiates an IBC transfer with a JSON memo, which triggers the Autopilot module to automatically invoke StakeIBC operations and optionally transfer the resulting tokens back to the host chain.

Sources: [dockernet/tests/integration\_tests.bats257-335](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L335)

---

## JSON Memo Format

### Liquid Stake Memo Structure

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `autopilot.receiver` | string | Yes | Stride address that will receive the minted stTokens |
| `stakeibc.action` | string | Yes | Must be "LiquidStake" for liquid staking operations |

**Result**: User receives stTokens on Stride at the `receiver` address.

Sources: [dockernet/tests/integration\_tests.bats258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L258-L258)

---

### Liquid Stake with Transfer Memo Structure

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `autopilot.receiver` | string | Yes | Stride address used for intermediate processing |
| `stakeibc.action` | string | Yes | Must be "LiquidStake" |
| `stakeibc.ibc_receiver` | string | No | Destination address on host chain to receive stTokens |

**Result**: stTokens are minted on Stride and automatically IBC transferred to `ibc_receiver` on the originating chain.

Sources: [dockernet/tests/integration\_tests.bats277](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L277-L277)

---

### Redeem Stake Memo Structure

| Field | Type | Required | Description |
| --- | --- | --- | --- |
| `autopilot.receiver` | string | Yes | Stride address used for processing the redemption |
| `stakeibc.action` | string | Yes | Must be "RedeemStake" |
| `stakeibc.ibc_receiver` | string | Yes | Host chain address to receive unbonded native tokens |

**Result**: stTokens are burned, redemption record is created, and after the unbonding period completes, native tokens are transferred to `ibc_receiver`.

Sources: [dockernet/tests/integration\_tests.bats304](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L304-L304)

---

## Autopilot Operation Types

### Liquid Stake Operation

**Flow Details**:

1. **User initiates transfer**: User sends native tokens (e.g., ATOM) from host chain to Stride with autopilot memo
2. **IBC packet delivered**: Relayer delivers the packet to Stride
3. **Autopilot intercepts**: Autopilot module parses the memo and identifies `LiquidStake` action
4. **StakeIBC invoked**: Autopilot calls the StakeIBC liquid staking function
5. **stTokens minted**: StakeIBC mints stTokens at current redemption rate
6. **User receives stTokens**: stTokens are credited to the `receiver` address

Sources: [dockernet/tests/integration\_tests.bats257-274](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L274)

---

### Liquid Stake with Transfer Operation

**Flow Details**:

1. **User initiates transfer**: User sends native tokens with `ibc_receiver` specified in memo
2. **IBC packet delivered**: Packet reaches Stride
3. **Autopilot processes**: Autopilot identifies both `LiquidStake` action and `ibc_receiver`
4. **StakeIBC mints**: stTokens are minted to intermediate address
5. **Automatic transfer**: Autopilot initiates IBC transfer of stTokens to `ibc_receiver`
6. **User receives on host**: stTokens arrive at the specified address on the original host chain

This enables users to keep their stTokens on the host chain for use in DeFi applications without manually bridging.

Sources: [dockernet/tests/integration\_tests.bats276-293](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L276-L293)

---

### Redeem Stake Operation

**Flow Details**:

1. **User initiates redemption**: User sends stTokens from host chain to Stride with `RedeemStake` memo
2. **IBC packet delivered**: stTokens transferred to Stride
3. **Autopilot processes**: Autopilot identifies `RedeemStake` action and `ibc_receiver`
4. **StakeIBC burns**: stTokens are burned
5. **Record created**: `UserRedemptionRecord` created with `ibc_receiver` address
6. **Epoch processing**: During epoch operations, unbonding is initiated via ICA
7. **Claim after unbonding**: After unbonding period, native tokens are automatically transferred to `ibc_receiver`

Sources: [dockernet/tests/integration\_tests.bats295-335](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L295-L335)

---

## Error Handling and Validation

### Invalid Receiver Address

When an invalid `ibc_receiver` address is provided, the Autopilot module validates the address format and rejects the operation if invalid. The stTokens are refunded to the sender.

**Test Case from Integration Tests**:

Sources: [dockernet/tests/integration\_tests.bats326-334](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L326-L334)

---

### Validation Flow

**Validation Checks**:

| Check | Description |
| --- | --- |
| JSON Format | Memo must be valid JSON with correct structure |
| Action Type | Must be "LiquidStake" or "RedeemStake" |
| Receiver Address | Must be valid Stride address format |
| IBC Receiver Address | If provided, must be valid address for target chain |
| Token Denomination | Must match expected denom for the host zone |
| Amount | Must be positive and within safety bounds |

Sources: [dockernet/tests/integration\_tests.bats326-334](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L326-L334)

---

## Integration with StakeIBC Module

The Autopilot module acts as a thin orchestration layer that invokes StakeIBC functions. It does not implement liquid staking logic itself, but rather:

1. **Intercepts IBC transfers** with autopilot memos
2. **Extracts parameters** from the JSON memo
3. **Invokes StakeIBC operations** with extracted parameters
4. **Handles result transfers** if `ibc_receiver` is specified

**Module Interaction**: Autopilot delegates all liquid staking logic to StakeIBC and only handles memo parsing and optional IBC transfers.

Sources: [README.md109-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L109-L121)

---

## Testing and Validation

### Integration Test Coverage

The Autopilot module is tested through comprehensive integration tests in the DockerNet environment:

| Test Name | Description | File Location |
| --- | --- | --- |
| `autopilot liquid stake` | Basic liquid staking via autopilot memo | [dockernet/tests/integration\_tests.bats257-274](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L274) |
| `autopilot liquid stake and transfer` | Liquid stake with automatic stToken transfer back | [dockernet/tests/integration\_tests.bats276-293](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L276-L293) |
| `autopilot redeem stake` | Redemption initiation via autopilot memo | [dockernet/tests/integration\_tests.bats295-335](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L295-L335) |

### Test Assertions

**Liquid Stake Test**:

- Verifies stToken balance increases by exact stake amount
- Confirms tokens are received at the `receiver` address
- Validates at current redemption rate

**Liquid Stake + Transfer Test**:

- Confirms stTokens appear on host chain at `ibc_receiver` address
- Validates IBC transfer packet completes successfully
- Checks balance increase matches stake amount

**Redeem Stake Test**:

- Confirms `UserRedemptionRecord` is created with correct parameters
- Validates stToken balance decreases on sender
- Tests invalid address rejection and refund mechanism
- Verifies multiple redemptions are aggregated into single record

Sources: [dockernet/tests/integration\_tests.bats257-335](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L257-L335)

---

## Configuration and Parameters

### Channel Configuration

Autopilot operations rely on properly configured IBC channels between Stride and host zones. The transfer channel must be bidirectional and actively relayed.

**DockerNet Channel Mapping**:

| Host Zone | Transfer Channel (Stride → Host) | Transfer Channel (Host → Stride) |
| --- | --- | --- |
| GAIA | channel-0 | channel-0 |
| JUNO | channel-1 | channel-0 |
| OSMO | channel-2 | channel-0 |
| STARS | channel-3 | channel-0 |

Sources: [dockernet/config.sh33-40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L33-L40) [dockernet/tests/integration\_tests.bats30-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L30-L34)

---

### Epoch Timing Considerations

Autopilot operations that trigger liquid staking or redemption are subject to epoch-based processing:

**Timing Impact**:

- **Liquid Stake**: Tokens are immediately minted, but delegation to host zone occurs at next `STRIDE_EPOCH` boundary
- **Redeem Stake**: Unbonding is initiated at next `DAY_EPOCH` boundary
- **Claim**: Tokens become claimable after unbonding period completes

To avoid epoch boundary issues during testing, the integration tests use `AVOID_EPOCH_BOUNDARY` helper:

Sources: [dockernet/config.sh123-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L123-L135) [dockernet/tests/integration\_tests.bats299](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L299-L299)

---

## User Experience Benefits

### Single-Transaction Liquid Staking

**Without Autopilot**:

1. User IBCs tokens from host chain to Stride
2. User waits for IBC transfer to complete
3. User submits liquid stake transaction on Stride
4. User optionally IBCs stTokens back to host chain

**With Autopilot**:

1. User IBCs tokens from host chain with autopilot memo (all steps automated)

### Example User Flow

**User Perspective**: From the user's perspective, they send a single IBC transfer transaction from their wallet and automatically receive stTokens or initiate redemption without any additional steps.

Sources: [README.md109-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L109-L121)

---

## Module Architecture Summary

**Architectural Principles**:

- **Separation of Concerns**: Autopilot handles routing; StakeIBC handles liquid staking logic
- **Thin Orchestration Layer**: Minimal logic in Autopilot; delegates to specialized modules
- **Composability**: Works seamlessly with existing StakeIBC and IBC modules
- **Error Resilience**: Failed operations result in token refunds to maintain user funds safety

Sources: [README.md3-12](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L3-L12) High-level architecture diagrams

---

## Related Documentation

- **[Liquid Staking Flow](/5-1-liquid-staking-flow)**: Detailed explanation of the underlying liquid staking process
- **[Redemption and Claiming](/5-3-redemption-and-claiming)**: How redemption records are processed and tokens are claimed
- **[IBC Middleware Stack](/4-3-ibc-middleware-stack)**: How IBC packets flow through Stride's middleware layers
- **[Epoch-Driven Operations](/5-5-epoch-driven-operations)**: Timing of delegation, unbonding, and other batch operations

Sources: Table of contents
