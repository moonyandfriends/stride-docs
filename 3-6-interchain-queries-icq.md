# Interchain Queries (ICQ)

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

This document explains how Stride uses Interchain Queries (ICQ) to read state from remote chains in a trustless manner. ICQ enables Stride to query host chain state such as validator information, account balances, and delegation amounts without relying on centralized oracles. For information about controlling accounts on remote chains, see [Interchain Accounts (ICA)](/3-5-interchain-accounts-ica).

## Overview

Interchain Queries allow Stride to fetch and verify data from host chains using cryptographic proofs. Unlike ICA, which enables remote transaction execution, ICQ provides read-only access to blockchain state. The system leverages IBC light clients to cryptographically verify query responses, ensuring data integrity without requiring trust in external parties.

ICQ is essential for liquid staking operations because Stride needs to:

- Query validator sets and their voting power to determine delegation targets
- Check account balances to verify transfers completed successfully
- Monitor delegation amounts to calculate accurate redemption rates
- Verify unbonding records to determine when tokens are claimable

Sources: [README.md1-140](https://github.com/moonyandfriends/stride/blob/fec6f9e4/README.md#L1-L140) [x/interchainquery/keeper/keeper.go1-104](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L1-L104)

## ICQ Architecture

**ICQ Request and Response Flow**

The system consists of three main components:

- **ICQ Keeper**: Manages query lifecycle, stores queries, validates responses, and invokes callbacks
- **ICQ Relayer**: Off-chain process that reads query events, fetches data from host chains, and submits responses with proofs
- **IBC Light Client**: Verifies cryptographic proofs to ensure response authenticity

Sources: [x/interchainquery/keeper/keeper.go20-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L20-L36) [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214) [x/interchainquery/keeper/abci.go14-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L14-L49)

## Query Lifecycle

### 1. Query Submission

Modules submit ICQ requests by calling `SubmitICQRequest` on the ICQ keeper. A query must specify:

| Field | Description |
| --- | --- |
| `ChainId` | Target chain identifier (e.g., "cosmoshub-4") |
| `ConnectionId` | IBC connection to use for proof verification |
| `QueryType` | Type of query (e.g., "store/bank/key", "store/staking/key") |
| `RequestData` | Serialized query key (e.g., account address for balance queries) |
| `CallbackModule` | Module that registered the callback handler |
| `CallbackId` | Specific callback function to invoke |
| `TimeoutDuration` | Maximum time to wait for response |
| `TimeoutPolicy` | Action to take on timeout (reject, retry, or execute anyway) |

The keeper validates the query, generates a unique query ID, and stores it:

Sources: [x/interchainquery/keeper/keeper.go52-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L52-L87) [x/interchainquery/keeper/queries.go38-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L38-L69)

### 2. Event Emission

At the end of each block, the ICQ keeper's `EndBlocker` iterates through all pending queries (where `RequestSent` is false) and emits events for each:

**Query Event Emission Process**

The emitted event contains all information the relayer needs to execute the query: query ID, chain ID, connection ID, query type, and the encoded request data.

Sources: [x/interchainquery/keeper/abci.go14-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go#L14-L49)

### 3. Relayer Query Execution

The off-chain ICQ relayer (typically Hermes with ICQ support) listens for query events, executes queries against the host chain's RPC/gRPC endpoints, and obtains both the result data and a merkle proof of inclusion/exclusion:

Sources: [dockernet/config.sh183-186](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L183-L186) [dockernet/docker-compose.yml182-186](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L182-L186)

### 4. Response Submission

The relayer submits a `MsgSubmitQueryResponse` transaction back to Stride containing:

- Query ID (to match with stored query)
- Result data
- Merkle proof (for "key" queries)
- Height at which the query was executed

Sources: [x/interchainquery/keeper/msg\_server.go169-214](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L169-L214)

### 5. Proof Verification

**Query Response Verification Flow**

For queries of type `store/*/key`, the keeper performs cryptographic verification:

1. **Retrieve Consensus State**: Gets the IBC light client consensus state at `proofHeight + 1` from the host chain
2. **Extract Proof Specs**: Obtains merkle proof specifications from the Tendermint client state
3. **Construct Merkle Path**: Builds the path from query type and request data
4. **Verify Proof**:
   - For non-empty results: Calls `VerifyMembership` to prove the data exists at the specified key
   - For empty results: Calls `VerifyNonMembership` to prove no data exists at the key

The verification ensures that:

- The proof height is newer than the submission height (prevents historical queries)
- The merkle proof chains to the consensus state's root hash
- The data integrity is cryptographically guaranteed

Sources: [x/interchainquery/keeper/msg\_server.go35-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L35-L112)

### 6. Callback Invocation

After successful verification, the keeper invokes the registered callback handler. The system supports multiple modules registering different callbacks:

**Callback Resolution Process**

The keeper iterates through all registered module callback handlers until it finds one that has registered the specified `CallbackId`, then invokes it with the query result data.

Sources: [x/interchainquery/keeper/msg\_server.go137-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L137-L166) [x/interchainquery/keeper/keeper.go38-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L38-L45)

## Query Structure and Types

### Query Data Structure

The `Query` type contains all information needed to execute and verify an interchain query:

### Common Query Types

| Query Type | Purpose | Request Data Format |
| --- | --- | --- |
| `store/bank/key` | Query account balance | Address + denom key |
| `store/staking/key` | Query delegation/validator info | Delegation or validator key |
| `store/distribution/key` | Query reward amounts | Delegator/validator key |
| `custom/staking/validators` | Query validator set | Pagination parameters |

The query type determines whether proof verification is required. Queries ending in `/key` require merkle proofs, while `custom/*` queries do not.

Sources: [x/interchainquery/keeper/queries.go23-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L23-L69)

## Timeout Handling

Queries can timeout if the relayer fails to respond within the specified duration. The `TimeoutPolicy` determines the action:

**Timeout Policy State Machine**

The retry policy deletes the old query and submits a new one with a fresh timeout and unique ID. This is useful for non-critical queries where eventual consistency is acceptable.

Sources: [x/interchainquery/keeper/msg\_server.go114-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go#L114-L135) [x/interchainquery/keeper/keeper.go90-103](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go#L90-L103)

## Integration with StakeIBC

The `stakeibc` module is the primary consumer of ICQ functionality. While epoch-driven operations primarily use ICA for remote actions (see [Epoch-Driven Operations](/5-5-epoch-driven-operations)), ICQ is used to query host chain state when needed.

### Common StakeIBC ICQ Use Cases

1. **Validator Set Queries**: Retrieve the list of active validators and their voting power to determine optimal delegation distribution
2. **Balance Queries**: Verify ICA account balances after transfers complete
3. **Delegation Queries**: Check actual delegated amounts to calculate redemption rates
4. **Slash Query**: Verify if a validator was slashed when processing LSM tokenized shares

The callback module is set to `"stakeibc"` and various callback IDs identify the specific handler function to invoke when the query completes.

Sources: [x/stakeibc/keeper/hooks.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L1-L183)

## Query Relayer Infrastructure

### Hermes Relayer with ICQ Support

The ICQ relayer runs as an off-chain process alongside standard IBC relayers. In Stride's dockernet testing environment, Hermes is configured with ICQ support:

Sources: [dockernet/docker-compose.yml182-186](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/docker-compose.yml#L182-L186) [dockernet/config.sh1-634](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/config.sh#L1-L634)

### Relayer Operations

The relayer performs these operations continuously:

1. **Subscribe to Events**: Listens for `query_request` events on the Stride chain
2. **Parse Query Details**: Extracts chain ID, connection ID, query type, and request data from events
3. **Execute Query**: Calls the host chain's RPC/gRPC endpoint with the query parameters
4. **Obtain Proof**: For key queries, requests a merkle proof of the query result
5. **Submit Response**: Constructs and broadcasts `MsgSubmitQueryResponse` to Stride

The relayer must have access to:

- Stride RPC endpoint (to receive events and submit responses)
- Host chain RPC/gRPC endpoints (to execute queries)
- Sufficient tokens on Stride (to pay for transaction fees)

Sources: [dockernet/src/start\_relayers.sh1-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/src/start_relayers.sh#L1-L35)

## Query ID Generation

Query IDs are generated by hashing query parameters to create deterministic identifiers:

This approach means identical queries (same module, connection, query type, and request data) will have the same ID. If the same query is re-submitted, it simply updates the timeout and replaces the stored query rather than creating a duplicate.

For cases where unique queries are required (such as retries), the `forceUnique` flag can be set to append a monotonically increasing counter to the query key before hashing.

Sources: [x/interchainquery/keeper/queries.go23-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L23-L36) [x/interchainquery/keeper/queries.go99-117](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L99-L117)

## Balance Query Result Handling

A special consideration exists for balance queries due to SDK version differences. The `UnmarshalAmountFromBalanceQuery` helper function handles two formats:

| SDK Version | Return Type | Handling |
| --- | --- | --- |
| < v46 | `sdk.Coin` | Unmarshal as Coin, extract Amount field |
| ≥ v46 | `sdkmath.Int` | Unmarshal directly as Int |

The function attempts Int unmarshaling first, and falls back to Coin unmarshaling if that fails. Empty query responses (indicating unregistered accounts) are treated as zero balances.

Sources: [x/interchainquery/keeper/queries.go148-181](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go#L148-L181)

## Testing ICQ

### DockerNet Integration

The dockernet testing environment includes ICQ relayer setup:

Integration tests verify ICQ functionality indirectly through stakeibc operations that depend on successful queries, such as validator delegation and redemption rate updates.

Sources: [dockernet/tests/integration\_tests.bats1-396](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/tests/integration_tests.bats#L1-L396) [dockernet/README.md1-176](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/README.md#L1-L176)
