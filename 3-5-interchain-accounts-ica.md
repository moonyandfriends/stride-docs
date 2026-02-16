# Interchain Accounts (ICA)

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
- [x/icacallbacks/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go)
- [x/icacallbacks/types/callbacks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/icacallbacks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go)
- [x/stakeibc/types/callbacks.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

## Overview

This document describes how Stride uses Interchain Accounts (ICA) to perform remote operations on host chains for liquid staking. ICA is a core IBC protocol feature that allows one blockchain (the controller) to create and control accounts on another blockchain (the host). Stride leverages ICA extensively to delegate tokens, claim rewards, undelegate, and transfer assets on host chains without requiring direct validator signatures from those chains.

For information about how ICA callbacks are registered and executed, see [ICA Callback System](/5-6-ica-callback-system). For details on Interchain Queries (ICQ), which complement ICA for reading remote state, see [Interchain Queries (ICQ)](/3-6-interchain-queries-icq).

**Sources:** [app/app.go116-123](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L116-L123) [x/stakeibc/keeper/hooks.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L183)

---

## ICA Architecture in Stride

Stride acts as both an ICA controller (to control accounts on host chains) and an ICA host (to allow other chains to control accounts on Stride). The architecture consists of three main components: the ICA controller module, scoped capability keepers for port binding, and the callback registry for handling transaction acknowledgements.

**Diagram: ICA Architecture Components and Data Flow**

**Sources:** [app/app.go284-305](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L284-L305) [app/app.go449-454](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L449-L454) [x/stakeibc/keeper/hooks.go1-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L10)

---

## ICA Account Types

Stride maintains multiple ICA accounts on each host chain, with each account serving a specific purpose in the liquid staking workflow. These accounts are identified by their owner string, which follows the format `{chainId}.{accountType}`.

### Account Type Definitions

| Account Type | Purpose | Key Operations | Owner Format |
| --- | --- | --- | --- |
| **Delegation** | Holds tokens for delegation to validators | `MsgDelegate`, `MsgBeginRedelegate`, `MsgSetWithdrawalAddress` | `{chainId}.DELEGATION` |
| **Withdrawal** | Receives and accumulates staking rewards | `MsgWithdrawDelegatorReward` | `{chainId}.WITHDRAWAL` |
| **Redemption** | Holds unbonded tokens before transfer to users | `MsgUndelegate`, IBC Transfer | `{chainId}.REDEMPTION` |
| **Fee** | Collects protocol fees | IBC Transfer | `{chainId}.FEE` |
| **Community Pool** | Special arrangements for community pool deposits (select chains) | Community pool operations | `{chainId}.COMMUNITY_POOL` |

**Diagram: ICA Account Types and Token Flow**

**Sources:** [app/app.go298-305](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L298-L305) [x/stakeibc/keeper/hooks.go127-139](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L127-L139)

---

## ICA Transaction Submission Flow

ICA transactions are submitted asynchronously through the ICA controller module. Each transaction generates a unique packet that is relayed to the host chain, executed, and returns an acknowledgement that triggers a registered callback.

**Diagram: ICA Transaction Submission and Callback Flow**

### Key Functions and Types

The ICA transaction flow involves several key functions:

- **`SubmitICATx`**: Initiates an ICA transaction with callback registration
- **`SubmitICATxWithoutCallback`**: Initiates an ICA transaction without registering a callback
- **`PacketID`**: Generates a unique identifier from `{portId}.{channelId}.{sequence}`
- **`CallbackData`**: Stores the callback ID and arguments associated with a packet

**Sources:** [x/stakeibc/keeper/hooks.go174-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L174-L182) [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

---

## ICA Callback System

The ICA callback system enables Stride to execute custom logic when ICA transactions complete on the host chain. Callbacks are registered with unique IDs and are invoked with the acknowledgement response and callback arguments.

### Callback Registration Architecture

**Diagram: ICA Callback Registration and Execution**

### Callback Function Signature

All ICA callbacks follow the `ICACallbackFunction` signature:

The callback receives:

- **ctx**: The SDK context
- **packet**: The original IBC packet that was sent
- **ackResponse**: Parsed acknowledgement indicating success/failure and response data
- **args**: Callback-specific arguments encoded as bytes (typically marshaled protobuf)

**Sources:** [x/icacallbacks/types/callbacks.go1-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go#L1-L17) [x/stakeibc/keeper/icacallbacks.go1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L1-L28) [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

---

## ICA Usage in Liquid Staking Operations

Stride's liquid staking operations are orchestrated through epoch-driven ICA transactions. Each epoch triggers specific operations across all host zones, batching user actions for efficiency.

### Epoch-Driven ICA Operations

**Diagram: Epoch-Driven ICA Operations Schedule**

### ICA Operations by Epoch Type

| Epoch Type | Frequency (Mainnet) | ICA Operations | Purpose |
| --- | --- | --- | --- |
| **STRIDE\_EPOCH** | Every 6 hours | Claim rewards, delegate, reinvest, rebalance | Core liquid staking operations |
| **DAY\_EPOCH** | Every 24 hours | Initiate unbondings | Process redemptions |
| **MINT\_EPOCH** | Every 30 minutes | Auction rewards | Protocol revenue |

### Specific ICA Operation Examples

**ClaimAccruedStakingRewards**: Iterates through all active host zones and submits an ICA transaction to withdraw delegator rewards from each validator to the withdrawal ICA account.

**StakeExistingDepositsOnHostZones**: For each deposit record, splits the deposit amount across validators according to their weights and submits `MsgDelegate` transactions via ICA.

**ReinvestRewards**: Withdraws accumulated rewards from the withdrawal ICA to the delegation ICA, then immediately delegates those tokens back to validators.

**RebalanceAllHostZones**: Compares actual delegations to target weights and submits `MsgBeginRedelegate` transactions to rebalance the stake distribution.

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [x/stakeibc/keeper/hooks.go127-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L127-L153)

---

## ICA Message Types Used

Stride submits various Cosmos SDK message types through ICA to perform operations on host chains. These messages are standard staking and distribution module messages.

### Common ICA Messages

| Message Type | Module | Purpose | Used In Callback |
| --- | --- | --- | --- |
| `MsgDelegate` | staking | Delegate tokens to a validator | `delegate`, `reinvest` |
| `MsgBeginRedelegate` | staking | Move delegation between validators | `rebalance` |
| `MsgUndelegate` | staking | Start unbonding period | `undelegate` |
| `MsgWithdrawDelegatorReward` | distribution | Claim staking rewards | `claim`, `reinvest` |
| `MsgSetWithdrawalAddress` | distribution | Set reward withdrawal address | N/A (no callback) |
| `MsgTransfer` | ibc-transfer | Transfer tokens over IBC | `redemption` |

### ICA Transaction Construction

ICA transactions are constructed by:

1. Building an array of proto message interfaces (`[]proto.Message`)
2. Marshaling them to `Any` type for ICA encoding
3. Specifying the ICA owner (port ID derived from chain ID and account type)
4. Setting a timeout timestamp
5. Registering callback data with the packet sequence number

**Sources:** [x/stakeibc/keeper/hooks.go169-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L169-L182) [x/stakeibc/types/callbacks.pb.go1-600](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L1-L600)

---

## ICA Configuration and Setup

Each host zone maintains ICA connection information that is established during onboarding. The ICA channels are created through the standard IBC channel handshake process.

### Host Zone ICA Configuration

Host zones store the following ICA-related fields:

### ICA Channel Establishment

The ICA channel handshake process:

1. **Register ICA account**: Stride submits a request to register an ICA account on the host chain
2. **Channel opening**: IBC performs the four-step handshake (INIT, TRY, ACK, CONFIRM)
3. **Account creation**: Host chain creates an account with deterministic address based on connection ID and port ID
4. **Store address**: Stride receives and stores the ICA address in the host zone record

### ICA Owner Format

The ICA owner (port ID) follows a standard format: `icacontroller-{chainId}.{accountType}`

For example:

- `icacontroller-cosmoshub-4.DELEGATION`
- `icacontroller-osmosis-1.WITHDRAWAL`

This format ensures unique ICA accounts per chain and account type.

**Sources:** [app/app.go284-305](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L284-L305) [x/stakeibc/keeper/hooks.go174-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L174-L182)

---

## ICA Error Handling and Timeouts

ICA transactions can fail in multiple ways: timeout, execution failure on the host chain, or acknowledgement processing errors. Stride implements robust error handling for each scenario.

### Error Types and Recovery

**Diagram: ICA Transaction Error Handling State Machine**

### Timeout Handling

When an ICA transaction times out:

1. The packet timeout timestamp is checked against the current block time
2. If timed out, the callback may still execute (depending on the timeout policy)
3. State is reverted or marked as failed based on the operation type
4. No automatic retry is performed for most operations

### Acknowledgement Processing

ICA acknowledgements contain:

- **Success**: Result data from executed messages
- **Error**: Error string if execution failed on host chain

Callbacks receive the parsed `AcknowledgementResponse` and handle errors appropriately:

- Delegation failures: Mark deposit record as failed, prevent redemption rate corruption
- Unbonding failures: Retry or mark record for manual intervention
- Reinvestment failures: Log error but do not halt operations

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

---

## ICA Security Considerations

ICA accounts on host chains are controlled exclusively by the Stride chain through cryptographic proofs. Several security mechanisms protect these accounts and the liquid staking operations.

### Security Mechanisms

1. **Deterministic Addressing**: ICA addresses are derived from the connection ID and port ID, preventing address hijacking
2. **Connection-Based Authorization**: Only packets from the registered IBC connection can control the ICA account
3. **Timeout Protection**: All ICA transactions have timeout timestamps to prevent indefinite pending states
4. **Callback Validation**: Callbacks verify the packet source and validate state transitions before updating records
5. **Rate Limiting**: ICA operations respect rate limits on token transfers to prevent rapid capital flight
6. **Multi-Account Segregation**: Separating accounts by function (delegation, withdrawal, redemption) limits blast radius of any single account compromise

### ICA Account Control

ICA accounts have **no private keys** stored anywhere. They are controlled exclusively through IBC packets authenticated by:

- Light client verification of the controller chain's consensus
- Connection and channel authentication in the IBC protocol
- Port binding capabilities on the controller chain

This design eliminates private key management risks while enabling sophisticated cross-chain operations.

**Sources:** [app/app.go449-454](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L449-L454) [x/stakeibc/keeper/hooks.go174-182](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L174-L182)

---

## ICA Testing and Development

### Testing ICA Operations

Stride's test infrastructure includes comprehensive ICA testing through the DockerNet environment, which simulates multiple chains with active IBC relayers.

**DockerNet ICA Testing**: The integration test suite spins up Stride and multiple host chains (Gaia, Osmosis, Juno, etc.) with configured ICA channels and tests the full lifecycle of liquid staking operations.

**Unit Testing ICA Callbacks**: Individual callback functions are tested in isolation by constructing mock packets and acknowledgements, verifying state transitions are correct for both success and failure cases.

### Local Development with ICA

When developing ICA features:

1. Use LocalStride for basic testing without cross-chain operations
2. Use DockerNet for full integration testing with ICA and IBC
3. Test callback registration in the module setup phase
4. Verify packet construction and acknowledgement parsing
5. Test error handling for timeout and execution failure scenarios

**Sources:** [app/apptesting/test\_helpers.go1-600](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L1-L600) [testutil/network/network.go1-200](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go#L1-L200)
