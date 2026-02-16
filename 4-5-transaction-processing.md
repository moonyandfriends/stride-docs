# Transaction Processing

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
- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

This document describes how transactions flow through the Stride blockchain from submission to execution, including validation, routing, and processing. Transaction processing encompasses the complete lifecycle of user-submitted transactions, from initial validation through the AnteHandler chain to final execution by message servers and keepers.

For information about specific stakeibc transaction types (liquid staking, redemption, etc.), see [Liquid Staking Flow](/5-1-liquid-staking-flow) and [Redemption and Claiming](/5-3-redemption-and-claiming). For IBC-related transaction middleware, see [IBC Middleware Stack](/4-3-ibc-middleware-stack).

---

## Transaction Lifecycle Overview

Transactions in Stride follow the standard Cosmos SDK flow: submission → ABCI → decoding → AnteHandler validation → message routing → execution → state commitment.

**Sources:** [app/app.go365-369](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L365-L369) [app/ante\_handler.go1-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L1-L91)

---

## Transaction Structure and Encoding

Stride uses Cosmos SDK's transaction format, which consists of a transaction body containing messages, signatures, and metadata. Transactions are encoded using Protocol Buffers and support both legacy Amino and modern Protobuf codecs.

### Transaction Configuration

The transaction configuration is initialized during application setup:

- **Codec:** `codec.NewProtoCodec(interfaceRegistry)` provides Protocol Buffer serialization
- **TxDecoder:** `txConfig.TxDecoder()` decodes raw bytes into transaction objects
- **TxEncoder:** `txConfig.TxEncoder()` encodes transactions for transmission
- **SignModes:** `authtx.DefaultSignModes` defines supported signature schemes (DIRECT, AMINO, etc.)

**Sources:** [app/app.go358-369](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L358-L369)

### Message Registration

All stakeibc messages are registered with the codec for proper serialization and routing:

| Message Type | Purpose |
| --- | --- |
| `MsgLiquidStake` | Liquid stake native tokens |
| `MsgRedeemStake` | Redeem stTokens for native tokens |
| `MsgClaimUndelegatedTokens` | Claim unbonded tokens |
| `MsgRegisterHostZone` | Register new host zone |
| `MsgAddValidators` | Add validators to host zone |
| `MsgUpdateValidatorSharesExchRate` | Update validator exchange rate |
| `MsgRestoreInterchainAccount` | Restore ICA channel |

**Sources:** [x/stakeibc/types/codec.go12-38](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L12-L38) [x/stakeibc/types/codec.go40-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L40-L69)

---

## AnteHandler Validation Chain

The AnteHandler is a chain of decorators that validate transactions before execution. Each decorator performs specific checks and can reject transactions that don't meet requirements.

### Key AnteHandler Decorators

**Standard Cosmos SDK Decorators:**

- `ante.SetUpContextDecorator`: Initializes gas meter with limit from transaction
- `ante.ValidateBasicDecorator`: Calls `ValidateBasic()` on all messages
- `ante.DeductFeeDecorator`: Deducts transaction fees from sender's account
- `ante.SigVerificationDecorator`: Verifies transaction signatures
- `ante.IncrementSequenceDecorator`: Increments account sequence number

**IBC-Specific Decorators:**

- `ibcante.RedundantRelayDecorator`: Prevents redundant IBC packet relay

**Consumer Chain Decorators:**

- `consumerante.DisabledModulesDecorator`: Blocks messages to disabled consumer modules
- `consumerante.ForbiddenProposalsDecorator`: Blocks unauthorized governance proposals
- `consumerante.MsgFilterDecorator`: Filters specific message types on consumer chains

**Wasm Decorators:**

- `wasmkeeper.LimitSimulationGasDecorator`: Limits gas for wasm contract simulations
- `wasmkeeper.CountTXDecorator`: Tracks wasm transaction metrics

**Sources:** [app/ante\_handler.go14-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L14-L91)

### AnteHandler Factory Function

The `NewAnteHandler` function constructs the decorator chain:

```
func NewAnteHandler(options HandlerOptions) (sdk.AnteHandler, error)
```

This function validates options (ensures required keepers are present) and chains decorators in the correct order. The order matters because later decorators may depend on state set by earlier ones.

**Sources:** [app/ante\_handler.go14-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L14-L91)

---

## Message Routing Architecture

After passing the AnteHandler, messages are routed to their respective handlers based on message type. Stride uses the Cosmos SDK message service router pattern.

### Module Registration

Modules register their message servers during application initialization. The module manager coordinates this registration:

**Sources:** [app/app.go326-331](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L326-L331) [app/app.go696-899](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L696-L899)

### MsgServiceRouter Configuration

The `configurator` object provides the message service router to modules during initialization. Each module registers its message server descriptor, which maps message type URLs to handler methods.

**Sources:** [x/stakeibc/types/codec.go68](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L68-L68)

---

## StakeIBC Message Execution Flow

The stakeibc module implements the `MsgServer` interface to handle its transaction messages. Each message type corresponds to a method on the message server.

### MsgServer Implementation

The `msgServer` struct wraps the `Keeper` and implements the `MsgServer` interface:

**Sources:** [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)

### Example: LiquidStake Message Flow

1. **Message Arrival:** `msgServer.LiquidStake(ctx, msg)` is invoked
2. **Validation:** Message parameters are validated (amount, denom, creator address)
3. **Host Zone Lookup:** Keeper fetches the host zone by denom
4. **Redemption Rate Check:** Validates redemption rate is within safety bounds
5. **Token Transfer:** Transfers native tokens from user to module account
6. **StToken Minting:** Mints stTokens and sends to user
7. **Record Creation:** Creates deposit record for epoch processing
8. **Event Emission:** Emits liquid stake event with details
9. **Response:** Returns `MsgLiquidStakeResponse` with minted stToken amount

**Sources:** [x/stakeibc/keeper/msg\_server.go1-1600](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L1600)

### Example: RedeemStake Message Flow

1. **Message Arrival:** `msgServer.RedeemStake(ctx, msg)` is invoked
2. **Validation:** Validates stToken amount and receiver address
3. **Host Zone Lookup:** Fetches host zone by chain ID
4. **Redemption Rate Check:** Validates redemption rate within bounds
5. **StToken Burn:** Burns stTokens from user account
6. **Redemption Record:** Creates user redemption record with unbonding period
7. **Epoch Tracking:** Links redemption to current epoch for unbonding
8. **Event Emission:** Emits redemption event
9. **Response:** Returns `MsgRedeemStakeResponse`

**Sources:** [x/stakeibc/keeper/msg\_server.go1-1600](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L1600)

---

## Governance Proposals

Governance proposals in stakeibc follow a different execution path. They are submitted via the `gov` module and executed by a proposal handler after passing.

### Proposal Handler

The `NewStakeibcProposalHandler` function creates a handler for governance proposals:

**Supported Proposals:**

- `AddValidatorsProposal`: Add validators to a host zone via governance
- `ToggleLSMProposal`: Enable/disable Liquid Staking Module support for a host zone

**Sources:** [x/stakeibc/handler.go95-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L95-L107) [x/stakeibc/types/codec.go63-66](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L63-L66)

---

## CLI Transaction Commands

Users submit transactions through the CLI, which constructs the appropriate message type and broadcasts it to the network.

### Transaction Command Structure

All stakeibc transaction commands are registered under the `stakeibc` subcommand:

```
strided tx stakeibc <command> [args] [flags]
```

**Key Commands:**

| Command | Purpose | Example |
| --- | --- | --- |
| `liquid-stake` | Stake native tokens for stTokens | `strided tx stakeibc liquid-stake 1000000 uatom` |
| `redeem-stake` | Redeem stTokens for native tokens | `strided tx stakeibc redeem-stake 1000000 cosmoshub-4 cosmos1...` |
| `claim-undelegated-tokens` | Claim tokens after unbonding | `strided tx stakeibc claim-undelegated-tokens cosmoshub-4 100 cosmos1...` |
| `register-host-zone` | Register new host zone (admin) | `strided tx stakeibc register-host-zone [args]` |
| `add-validators` | Add validators (admin) | `strided tx stakeibc add-validators cosmoshub-4 validators.json` |

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

### Command Implementation Pattern

Each CLI command follows this pattern:

1. **Command Definition:** Creates `cobra.Command` with usage and argument parsing
2. **Client Context:** Obtains client context with transaction configuration
3. **Message Construction:** Builds the message type with validated parameters
4. **Message Validation:** Calls `msg.ValidateBasic()` to check parameters
5. **Transaction Generation:** Calls `tx.GenerateOrBroadcastTxCLI()` to sign and broadcast

Example for `liquid-stake`:

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96)

---

## Error Handling and Transaction Responses

Transaction execution can fail at multiple stages. Errors are returned using Cosmos SDK's error wrapping patterns.

### Error Types

Stakeibc defines custom error types in `x/stakeibc/types/errors.go`:

- `ErrInvalidToken`: Invalid token denomination
- `ErrInvalidAmount`: Invalid token amount
- `ErrHostZoneNotFound`: Host zone does not exist
- `ErrInvalidHostZone`: Host zone in invalid state
- `ErrRedemptionRateOutsideSafetyBounds`: Redemption rate safety check failed
- `ErrInvalidPacketCompletionTime`: ICA packet timeout issue

### Response Messages

Each message type has a corresponding response type:

- `MsgLiquidStakeResponse`: Contains minted stToken amount
- `MsgRedeemStakeResponse`: Empty response (success indication)
- `MsgClaimUndelegatedTokensResponse`: Empty response
- `MsgRegisterHostZoneResponse`: Empty response

**Sources:** [x/stakeibc/types/tx.pb.go210-252](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L210-L252)

### Transaction Events

Successful transaction execution emits events that clients can query:

**Event Structure:**

```
Type: "message"
  Attribute: "action" = "/stride.stakeibc.MsgLiquidStake"
  Attribute: "sender" = "stride1..."

Type: "liquid_stake"
  Attribute: "amount" = "1000000"
  Attribute: "denom" = "uatom"
  Attribute: "st_token_amount" = "980000"
```

Events are emitted via `ctx.EventManager().EmitEvent()` in keeper methods.

**Sources:** [app/app.go365-369](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L365-L369)

---

## Transaction Processing Summary

### Complete Flow Diagram

### Key Takeaways

1. **Two-Phase Validation:** Transactions are validated twice - once in `CheckTx` for mempool entry and again in `DeliverTx` for execution
2. **AnteHandler Guards:** The AnteHandler chain prevents invalid transactions from reaching execution
3. **Type-Safe Routing:** Message service router uses type URLs to dispatch to correct handlers
4. **Atomic Execution:** All state changes within a transaction are atomic - either all succeed or all revert
5. **Event-Driven Observability:** Events provide detailed transaction execution information for clients and indexers

**Sources:** [app/ante\_handler.go14-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L14-L91) [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36) [x/stakeibc/handler.go17-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L17-L92)
