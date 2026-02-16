# External Dependencies

Relevant source files

- [.gitmodules](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules)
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
- [dockernet/dockerfiles/Dockerfile.juno](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno)
- [dockernet/dockerfiles/Dockerfile.osmo](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo)
- [dockernet/dockerfiles/Dockerfile.relayer](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer)
- [dockernet/dockerfiles/Dockerfile.stars](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.stars)
- [go.mod](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod)
- [go.sum](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.sum)
- [scripts/consumer/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/consumer/README.md)
- [testutil/consumer.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go)
- [testutil/network/network.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/network/network.go)
- [x/stakeibc/types/expected\_keepers.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/expected_keepers.go)

## Purpose and Scope

This page documents all external dependencies used by Stride, including Go module dependencies, external blockchain implementations for testing infrastructure, and dependency management strategies. This covers both runtime dependencies and development/testing dependencies.

For information about the specific keeper dependencies within Stride modules, see [Keeper Dependencies](/4-4-keeper-dependencies). For testing infrastructure setup, see [Testing Infrastructure](/6-2-testing-infrastructure).

---

## Go Module Dependencies

### Overview

Stride's dependency tree is defined in [go.mod1-226](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L226) and consists of three main categories:

1. **Core Cosmos SDK and Infrastructure**: Base blockchain functionality
2. **IBC and Cross-Chain Protocols**: Inter-blockchain communication
3. **Stride-Specific Customizations**: Forked dependencies with custom modifications

### Core Cosmos SDK Stack

**Sources:** [go.mod7-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L7-L49) [app/app.go1-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1-L100)

### IBC and Middleware Stack

**Sources:** [go.mod27-32](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L27-L32) [app/app.go101-114](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L101-L114)

### Interchain Security Dependencies

Stride operates as a consumer chain secured by the Cosmos Hub provider chain through Interchain Security (ICS).

**Sources:** [go.mod34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L34-L34) [app/app.go136-138](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L136-L138) [app/ante\_handler.go13-14](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/ante_handler.go#L13-L14)

### Dependency Version Matrix

| Category | Package | Version | Purpose |
| --- | --- | --- | --- |
| **Blockchain Core** | cosmos-sdk | v0.50.14 | Base blockchain framework |
|  | cometbft | v0.38.21 | Consensus engine |
|  | cosmos-db | v1.1.3 | Database abstraction |
| **IBC** | ibc-go/v8 | v8.7.0 | Inter-blockchain communication |
|  | ibc-apps/packet-forward-middleware/v8 | v8.2.0 | Multi-hop IBC routing |
|  | ibc-apps/ibc-hooks/v8 | v8.0.0 | IBC packet hooks for Wasm |
|  | ibc-apps/rate-limiting/v8 | v8.1.0 | IBC transfer rate limiting |
| **Smart Contracts** | CosmWasm/wasmd | v0.54.0 | Wasm VM module |
|  | CosmWasm/wasmvm/v2 | v2.2.4 | Wasm VM runtime |
| **Security** | interchain-security/v6 | v6.4.1 | Consumer chain security |
| **Custom Modules** | evmos/vesting | v1.0.0 (fork) | Vesting with validation |

**Sources:** [go.mod7-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L7-L49)

---

## Dependency Customizations

### Replace Directives

Stride uses several `replace` directives in [go.mod228-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L228-L249) to override default dependencies:

**Sources:** [go.mod228-249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L228-L249)

#### Stride Vesting Fork Details

The custom vesting module fork adds validation to prevent incorrect account type conversions:

- **Original**: `github.com/evmos/vesting`
- **Fork**: `github.com/Stride-Labs/vesting v1.0.0-check-base-account-sdk50-rc2`
- **Purpose**: Ensures an account is a `BaseAccount` type before converting to vesting account
- **Pull Request**: Referenced in [go.mod238-240](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L238-L240)

**Sources:** [go.mod237-240](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L237-L240) [app/upgrades/v14/upgrades.go24](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go#L24-L24)

---

## External Chain Dependencies

### Testing Infrastructure Chains

Stride's integration testing environment (DockerNet) includes multiple external blockchain implementations as Git submodules:

**Sources:** [.gitmodules1-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L44)

### Chain Version Details

| Chain | Repository | Version | Purpose | Notes |
| --- | --- | --- | --- | --- |
| Relayer | cosmos/relayer | v2.4.2 | IBC packet relay | Used for ICQ support |
| Gaia | cosmos/gaia | v18.1.0 | Cosmos Hub testing | Primary liquid staking target |
| Juno | CosmosContracts/juno | v14.1.0 | CosmWasm testing | Smart contract integration |
| Osmosis | Stride-Labs/osmosis | v27.0.0-no-fees | AMM testing | Custom fork with no fees |
| Stargaze | public-awesome/stargaze | v9.0.1 | NFT chain testing | Additional integration target |
| Evmos | evmos/evmos | ec337e0357ae | EVM chain testing | EVM compatibility testing |
| dYdX | dydxprotocol/v4-chain | protocol/v3.0.0-rc1 | dYdX v4 testing | Stakedym module target |
| Noble | strangelove-ventures/noble | v3.1.0 | USDC chain testing | Native USDC integration |

**Sources:** [.gitmodules1-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L44) [dockernet/dockerfiles/Dockerfile.osmo7](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L7-L7) [dockernet/dockerfiles/Dockerfile.juno9](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L9-L9)

### Osmosis Custom Fork

Stride maintains a custom Osmosis fork at `github.com/Stride-Labs/osmosis`:

**Purpose**: The `-no-fees` version allows testing without requiring fee tokens in test accounts.

**Sources:** [.gitmodules16-18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L16-L18) [dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34)

---

## Build Configuration

### Docker Build Dependencies

Each external chain has a dedicated Dockerfile that specifies build dependencies:

#### Osmosis Build Configuration

**Sources:** [dockernet/dockerfiles/Dockerfile.osmo1-34](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L1-L34)

#### Juno Build Configuration

**Sources:** [dockernet/dockerfiles/Dockerfile.juno1-31](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L1-L31)

#### Relayer Build Configuration

**Sources:** [dockernet/dockerfiles/Dockerfile.relayer1-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.relayer#L1-L26)

---

## CosmWasm Dependencies

### Library Architecture

**Key Points:**

- `wasmd` provides the x/wasm module for Cosmos SDK integration
- `wasmvm/v2` is the Go bindings for the Wasm VM
- `libwasmvm_muslc.a` is the statically-linked C library containing the actual VM
- Platform-specific binaries are downloaded during build based on architecture

**Sources:** [go.mod20-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L20-L21) [dockernet/dockerfiles/Dockerfile.osmo15-18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.osmo#L15-L18) [dockernet/dockerfiles/Dockerfile.juno13-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/dockerfiles/Dockerfile.juno#L13-L15)

---

## Dependency Usage in Upgrades

### Upgrade Handler Dependencies

Upgrade handlers demonstrate how external dependencies are integrated:

**Example from v28 Upgrade:**

The upgrade demonstrates dependency interactions:

- ICS v6 requires consumer ID initialization ([app/upgrades/v28/upgrades.go104-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L104-L118))
- Distribution module state corrections ([app/upgrades/v28/upgrades.go75-82](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L75-L82))
- Interchain query cleanup ([app/upgrades/v28/upgrades.go87-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L87-L89))

**Sources:** [app/upgrades/v28/upgrades.go48-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L48-L100) [app/upgrades.go370-382](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L370-L382)

---

## Testing Dependencies

### Interchain Security Test Integration

Stride's test suite integrates with ICS provider chain testing utilities:

**Key Integration Points:**

- Provider chain creates validators and assigns consumer keys
- Consumer genesis is populated with provider validator set
- IBC clients are created between provider and consumer
- Test coordinator manages multi-chain state

**Sources:** [app/apptesting/test\_helpers.go222-343](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/apptesting/test_helpers.go#L222-L343) [testutil/consumer.go1-37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go#L1-L37)

---

## Version Management

### Upgrade Path Dependencies

**Historical Dependency Evolution:**

- **v12**: Added Interchain Security consumer module ([app/upgrades/v12/upgrades.go47-61](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go#L47-L61))
- **v14**: Integrated custom Evmos vesting module ([app/upgrades/v14/upgrades.go23-24](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go#L23-L24))
- **v28**: Updated ICS to v6 with consumer ID parameter ([app/upgrades/v28/upgrades.go104-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L104-L118))

**Sources:** [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486) [app/upgrades/v12/upgrades.go22](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v12/upgrades.go#L22-L22) [app/upgrades/v14/upgrades.go1-35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v14/upgrades.go#L1-L35) [app/upgrades/v28/upgrades.go1-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v28/upgrades.go#L1-L209)

---

## Consumer Chain Genesis Configuration

### Minimal Consumer Genesis

For local testing and integration tests, Stride uses a minimal consumer genesis configuration:

This configuration allows Stride to start locally without requiring a running provider chain during development.

**Sources:** [testutil/consumer.go13-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/consumer.go#L13-L36) [app/test\_setup.go127-132](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/test_setup.go#L127-L132) [cmd/consumer.go127-145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/cmd/consumer.go#L127-L145)

---

## Summary

Stride's external dependencies span multiple categories:

1. **Core Infrastructure**: Cosmos SDK v0.50.14, CometBFT v0.38.21
2. **IBC Stack**: IBC-Go v8.7.0 with packet-forward, hooks, and rate-limiting middleware
3. **Security**: Interchain Security v6.4.1 for consumer chain security
4. **Smart Contracts**: CosmWasm wasmd v0.54.0 and wasmvm v2.2.4
5. **Custom Forks**: Evmos vesting and spf13/cast with additional validation
6. **Testing Chains**: 8 external chain implementations in Git submodules
7. **Test Framework**: BATS for integration testing

All dependencies are carefully versioned and tested through upgrade handlers that validate compatibility across chain upgrades.

**Sources:** [go.mod1-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/go.mod#L1-L250) [.gitmodules1-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitmodules#L1-L44) [app/app.go1-195](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/app.go#L1-L195) [app/upgrades.go1-486](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades.go#L1-L486)
