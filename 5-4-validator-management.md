# Validator Management

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/keeper/rebalance.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This document describes how validators are managed within the StakeIBC module. It covers the lifecycle of validators on host zones, including adding new validators, modifying their weights, removing validators, and the automatic rebalancing system that ensures delegations are distributed according to configured weights.

For information about the actual delegation operations to validators, see [Epoch-Driven Operations](/5-5-epoch-driven-operations). For validator slash detection and recovery mechanisms, see [ICA Callback System](/5-6-ica-callback-system).

---

## Validator Data Structure

Each host zone maintains a list of validators stored in the `HostZone.Validators` field. The validator structure contains essential information for managing delegations and monitoring validator status.

**Key Validator Fields:**

| Field | Purpose |
| --- | --- |
| `Name` | Human-readable identifier for the validator |
| `Address` | Bech32-encoded validator operator address on the host chain |
| `Weight` | Relative weight determining delegation proportion (higher = more stake) |
| `Delegation` | Current amount of tokens delegated to this validator |
| `SlashQueryProgressTracker` | Tracks total deposits processed to determine when to query for slashing |
| `SlashQueryCheckpoint` | Threshold that triggers a slash query when exceeded |
| `SlashQueryInProgress` | Boolean flag indicating if a slash query is currently pending |
| `SharesToTokensRate` | Exchange rate between validator shares and tokens (detects slashing) |
| `DelegationChangesInProgress` | Counter for in-flight delegation/undelegation operations |

Sources: [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [proto/stride/stakeibc/validator.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/validator.proto)

---

## Adding Validators

Validators are added to a host zone through the `MsgAddValidators` transaction. Multiple validators can be added in a single transaction using a JSON file format.

### Add Validators Message Flow

**JSON Format for Adding Validators:**

### Validation Checks

When adding validators, the following checks are performed:

1. **Uniqueness Check**: Validator address and name must not already exist on the host zone
2. **Weight Cap Check**: After adding all validators, no validator's weight percentage can exceed 10% (when there are ≥10 validators)
3. **ICQ Submission**: A shares-to-tokens rate query is submitted for each new validator to establish their baseline rate

Sources: [x/stakeibc/keeper/msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L107) [x/stakeibc/client/cli/tx.go329-372](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L372) [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go)

---

## Changing Validator Weights

Validator weights determine the proportional distribution of delegations. Weights can be modified for individual validators or multiple validators at once.

### Weight Change Commands

**Single Validator:**

**Multiple Validators:**

### Weight Distribution Algorithm

The algorithm in `GetTargetValAmtsForHostZone` distributes delegations proportionally based on weights, with any rounding remainder going to the highest-weighted validator.

Sources: [x/stakeibc/keeper/host\_zone.go231-281](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L231-L281) [x/stakeibc/keeper/msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L120-L152) [x/stakeibc/client/cli/tx.go374-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L374-L471)

---

## Removing Validators

Validators can be removed from a host zone using the `MsgDeleteValidator` transaction. However, validators with existing delegations cannot be removed until their stake is rebalanced to other validators.

### Delete Validator Flow

**Removal Requirements:**

- Validator must have zero delegation amount
- No undelegations can be in progress (`DelegationChangesInProgress == 0`)
- The validator will be completely removed from the host zone's validator set

Sources: [x/stakeibc/keeper/msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L109-L118) [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go) [x/stakeibc/client/cli/tx.go473-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L473-L502)

---

## Validator Weight Cap

To prevent excessive centralization, Stride enforces a weight cap that limits any single validator from receiving more than 10% of total delegations (when the host zone has ≥10 validators).

### Weight Cap Calculation

**Weight Cap Logic:**

- Only enforced when host zone has ≥10 validators (`MinValidatorsBeforeWeightCapCheck`)
- Checked after adding validators and changing weights
- Calculated as: `(validator.Weight / totalWeight) * 100`
- Maximum allowed percentage: 10%

Sources: [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go) [x/stakeibc/keeper/host\_zone.go19-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L19-L21)

---

## Rebalancing System

Rebalancing redistributes stake across validators according to their configured weights. This is necessary when LSM liquid stakes create uneven distributions or when validator weights are changed.

### Rebalancing Schedule

**Key Points:**

- Rebalancing occurs during the `DAY_EPOCH` (24 hours on mainnet)
- Frequency is limited to once per unbonding period (+1 day buffer for safety)
- For a 21-day unbonding period, rebalancing occurs every 22 days
- The buffer prevents race conditions during the unbonding completion

Sources: [x/stakeibc/keeper/rebalance.go33-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L33-L59)

### Rebalancing Algorithm

The rebalancing process identifies validators with surplus stake and those with deficit stake, then issues redelegation messages to transfer stake from surplus to deficit validators.

**Rebalancing Process:**

1. **Calculate Target Delegations**: Use `GetTargetValAmtsForHostZone()` to determine ideal delegation per validator based on weights
2. **Calculate Deltas**: Compare actual vs. target delegations to find surplus (positive delta) and deficit (negative delta) validators
3. **Pair Validators**: Match surplus validators with deficit validators
4. **Generate Redelegation Messages**: Create `MsgBeginRedelegate` messages to move stake
5. **Batch and Submit**: Group messages in batches of 5 and submit via ICA
6. **Track In-Progress**: Flag validators with `DelegationChangesInProgress` to prevent concurrent operations

Sources: [x/stakeibc/keeper/rebalance.go62-268](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L62-L268) [x/stakeibc/keeper/host\_zone.go231-281](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L231-L281)

### Rebalancing Example

Consider a host zone with 3 validators:

| Validator | Weight | Current Delegation | Target Delegation | Delta |
| --- | --- | --- | --- | --- |
| val1 | 1 | 5000 | 2500 | +2500 (surplus) |
| val2 | 2 | 3000 | 5000 | -2000 (deficit) |
| val3 | 1 | 2000 | 2500 | -500 (deficit) |

**Redelegation Operations:**

1. Redelegate 2000 from val1 → val2 (satisfies val2's deficit)
2. Redelegate 500 from val1 → val3 (satisfies val3's deficit)

**Result:**

- val1: 2500 tokens
- val2: 5000 tokens
- val3: 2500 tokens

The distribution now matches the 1:2:1 weight ratio.

---

## Manual Rebalancing

In addition to automatic rebalancing, operators can trigger rebalancing manually using the `MsgRebalanceValidators` transaction.

**Command:**

The `num-rebalance` parameter is currently unused and will rebalance all validators regardless of the value provided.

Sources: [x/stakeibc/keeper/msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L154-L162) [x/stakeibc/client/cli/tx.go296-327](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L296-L327)

---

## Validator Slash Query System

To detect when validators have been slashed, Stride periodically queries each validator's shares-to-tokens exchange rate via Interchain Queries (ICQ).

### Slash Query Checkpoints

**Checkpoint Calculation:**

```
SlashQueryCheckpoint = (ValidatorSlashQueryThreshold × TotalDelegations) / 100
```

Default threshold is 10%, meaning a query is triggered when deposits to a validator reach 10% of total host zone delegations.

### Slash Detection and Response

When a slash is detected (validator's shares-to-tokens rate decreased), the validator is marked as slashed and excluded from future operations until manually reviewed and cleared.

**Validators excluded during slash query:**

- Excluded from delegation operations
- Excluded from weight calculations
- Excluded from rebalancing operations

Sources: [x/stakeibc/keeper/lsm\_liquid\_stake.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/lsm_liquid_stake.go) [x/stakeibc/keeper/icq\_callbacks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/icq_callbacks.go) [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go)

---

## Key Functions and Entry Points

| Function | Location | Purpose |
| --- | --- | --- |
| `AddValidators()` | [x/stakeibc/keeper/msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L107) | Message handler for adding new validators |
| `DeleteValidator()` | [x/stakeibc/keeper/msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L109-L118) | Message handler for removing validators |
| `ChangeValidatorWeight()` | [x/stakeibc/keeper/msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L120-L152) | Message handler for updating validator weights |
| `RebalanceValidators()` | [x/stakeibc/keeper/msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L154-L162) | Message handler for manual rebalancing |
| `RebalanceAllHostZones()` | [x/stakeibc/keeper/rebalance.go33-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L33-L59) | Automatic rebalancing called from epoch hook |
| `GetTargetValAmtsForHostZone()` | [x/stakeibc/keeper/host\_zone.go231-281](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L231-L281) | Calculates target delegations based on weights |
| `GetValidatorDelegationDifferences()` | [x/stakeibc/keeper/rebalance.go219-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L219-L267) | Computes delegation deltas for rebalancing |
| `GetRebalanceICAMessages()` | [x/stakeibc/keeper/rebalance.go130-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go#L130-L214) | Builds redelegation messages |
| `CheckValidatorWeightsBelowCap()` | [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go) | Enforces 10% weight cap |
| `AddValidatorToHostZone()` | [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go) | Core logic for adding a validator |
| `RemoveValidatorFromHostZone()` | [x/stakeibc/keeper/validator.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/validator.go) | Core logic for removing a validator |

---

## CLI Command Reference

Sources: [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62) [x/stakeibc/client/cli/tx.go329-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L502)
