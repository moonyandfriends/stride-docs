# ICA Callback System

Relevant source files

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

## Purpose and Scope

This document describes the ICA (Interchain Account) callback system used by Stride to handle asynchronous responses from cross-chain ICA transactions. When Stride submits an ICA transaction to a host chain (e.g., delegation, undelegation, reward claims), the transaction executes asynchronously. The callback system ensures that Stride's state is properly updated when acknowledgements are received from the host chain.

For information about Interchain Accounts themselves and how they are used for cross-chain operations, see [Interchain Accounts (ICA)](/3-5-interchain-accounts-ica). For information about Interchain Query callbacks (a separate but related system), see [Interchain Queries (ICQ)](/3-6-interchain-queries-icq).

---

## System Architecture

The ICA callback system consists of three main components: (1) the `icacallbacks` module which maintains a registry of callback functions, (2) callback data stored alongside IBC packets, and (3) module-specific callback implementations in `stakeibc`.

### Callback Registration Architecture

**Sources:** [x/icacallbacks/keeper/keeper.go23-70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L23-L70) [x/stakeibc/keeper/icacallbacks.go1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L1-L28) [x/icacallbacks/types/callbacks.go1-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go#L1-L17)

---

## Callback Lifecycle

The callback lifecycle follows an asynchronous request-response pattern across IBC. The lifecycle begins when Stride submits an ICA transaction and completes when the acknowledgement is processed.

### End-to-End Callback Flow

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

### Callback Data Storage

When an ICA transaction is submitted, callback data must be stored so it can be retrieved when the acknowledgement arrives. The callback data is keyed by the IBC packet identifier.

| Field | Type | Description |
| --- | --- | --- |
| **Packet ID** | `string` | Format: `{port}/{channel}/{sequence}` |
| **Callback ID** | `string` | Identifier for the callback function (e.g., "delegate") |
| **Callback Args** | `[]byte` | Serialized protobuf arguments specific to callback type |

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

---

## Callback Types and Arguments

Each callback type in StakeIBC has a specific purpose and requires different callback arguments. These arguments are defined as protobuf messages in [x/stakeibc/types/callbacks.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go)

### DelegateCallback

Invoked when delegation transactions complete on the host chain. Updates deposit records to mark delegations as successful.

**Callback ID:** `delegate` ([x/stakeibc/keeper/icacallbacks.go8](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L8-L8))

**Callback Arguments Structure:**

```
DelegateCallback {
    host_zone_id: string
    deposit_record_id: uint64
    split_delegations: []SplitDelegation {
        validator: string
        amount: Int
    }
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go119-177](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L119-L177) [x/stakeibc/keeper/icacallbacks.go8-19](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L8-L19)

---

### ClaimCallback

Invoked when reward withdrawal transactions complete on the host chain. Handles the transition of claimed rewards from the withdrawal ICA account.

**Callback ID:** `claim` ([x/stakeibc/keeper/icacallbacks.go9](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L9-L9))

**Callback Arguments Structure:**

```
ClaimCallback {
    user_redemption_record_id: string
    chain_id: string
    epoch_number: uint64
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go179-237](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L179-L237) [x/stakeibc/keeper/icacallbacks.go9-20](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L9-L20)

---

### UndelegateCallback

Invoked when undelegation transactions complete on the host chain. Marks unbonding records as unbonding and tracks when tokens will be available.

**Callback ID:** `undelegate` ([x/stakeibc/keeper/icacallbacks.go10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L10-L10))

**Callback Arguments Structure:**

```
UndelegateCallback {
    host_zone_id: string
    split_undelegations: []SplitUndelegation {
        validator: string
        native_token_amount: Int
    }
    epoch_unbonding_record_ids: []uint64
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go291-349](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L291-L349) [x/stakeibc/keeper/icacallbacks.go10-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L10-L21)

---

### ReinvestCallback

Invoked when reward reinvestment (compounding) transactions complete. Updates the host zone state to reflect the newly delegated reward tokens.

**Callback ID:** `reinvest` ([x/stakeibc/keeper/icacallbacks.go11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L11-L11))

**Callback Arguments Structure:**

```
ReinvestCallback {
    reinvest_amount: Coin
    host_zone_id: string
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go239-289](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L239-L289) [x/stakeibc/keeper/icacallbacks.go11-22](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L11-L22)

---

### RedemptionCallback

Invoked when tokens are transferred from the redemption ICA account back to users. Updates redemption records to mark them as claimed.

**Callback ID:** `redemption` ([x/stakeibc/keeper/icacallbacks.go12](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L12-L12))

**Callback Arguments Structure:**

```
RedemptionCallback {
    host_zone_id: string
    epoch_unbonding_record_ids: []uint64
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go351-401](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L351-L401) [x/stakeibc/keeper/icacallbacks.go12-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L12-L23)

---

### RebalanceCallback

Invoked when validator rebalancing (redelegation) transactions complete. Updates validator delegation amounts in the host zone state.

**Callback ID:** `rebalance` ([x/stakeibc/keeper/icacallbacks.go13](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L13-L13))

**Callback Arguments Structure:**

```
RebalanceCallback {
    host_zone_id: string
    rebalancings: []Rebalancing {
        src_validator: string
        dst_validator: string
        amt: Int
    }
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go403-506](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L403-L506) [x/stakeibc/keeper/icacallbacks.go13-24](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L13-L24)

---

### DetokenizeCallback

Invoked when LSM (Liquid Staking Module) tokenized shares are detokenized back to native delegations. Updates LSM token deposit records.

**Callback ID:** `detokenize` ([x/stakeibc/keeper/icacallbacks.go14](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L14-L14))

**Callback Arguments Structure:**

```
DetokenizeSharesCallback {
    deposit: LSMTokenDeposit
}
```

**Sources:** [x/stakeibc/types/callbacks.pb.go508-550](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/callbacks.pb.go#L508-L550) [x/stakeibc/keeper/icacallbacks.go14-25](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L14-L25)

---

## Callback Registration Process

The callback registration happens during application initialization. Each module that uses ICA callbacks must provide a `ModuleCallbacks` implementation.

### Registration Flow

**Implementation Details:**

The `ICACallbacksKeeper` maintains an in-memory map of callback functions indexed by callback ID:

```
icacallbacks: map[string]ICACallback
```

During initialization, `SetICACallbacks` is called with the module's callbacks. It validates that no duplicate callback IDs exist and stores each callback in the registry.

**Sources:** [x/icacallbacks/keeper/keeper.go60-70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L60-L70) [x/icacallbacks/types/callbacks.go9-16](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go#L9-L16)

---

## Callback Execution

When an IBC packet acknowledgement is received, the ICA controller module triggers the callback execution process.

### Callback Invocation Logic

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

### Acknowledgement Response Structure

The acknowledgement from the host chain is parsed into an `AcknowledgementResponse` which contains either success or error information:

| Field | Type | Description |
| --- | --- | --- |
| **Status** | `enum` | `AckResponseStatus_SUCCESS` or `AckResponseStatus_FAILURE` |
| **Error** | `string` | Error message if status is failure |

The callback function receives this response and can handle success vs. failure cases accordingly.

**Sources:** [x/icacallbacks/keeper/keeper.go88-90](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L88-L90)

---

## Error Handling

The callback system implements several layers of error handling to ensure robustness.

### Error Scenarios

| Scenario | Handling | Impact |
| --- | --- | --- |
| **Callback data not found** | Log informational message, return | Packet processed normally without callback |
| **Callback ID not registered** | Log informational message, return | Packet processed normally without callback |
| **Callback function returns error** | Return error, wrap with context | Transaction fails, state is not updated |
| **ICA transaction fails** | Callback receives failure ack | Callback can implement failure handling logic |

### Callback Function Signature

All callback functions must implement the `ICACallbackFunction` signature:

**Parameters:**

- `ctx`: SDK context for state access
- `packet`: Original IBC packet containing source port, channel, sequence
- `ackResponse`: Parsed acknowledgement (success/failure + error message)
- `args`: Serialized callback arguments (must be unmarshaled by callback)

**Return:**

- `error`: Non-nil error causes the acknowledgement handler to fail

**Sources:** [x/icacallbacks/types/callbacks.go9](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go#L9-L9) [x/icacallbacks/keeper/keeper.go88-90](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L88-L90)

---

## Relationship with ICQ Callbacks

While ICA callbacks handle responses to interchain account transactions, Stride also uses a similar pattern for Interchain Query (ICQ) callbacks. The two systems are separate but parallel:

### ICA vs ICQ Callbacks Comparison

| Aspect | ICA Callbacks | ICQ Callbacks |
| --- | --- | --- |
| **Purpose** | Handle ICA transaction acknowledgements | Handle ICQ query responses |
| **Module** | `x/icacallbacks` | `x/interchainquery` |
| **Trigger** | IBC packet acknowledgement | Query response submission |
| **Registry Location** | `icacallbacks.Keeper.icacallbacks` | `interchainquery.Keeper.callbacks` |
| **Callback Storage** | Per-packet callback data | Per-query metadata |
| **StakeIBC Usage** | 7 ICA callbacks | Multiple ICQ callbacks |

**ICQ Callback Invocation:** The ICQ system follows a similar pattern where callbacks are registered per module and invoked when query responses arrive. See [x/interchainquery/keeper/msg\_server.go138-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L138-L166) for the ICQ callback invocation logic.

**Sources:** [x/interchainquery/keeper/msg\_server.go138-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L138-L166) [x/interchainquery/keeper/keeper.go22-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L22-L45)

---

## Callback Data Lifecycle

The callback data associated with each IBC packet follows a specific lifecycle from creation to deletion.

### Callback Data State Machine

**Notes:**

- Callback data is stored before the packet is sent to ensure it's available when the ack arrives
- Successful callback execution automatically removes the callback data
- Failed callbacks leave data in the store, which may require manual cleanup or retry logic
- The packet ID uniquely identifies the callback data: `{portID}/{channelID}/{sequence}`

**Sources:** [x/icacallbacks/keeper/keeper.go72-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L72-L95)

---

## Summary

The ICA callback system provides a robust mechanism for handling asynchronous cross-chain transaction responses. Key characteristics:

1. **Registration-Based Architecture**: Callbacks are registered during app initialization in a type-safe manner
2. **Packet-Keyed Storage**: Callback data is keyed by IBC packet identifiers for reliable lookup
3. **Type-Specific Arguments**: Each callback type has strongly-typed protobuf arguments
4. **Automatic Cleanup**: Successful callbacks automatically remove their data from storage
5. **Error Propagation**: Callback errors are propagated to prevent inconsistent state

The system is used extensively by StakeIBC for all cross-chain operations including delegation, undelegation, reward claiming, and rebalancing.

**Sources:** [x/icacallbacks/keeper/keeper.go1-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/keeper/keeper.go#L1-L96) [x/stakeibc/keeper/icacallbacks.go1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icacallbacks.go#L1-L28) [x/icacallbacks/types/callbacks.go1-17](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/icacallbacks/types/callbacks.go#L1-L17)
