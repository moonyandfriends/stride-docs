# Reference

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

## Purpose and Scope

This section provides complete reference documentation for the `stakeibc` module's public interfaces, configuration parameters, data structures, and error handling. This material is intended for developers integrating with Stride, operators configuring the system, and contributors modifying the codebase.

**Coverage:**

- Transaction CLI commands with syntax and examples
- Module parameters with validation rules and default values
- Protobuf message definitions and Go type structures
- Error codes with explanations and troubleshooting steps
- External dependency versions and requirements

**Related Documentation:**

- For conceptual explanations of liquid staking operations, see [Core Concepts](/3-core-concepts)
- For epoch-driven operation details, see [Epoch-Driven Operations](/5-5-epoch-driven-operations)
- For validator management workflows, see [Validator Management](/5-4-validator-management)

---

## Reference Material Organization

The reference documentation is structured into five specialized pages:

| Page | Content | Use Case |
| --- | --- | --- |
| [8.1 CLI Commands](/8-1-cli-commands) | Complete command syntax with parameters and examples | Executing transactions and queries |
| [8.2 Module Parameters](/8-2-module-parameters) | All configurable parameters with validation constraints | Governance proposals and chain configuration |
| [8.3 Error Types](/8-3-error-types) | Error codes with descriptions and troubleshooting | Debugging transaction failures |
| [8.4 Data Structures](/8-4-data-structures) | Protobuf and Go type definitions | Integration and client development |
| [8.5 External Dependencies](/8-5-external-dependencies) | Chain versions and build configurations | DevOps and deployment |

---

## Transaction Processing Architecture

The following diagram illustrates how CLI commands, protobuf messages, and keeper methods relate to each other in the transaction processing pipeline:

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62) [x/stakeibc/handler.go17-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L17-L92) [x/stakeibc/keeper/msg\_server.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L28-L36)

---

## CLI Command Categories

Commands in the `stakeibc` module are organized by functional category:

### User Operations

**Command Structure:**

- `strided tx stakeibc liquid-stake [amount] [host-denom]`
- `strided tx stakeibc lsm-liquid-stake [amount] [lsm-token-denom]`
- `strided tx stakeibc redeem-stake [amount] [host-zone] [receiver]`
- `strided tx stakeibc claim-undelegated-tokens [host-zone] [epoch] [receiver]`

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96) [x/stakeibc/client/cli/tx.go98-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L98-L130) [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294)

### Administrative Operations

**Sources:** [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221) [x/stakeibc/client/cli/tx.go329-372](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L372) [x/stakeibc/client/cli/tx.go375-415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L375-L415) [x/stakeibc/client/cli/tx.go473-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L473-L502) [x/stakeibc/client/cli/tx.go296-327](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L296-L327)

### ICA Management Operations

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548) [x/stakeibc/client/cli/tx.go550-583](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L550-L583) [x/stakeibc/client/cli/tx.go647-681](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L647-L681)

### Advanced Operations

**Sources:** [x/stakeibc/client/cli/tx.go585-614](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L585-L614) [x/stakeibc/client/cli/tx.go616-645](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L616-L645) [x/stakeibc/client/cli/tx.go683-714](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L683-L714) [x/stakeibc/client/cli/tx.go716-743](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L716-L743) [x/stakeibc/client/cli/tx.go745-788](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L745-L788) [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838)

---

## Parameter System Architecture

The stakeibc module uses a hierarchical parameter system with validation at multiple levels:

**Validation Functions:**

| Parameter | Validator Function | Constraint |
| --- | --- | --- |
| Interval parameters | `isPositive()` | Must be > 0 |
| Timeout nanos | `validTimeoutNanos()` | 10 min ≤ value ≤ 1 hour |
| Min redemption rate | `validMinRedemptionRateThreshold()` | Must be ≥ 75 |
| Max redemption rate | `validMaxRedemptionRateThreshold()` | Must be ≤ 1000 |
| Commission | `isCommission()` | Must be ≤ 100 |
| Validator weight cap | `validValidatorWeightCap()` | 0 < value ≤ 100 |

**Sources:** [x/stakeibc/types/params.go10-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L50) [x/stakeibc/types/params.go120-140](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L120-L140) [x/stakeibc/types/params.go142-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L142-L234)

---

## Core Data Structure Hierarchy

The stakeibc module's state is organized around several key protobuf message types:

**Primary State Structures:**

| Structure | Proto Definition | Go Type | Purpose |
| --- | --- | --- | --- |
| `HostZone` | [proto/stride/stakeibc/host\_zone.proto26-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L26-L146) | [x/stakeibc/types/host\_zone.pb.go71-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L153) | Tracks each liquid staking zone |
| `Validator` | [proto/stride/stakeibc/validator.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/validator.proto) | Validator struct | Tracks validator state per host zone |
| `Params` | [proto/stride/stakeibc/params.proto27-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/params.proto#L27-L46) | [x/stakeibc/types/params.pb.go28-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L28-L46) | Module-wide parameters |
| `CommunityPoolRebate` | [proto/stride/stakeibc/host\_zone.proto10-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L10-L23) | [x/stakeibc/types/host\_zone.pb.go30-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L30-L35) | Fee rebate configuration |

**Sources:** [proto/stride/stakeibc/host\_zone.proto26-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L26-L146) [x/stakeibc/types/host\_zone.pb.go71-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L153) [x/stakeibc/types/params.pb.go28-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L28-L46)

---

## Message Type Taxonomy

All transaction types in the stakeibc module, organized by functional category:

**Message Service Definition:** [proto/stride/stakeibc/tx.proto14-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L14-L56)

**Message Registration:** [x/stakeibc/types/codec.go40-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L40-L61)

**Sources:** [proto/stride/stakeibc/tx.proto14-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L14-L56) [x/stakeibc/types/codec.go12-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L12-L69) [x/stakeibc/handler.go17-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L17-L92)

---

## Keeper Interface Structure

The `Keeper` struct provides the primary interface for interacting with stakeibc state:

**Keeper Definition:** [x/stakeibc/keeper/keeper.go28-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L28-L48)

**Key Methods:**

| Method | Purpose | Location |
| --- | --- | --- |
| `GetHostZone(ctx, chainId)` | Retrieve host zone by chain ID | keeper.go |
| `SetHostZone(ctx, hostZone)` | Persist host zone state | keeper.go |
| `GetICATimeoutNanos(ctx, epochType)` | Calculate ICA timeout with buffer | [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134) |
| `GetOuterSafetyBounds(ctx, zone)` | Get governance-controlled bounds | [x/stakeibc/keeper/keeper.go136-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L153) |
| `GetInnerSafetyBounds(ctx, zone)` | Get admin-controlled bounds | [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167) |

**Sources:** [x/stakeibc/keeper/keeper.go28-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L28-L91) [x/stakeibc/keeper/keeper.go113-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L167)

---

## Error Handling Patterns

Common error patterns in the stakeibc module follow Cosmos SDK conventions:

**Error Wrapping:**

```
errorsmod.Wrapf(types.ErrInvalidHostZone, "chainId: %s", msg.ChainId)
```

**Error Types Location:** Defined in `x/stakeibc/types/errors.go`

**Common Error Categories:**

| Category | Example Error | When Thrown |
| --- | --- | --- |
| Validation | `ErrInvalidToken` | Invalid token denomination |
| State | `ErrHostZoneNotFound` | Missing host zone lookup |
| Safety | `ErrRedemptionRateOutsideSafetyBounds` | Redemption rate violation |
| ICA | `ErrICAAccountNotFound` | Missing ICA address |
| Business Logic | `ErrHaltedHostZone` | Operations on halted zone |

**Validation Pattern in Messages:**

```
func (msg *MsgLiquidStake) ValidateBasic() error {
    // Address validation
    // Amount validation
    // Denom validation
}
```

**Sources:** [x/stakeibc/keeper/msg\_server.go222-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L250) [x/stakeibc/keeper/msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L164-L209)

---

## Query Interface

In addition to transactions, the stakeibc module exposes queries for reading state:

**Query Types:**

- Host zone queries (by chain ID, all host zones)
- Validator queries (by address, all validators for host zone)
- Parameter queries
- Epoch tracker queries

**Query Implementation:** Follows standard Cosmos SDK query service pattern defined in protobuf service definitions.

**Sources:** [x/stakeibc/keeper/keeper.go93-95](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L93-L95)

---

## Usage Examples

### Reading a Parameter Value

### Checking Safety Bounds

### Calculating ICA Timeout

**Sources:** [x/stakeibc/keeper/keeper.go113-134](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L134) [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167)

---

## Navigation Guide

For detailed information on specific reference topics, consult the child pages:

- **[CLI Commands](/8-1-cli-commands)** - Full syntax, parameters, examples for all 20+ commands
- **[Module Parameters](/8-2-module-parameters)** - Complete list of 16 parameters with validation rules and defaults
- **[Error Types](/8-3-error-types)** - Catalog of error codes with troubleshooting guidance
- **[Data Structures](/8-4-data-structures)** - Detailed protobuf message schemas and Go type definitions
- **[External Dependencies](/8-5-external-dependencies)** - Chain compatibility matrix and version requirements
