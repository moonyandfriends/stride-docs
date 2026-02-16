# Keeper Dependencies

Relevant source files

- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This document provides detailed technical documentation of the keeper dependencies within the `stakeibc` module. It explains the role of each keeper, how they are initialized, and how they interact to enable liquid staking functionality across multiple chains.

For information about how the stakeibc module fits into the overall application architecture, see [Application Structure](/4-1-application-structure). For details about specific stakeibc operations, see [StakeIBC Module](/5-stakeibc-module).

---

## Overview

The `stakeibc` keeper serves as the orchestration layer for Stride's liquid staking operations. It integrates eleven different keeper dependencies to coordinate complex cross-chain workflows including account management, token operations, ICA transactions, ICQ state queries, record persistence, and safety enforcement.

The keeper follows the standard Cosmos SDK keeper pattern, where each keeper provides a well-defined interface to a specific module's functionality. The stakeibc keeper composes these interfaces to implement sophisticated multi-chain liquid staking logic.

---

## Keeper Structure

### Main Keeper Definition

The stakeibc keeper is defined in [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48):

This structure contains all keeper dependencies required for liquid staking operations, plus auxiliary fields for encoding, storage, and parameters.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Keeper Dependencies Diagram

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Core Infrastructure Components

### Codec (cdc)

**Type:** `codec.Codec`

The codec handles protobuf serialization and deserialization of data structures. It is used extensively for:

- Marshaling host zones for storage: [x/stakeibc/keeper/host\_zone.go26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L26-L26)
- Unmarshaling host zones from storage: [x/stakeibc/keeper/host\_zone.go37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L37-L37)
- Encoding/decoding all protobuf messages

### Store Keys

**storeKey:** `storetypes.StoreKey` - Provides access to the persistent KV store for the stakeibc module. Used to store host zones, validators, trade routes, and other persistent state.

**memKey:** `storetypes.StoreKey` - Provides access to in-memory storage for transient data that doesn't need to persist across block boundaries.

### Parameter Store (paramstore)

**Type:** `paramtypes.Subspace`

Manages module parameters that control operational behavior. Parameters include:

- `DepositInterval`: Frequency of deposit processing (default: 1 epoch)
- `DelegateInterval`: Frequency of delegation operations (default: 1 epoch)
- `ReinvestInterval`: Frequency of reward reinvestment (default: 1 epoch)
- `RedemptionRateInterval`: Frequency of redemption rate updates (default: 1 epoch)
- `StrideCommission`: Commission percentage (default: 10%)
- `BufferSize`: ICA timeout buffer (default: 1/5 of epoch)
- `DefaultMinRedemptionRateThreshold`: Minimum redemption rate bound (default: 90%)
- `DefaultMaxRedemptionRateThreshold`: Maximum redemption rate bound (default: 150%)
- `ValidatorWeightCap`: Maximum validator weight percentage (default: 10%)

See [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50) for complete parameter definitions.

### Authority

**Type:** `string`

The authority address (typically the governance module) that is authorized to execute privileged operations like updating parameters or halting host zones.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48) [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50)

---

## Core Cosmos SDK Keeper Dependencies

### AccountKeeper

**Type:** `types.AccountKeeper` (interface)

**Purpose:** Manages accounts on the Stride chain.

**Key Operations:**

- Create module accounts for host zone deposits: [x/stakeibc/keeper/host\_zone.go139-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L139-L141)
- Remove module accounts during host zone cleanup: [x/stakeibc/keeper/host\_zone.go139-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L139-L141)
- Retrieve all accounts for token burning: [x/stakeibc/keeper/host\_zone.go120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L120-L120)
- Get module account addresses for reward collection

**Example Usage:**

### BankKeeper

**Type:** `bankkeeper.Keeper`

**Purpose:** Manages token transfers, minting, and burning operations on Stride.

**Key Operations:**

- Transfer tokens between accounts
- Mint stTokens during liquid staking
- Burn stTokens during redemption: [x/stakeibc/keeper/host\_zone.go126-128](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L126-L128)
- Query token balances
- Get token supply information

**Example Usage:**

### StakingKeeper

**Type:** `stakingkeeper.Keeper`

**Purpose:** Provides access to Stride's own validator set and staking information.

**Key Operations:**

- Query Stride validator information
- Access staking parameters
- Used primarily for Stride's internal staking, not host chain staking

**Note:** This keeper is for Stride's own chain. Host chain staking is managed via ICA transactions.

### IBCKeeper

**Type:** `ibckeeper.Keeper`

**Purpose:** Core IBC protocol functionality.

**Key Operations:**

- Manage IBC channels and connections
- Handle IBC packet lifecycle
- Verify IBC light client states
- Process IBC acknowledgments and timeouts

**Usage Context:** While stakeibc uses IBCKeeper indirectly through other keepers (ICA, ICQ), it provides the foundational cross-chain communication layer.

**Sources:** [x/stakeibc/keeper/host\_zone.go120-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L120-L141)

---

## ICA and ICQ Keeper Dependencies

### ICAControllerKeeper

**Type:** `icacontrollerkeeper.Keeper`

**Purpose:** Controls interchain accounts on remote host chains.

**Key Operations:**

- Register new ICA accounts on host chains
- Submit ICA transactions (delegate, undelegate, withdraw rewards)
- Query ICA account addresses
- Handle ICA channel setup

**Integration:** Central to all host chain operations. Stakeibc uses ICA to control multiple account types per host zone:

- Delegation ICA
- Withdrawal (Fee) ICA
- Redemption ICA
- Community Pool Deposit ICA
- Community Pool Return ICA

**Example Flow:**

1. Stakeibc builds ICA transaction message (e.g., MsgDelegate)
2. Submits via `ICAControllerKeeper.SendTx()`
3. IBC relayer delivers packet to host chain
4. Host chain ICA Host module executes transaction
5. Acknowledgment returns to Stride
6. ICACallbacksKeeper routes to appropriate callback handler

### InterchainQueryKeeper

**Type:** `icqkeeper.Keeper`

**Purpose:** Submit and process interchain queries (ICQ) to read state from host chains.

**Key Operations:**

- Submit queries for validator data (delegation amounts, exchange rates)
- Submit queries for account balances
- Process query responses with merkle proofs
- Verify responses against IBC light client consensus state

**Usage Pattern:**

- Stakeibc submits queries via `InterchainQueryKeeper.MakeRequest()`
- Off-chain ICQ relayer reads state from host chain
- ICQ relayer submits response with merkle proof
- InterchainQueryKeeper verifies proof against light client
- Callback handler processes verified data

**Key Queries:**

- Validator delegations
- Validator exchange rates (shares to tokens)
- ICA account balances
- Withdrawal address settings

### ICACallbacksKeeper

**Type:** `icacallbackskeeper.Keeper`

**Purpose:** Register and execute callback handlers for ICA transaction acknowledgments.

**Key Operations:**

- Register callback handlers for specific ICA transactions
- Route acknowledgments to appropriate callbacks
- Execute callback logic on success or failure
- Clean up callback state after execution

**Registered Callbacks:**

- `DelegateCallback`: After delegation completes
- `UndelegateCallback`: After undelegation initiates
- `RedemptionCallback`: After user redemption unbonding
- `ReinvestCallback`: After reward reinvestment
- `RebalanceCallback`: After validator rebalancing
- `ClaimCallback`: After reward claiming
- `DetokenizeCallback`: After LSM token detokenization

For details on the callback system, see [ICA Callback System](/5-6-ica-callback-system).

**Sources:** [x/stakeibc/keeper/keeper.go35-42](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L35-L42)

---

## Custom Stride Keeper Dependencies

### RecordsKeeper

**Type:** `recordsmodulekeeper.Keeper`

**Purpose:** Manages liquid staking record lifecycle and persistence.

**Key Record Types:**

- **DepositRecord**: Tracks user deposits awaiting delegation
- **EpochUnbondingRecord**: Batches unbondings per day epoch
- **UserRedemptionRecord**: Tracks individual user redemptions
- **LSMTokenDeposit**: Tracks LSM tokenized share deposits

**Key Operations:**

- Create/read/update/delete records
- Transfer IBC tokens (via embedded TransferKeeper)
- Set total escrow amounts: [x/stakeibc/keeper/host\_zone.go132](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L132-L132)
- Query records by host zone or status

**Example Usage:**

### RatelimitKeeper

**Type:** `types.RatelimitKeeper` (interface)

**Purpose:** Enforces rate limits on IBC transfers to prevent exploits.

**Key Operations:**

- Add/remove whitelisted address pairs: [x/stakeibc/keeper/host\_zone.go171-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L171-L175)
- Add/remove blacklisted denoms: [x/stakeibc/keeper/host\_zone.go178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L178-L178)
- Check transfer amounts against configured thresholds
- Track transfer quotas and time windows

**Whitelisted Pairs:**

- Deposit address → Delegation ICA
- Fee ICA → Reward Collector
- Community Pool pairs (various flows)

These whitelist entries bypass rate limits for critical protocol operations.

### ICAOracleKeeper

**Type:** `types.ICAOracleKeeper` (interface)

**Purpose:** Provides price feed data for trade route operations.

**Key Operations:**

- Query oracle prices for token pairs
- Submit oracle updates via ICA
- Manage oracle validator set

**Usage:** Primarily used in trade route operations to convert reward tokens back to native tokens via DEX swaps at fair market rates.

### ConsumerKeeper

**Type:** `types.ConsumerKeeper` (interface)

**Purpose:** Interface to Interchain Security (ICS) consumer chain functionality.

**Key Operations:**

- Query consumer chain parameters
- Manage validator set coordination
- Handle cross-chain validation rewards

**Context:** Used when Stride operates as a consumer chain secured by a provider chain (e.g., Cosmos Hub).

**Sources:** [x/stakeibc/keeper/host\_zone.go132-178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L132-L178) [x/stakeibc/keeper/keeper.go43-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L43-L46)

---

## Keeper Initialization

The stakeibc keeper is constructed in the application's initialization sequence via the `NewKeeper` function:

### NewKeeper Function

Defined in [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91):

**Parameters:**

1. `cdc codec.Codec` - Codec for serialization
2. `storeKey storetypes.StoreKey` - Main store key
3. `memKey storetypes.StoreKey` - Memory store key
4. `ps paramtypes.Subspace` - Parameter subspace
5. `authority string` - Governance authority
6. `accountKeeper types.AccountKeeper` - Account keeper
7. `bankKeeper bankkeeper.Keeper` - Bank keeper
8. `icacontrollerkeeper icacontrollerkeeper.Keeper` - ICA controller
9. `ibcKeeper ibckeeper.Keeper` - IBC keeper
10. `interchainQueryKeeper icqkeeper.Keeper` - ICQ keeper
11. `RecordsKeeper recordsmodulekeeper.Keeper` - Records keeper
12. `StakingKeeper stakingkeeper.Keeper` - Staking keeper
13. `ICACallbacksKeeper icacallbackskeeper.Keeper` - ICA callbacks
14. `RatelimitKeeper types.RatelimitKeeper` - Ratelimit keeper
15. `icaOracleKeeper types.ICAOracleKeeper` - Oracle keeper
16. `ConsumerKeeper types.ConsumerKeeper` - Consumer keeper

**Initialization Steps:**

1. Check if parameter key table is set: [x/stakeibc/keeper/keeper.go69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L69-L69)
2. If not set, initialize with default table: [x/stakeibc/keeper/keeper.go70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L70-L70)
3. Construct and return keeper with all dependencies: [x/stakeibc/keeper/keeper.go73-90](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L73-L90)

**Sources:** [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91)

---

## Keeper Interaction Patterns

### Host Zone Operations Flow

The following diagram illustrates how multiple keepers interact during common host zone operations:

### Multi-Keeper Operation Example: UnregisterHostZone

The `UnregisterHostZone` function demonstrates complex keeper orchestration [x/stakeibc/keeper/host\_zone.go112-184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L112-L184):

| Step | Keeper Used | Operation | Purpose |
| --- | --- | --- | --- |
| 1 | stakeibc | GetHostZone | Retrieve host zone data |
| 2 | AccountKeeper | GetAllAccounts | List all accounts on chain |
| 3 | BankKeeper | GetBalance | Get stToken balance per account |
| 4 | BankKeeper | SendCoinsFromAccountToModule | Transfer stTokens to module |
| 5 | BankKeeper | BurnCoins | Burn all stTokens |
| 6 | RecordsKeeper | SetTotalEscrowForDenom | Reset escrow to zero |
| 7 | AccountKeeper | RemoveAccount | Delete deposit address |
| 8 | AccountKeeper | RemoveAccount | Delete community pool addresses |
| 9 | RecordsKeeper | GetAllDepositRecord | Query deposit records |
| 10 | RecordsKeeper | RemoveDepositRecord | Delete host zone deposits |
| 11 | RecordsKeeper | GetAllEpochUnbondingRecord | Query unbonding records |
| 12 | RecordsKeeper | SetEpochUnbondingRecord | Remove host zone unbondings |
| 13 | RecordsKeeper | GetAllUserRedemptionRecord | Query redemption records |
| 14 | RecordsKeeper | RemoveUserRedemptionRecord | Delete host zone redemptions |
| 15 | RatelimitKeeper | RemoveWhitelistedAddressPair | Remove whitelist entries (5x) |
| 16 | RatelimitKeeper | RemoveDenomFromBlacklist | Remove blacklisted denom |
| 17 | stakeibc | RemoveHostZone | Delete host zone struct |

**Sources:** [x/stakeibc/keeper/host\_zone.go112-184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L112-L184)

---

## Parameter Management

### Reading Parameters

The keeper provides a helper method to read module parameters:

Common parameters accessed:

- `types.KeyBufferSize`: ICA timeout buffer calculation [x/stakeibc/keeper/keeper.go120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L120-L120)
- `types.KeyDefaultMinRedemptionRateThreshold`: Safety bounds [x/stakeibc/keeper/keeper.go138](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L138-L138)
- `types.KeyDefaultMaxRedemptionRateThreshold`: Safety bounds [x/stakeibc/keeper/keeper.go145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L145-L145)

### Safety Bounds Calculation

The keeper provides methods to calculate redemption rate bounds using parameters and host zone overrides:

**GetOuterSafetyBounds** [x/stakeibc/keeper/keeper.go136-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L153):

- Retrieves default bounds from parameters
- Overrides with host-zone-specific bounds if set
- Returns (minBound, maxBound)

**GetInnerSafetyBounds** [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167):

- Starts with outer bounds
- Applies tighter inner bounds if configured
- Used for calibration checks

**Sources:** [x/stakeibc/keeper/keeper.go113-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L167)

---

## Keeper Interface Table

The following table summarizes all keeper dependencies:

| Keeper | Package | Export Status | Primary Use Cases |
| --- | --- | --- | --- |
| cdc | cosmossdk.io/codec | Private | Protobuf marshaling/unmarshaling |
| storeKey | cosmossdk.io/store/types | Private | Persistent state storage |
| memKey | cosmossdk.io/store/types | Private | Transient state storage |
| paramstore | cosmos-sdk/x/params | Private | Module parameter access |
| authority | string | Private | Governance authority validation |
| ICAControllerKeeper | ibc-go/ica/controller | Public | Submit ICA transactions |
| IBCKeeper | ibc-go/core | Public | IBC protocol operations |
| bankKeeper | cosmos-sdk/x/bank | Private | Token transfers, mint, burn |
| AccountKeeper | cosmos-sdk/x/auth | Public | Account management |
| InterchainQueryKeeper | stride/x/interchainquery | Public | Submit/process ICQ queries |
| RecordsKeeper | stride/x/records | Public | LS record management |
| StakingKeeper | cosmos-sdk/x/staking | Public | Stride validator info |
| ICACallbacksKeeper | stride/x/icacallbacks | Public | ICA callback routing |
| RatelimitKeeper | stride/x/ratelimit | Public | Transfer rate limiting |
| ICAOracleKeeper | stride/x/icaoracle | Public | Price feed data |
| ConsumerKeeper | interchain-security | Public | ICS consumer operations |

**Export Status:** Public keepers are exported (uppercase field name) and can be accessed by other modules. Private keepers are lowercase and internal to the package.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Error Handling

When keeper operations fail, the stakeibc module uses typed errors for clear debugging. Common error patterns include:

**Host Zone Errors:**

- `ErrHostZoneNotFound`: [x/stakeibc/types/errors.go27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L27-L27)
- `ErrHaltedHostZone`: [x/stakeibc/types/errors.go49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L49-L49)
- `ErrInvalidHostZone`: [x/stakeibc/types/errors.go11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L11-L11)

**ICA/ICQ Errors:**

- `ErrICAAccountNotFound`: [x/stakeibc/types/errors.go39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L39-L39)
- `ErrICATxFailed`: [x/stakeibc/types/errors.go40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L40-L40)
- `ErrICQFailed`: [x/stakeibc/types/errors.go41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L41-L41)

**Safety Errors:**

- `ErrRedemptionRateOutsideSafetyBounds`: [x/stakeibc/types/errors.go35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L35-L35)
- `ErrSlashExceedsSafetyThreshold`: [x/stakeibc/types/errors.go43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L43-L43)
- `ErrCalibrationThresholdExceeded`: [x/stakeibc/types/errors.go59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L59-L59)

For a complete error catalog, see [Error Types](/8-3-error-types).

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)

---

## Summary

The stakeibc keeper serves as the central orchestration point for liquid staking operations, integrating eleven keeper dependencies to enable:

1. **Cross-chain coordination** via ICAControllerKeeper and IBCKeeper
2. **State verification** via InterchainQueryKeeper
3. **Token operations** via BankKeeper and AccountKeeper
4. **Record persistence** via RecordsKeeper
5. **Safety enforcement** via RatelimitKeeper
6. **Asynchronous callbacks** via ICACallbacksKeeper
7. **Oracle price feeds** via ICAOracleKeeper
8. **Configurable behavior** via paramstore

This architecture enables clean separation of concerns while maintaining the flexibility to coordinate complex multi-chain liquid staking workflows. Each keeper encapsulates specific functionality, and the stakeibc keeper composes these capabilities into coherent user-facing operations.
