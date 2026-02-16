# Redemption Rates and Safety Bounds

Relevant source files

- [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
- [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml)
- [CHANGELOG.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md)
- [app/upgrades/v24/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go)
- [app/upgrades/v24/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go)
- [app/upgrades/v25/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go)
- [app/upgrades/v25/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go)
- [app/upgrades/v25/validators.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go)
- [app/upgrades/v5/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go)
- [app/upgrades/v6/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v6/upgrades.go)
- [dockernet/upgrades/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md)
- [dockernet/upgrades/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh)
- [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh)
- [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)
- [testutil/localstride/localnet/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/scripts/start.sh)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This document explains how redemption rates work in Stride's liquid staking system and the safety mechanisms that protect users through configurable bounds. The redemption rate is the exchange rate between stTokens (liquid staked tokens) and their underlying native tokens, and it increases over time as staking rewards accrue. Safety bounds prevent catastrophic losses from validator slashing events or system errors by halting operations when the redemption rate moves outside acceptable ranges.

For information about the complete liquid staking workflow, see [Liquid Staking Overview](/3-1-liquid-staking-overview). For details on host zone configuration, see [Host Zones](/3-2-host-zones).

---

## Redemption Rate Definition

The **redemption rate** determines how many native tokens a user receives when redeeming their stTokens. It is calculated as:

```
RedemptionRate = TotalNativeTokens / TotalStTokenSupply
```

The redemption rate starts at 1.0 when a host zone is first registered and increases over time as staking rewards are compounded. For example:

- At genesis: 1 stATOM = 1 ATOM (rate = 1.0)
- After rewards: 1 stATOM = 1.05 ATOM (rate = 1.05)
- After more rewards: 1 stATOM = 1.10 ATOM (rate = 1.10)

This increasing rate represents the value accrual from staking rewards earned on the host chain.

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [CHANGELOG.md22-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L22-L36)

---

## Safety Bounds Architecture

Stride implements a **two-tier safety bounds system** to protect against redemption rate manipulation or unexpected slashing:

**Outer bounds** provide a wide safety net to catch catastrophic events (e.g., massive slashing). **Inner bounds** provide tighter protection for high-value operations and can be set per host zone for additional safety.

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [app/upgrades/v25/upgrades.go22-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L22-L36)

---

## Outer Bounds: Wide Safety Net

### Purpose

Outer bounds protect against extreme redemption rate changes that would indicate a severe issue such as:

- Large-scale validator slashing (30%+ of stake)
- ICA account compromise
- Oracle manipulation
- State corruption

### Calculation

Outer bounds are calculated as a percentage offset from the current redemption rate:

| Bound Type | Formula | Default Adjustment | Example (RR=1.0) |
| --- | --- | --- | --- |
| **Min Outer** | `RR × (1 - MinAdjustment)` | 5% | 0.95 |
| **Max Outer** | `RR × (1 + MaxAdjustment)` | 10% | 1.10 |

**Special case for Osmosis:** Due to more volatile real yield, Osmosis receives an additional 2% buffer on the max outer bound (12% total instead of 10%).

### Storage

Outer bounds are stored on the `HostZone` struct:

- `MinRedemptionRate`: Lower outer bound (type: `sdkmath.LegacyDec`)
- `MaxRedemptionRate`: Upper outer bound (type: `sdkmath.LegacyDec`)

These values can be set during host zone registration or updated via governance proposals and upgrade handlers.

**Sources:** [app/upgrades/v25/upgrades.go123-145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L123-L145) [app/upgrades/v25/upgrades\_test.go141-185](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L141-L185) [x/stakeibc/types/params.go24-25](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L24-L25)

---

## Inner Bounds: Tight Protection

### Purpose

Inner bounds provide additional protection for host zones where tighter monitoring is desired. Currently, inner bounds are primarily used for Celestia to catch smaller anomalies early:

- Minor validator slashing events
- ICA callback errors
- Precision errors in calculations

Inner bounds are **optional** and can be left unset for most host zones. When set, they provide an extra layer of validation that must pass before the outer bounds are checked.

### Calculation

Inner bounds use a much tighter tolerance:

| Bound Type | Formula | Celestia Adjustment | Example (RR=1.2) |
| --- | --- | --- | --- |
| **Min Inner** | `RR × (1 - InnerAdjustment)` | 0.1% | 1.1988 |
| **Max Inner** | `RR × (1 + InnerAdjustment)` | 0.1% | 1.2012 |

### Storage

Inner bounds are stored on the `HostZone` struct:

- `MinInnerRedemptionRate`: Lower inner bound (type: `sdkmath.LegacyDec`)
- `MaxInnerRedemptionRate`: Upper inner bound (type: `sdkmath.LegacyDec`)

These fields may be nil if inner bounds are not configured for a host zone.

**Sources:** [app/upgrades/v25/upgrades.go147-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L147-L166) [app/upgrades/v25/upgrades\_test.go187-210](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L187-L210) [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167)

---

## Bound Retrieval and Validation

### Keeper Functions

The `Keeper` provides two key functions to retrieve bounds:

#### GetOuterSafetyBounds

Located at [x/stakeibc/keeper/keeper.go136-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L153)

Returns the outer bounds by:

1. Fetching default thresholds from module parameters
2. Converting parameter integers to decimals (divide by 100)
3. Checking if host zone has custom bounds set
4. Returning host zone bounds if set, otherwise defaults

#### GetInnerSafetyBounds

Located at [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167)

Returns the inner bounds by:

1. First calling `GetOuterSafetyBounds` as fallback
2. Checking if host zone has inner bounds configured
3. Returning inner bounds if set and within outer bounds
4. Otherwise returning outer bounds

### Validation Logic

The validation ensures inner bounds are always within outer bounds:

```
MinOuterBound ≤ MinInnerBound ≤ RedemptionRate ≤ MaxInnerBound ≤ MaxOuterBound
```

If this constraint is violated, the error `ErrInvalidBounds` is returned.

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [x/stakeibc/types/errors.go58](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L58-L58)

---

## Parameters and Configuration

### Module Parameters

Default redemption rate thresholds are stored as module parameters:

| Parameter | Key | Default Value | Meaning |
| --- | --- | --- | --- |
| `DefaultMinRedemptionRateThreshold` | `KeyDefaultMinRedemptionRateThreshold` | 90 | 0.90 (90%) minimum |
| `DefaultMaxRedemptionRateThreshold` | `KeyDefaultMaxRedemptionRateThreshold` | 150 | 1.50 (150%) maximum |

These parameters are stored as `uint64` values that must be divided by 100 to get the decimal rate. The parameters have validation constraints:

- Min threshold must be ≥ 75 (0.75)
- Max threshold must be ≤ 1000 (10.0)

### Host Zone Overrides

Each host zone can override the default bounds with custom values:

| Field | Type | Purpose |
| --- | --- | --- |
| `MinRedemptionRate` | `sdkmath.LegacyDec` | Custom minimum outer bound |
| `MaxRedemptionRate` | `sdkmath.LegacyDec` | Custom maximum outer bound |
| `MinInnerRedemptionRate` | `sdkmath.LegacyDec` | Custom minimum inner bound (optional) |
| `MaxInnerRedemptionRate` | `sdkmath.LegacyDec` | Custom maximum inner bound (optional) |

These fields are typically set during upgrade handlers or governance proposals to adjust bounds based on the specific risk profile of each host chain.

**Sources:** [x/stakeibc/types/params.go10-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L10-L50) [x/stakeibc/types/params.pb.go41-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go#L41-L43)

---

## Bound Updates via Upgrades

### Upgrade Handler Pattern

Redemption rate bounds are commonly updated during chain upgrades to adapt to changing conditions. The typical pattern is:

### Example: V25 Upgrade

The v25 upgrade updated bounds to provide "~3 months of slack" on outer bounds:

1. **Outer bounds update** ([app/upgrades/v25/upgrades.go123-145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L123-L145)):

   - For each host zone, calculate: `outerMin = RR × (1 - 0.05)` and `outerMax = RR × (1 + adjustment)`
   - Osmosis gets extra 2% buffer: `adjustment = 0.10 + 0.02 = 0.12`
   - Store updated bounds on host zone
2. **Celestia inner bounds** ([app/upgrades/v25/upgrades.go147-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L147-L166)):

   - Calculate tight inner bounds: `innerMin = RR × (1 - 0.001)` and `innerMax = RR × (1 + 0.001)`
   - Store inner bounds for additional safety

### Historical Changes

The changelog shows multiple bound adjustments:

- **v25**: Updated outer bounds with 5%/10% adjustments, added Celestia inner bounds
- **v24**: Similar outer bound updates with 5%/10% adjustments
- Earlier versions used different formulas

These adjustments reflect the protocol's evolving understanding of acceptable risk tolerances.

**Sources:** [app/upgrades/v25/upgrades.go22-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L22-L166) [app/upgrades/v24/upgrades.go17-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L17-L156) [CHANGELOG.md45-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L45-L99)

---

## Error Handling and Halting

### Bound Violation Detection

When a redemption rate falls outside safety bounds, the system raises an error:

This error is returned when:

1. Liquid staking operations check the rate before minting stTokens
2. Redemption operations check the rate before burning stTokens
3. The `UpdateRedemptionRates` epoch operation validates the new calculated rate

### Halting Behavior

When bounds are violated, the host zone may be halted depending on the severity:

When a host zone is halted (`Halted = true`), all liquid staking and redemption operations for that zone are blocked until the issue is resolved and the zone is manually un-halted through governance.

**Sources:** [x/stakeibc/types/errors.go35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L35-L35) [x/stakeibc/keeper/host\_zone.go44-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L44-L54)

---

## Integration with Liquid Staking

### Liquid Stake Flow

When a user liquid stakes, the redemption rate determines how many stTokens they receive:

```
stTokensToMint = nativeTokensDeposited / currentRedemptionRate
```

Before minting, the system validates:

1. Host zone is not halted
2. Redemption rate is within inner bounds (if set)
3. Redemption rate is within outer bounds

If any check fails, the liquid stake is rejected with `ErrRedemptionRateOutsideSafetyBounds`.

### Redemption Flow

When a user redeems stTokens, the redemption rate determines how many native tokens they will receive:

```
nativeTokensToReceive = stTokensToBurn × currentRedemptionRate
```

The same validation checks apply before processing the redemption.

### Rate Update Flow

The redemption rate is periodically updated during the `STRIDE_EPOCH` via the `UpdateRedemptionRates` operation. This operation:

1. Queries current delegations and balances on the host chain
2. Calculates new redemption rate
3. Validates new rate against inner and outer bounds
4. Updates the rate if valid, otherwise halts the host zone

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [CHANGELOG.md22-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L22-L36)

---

## Summary: Key Concepts

| Concept | Description |
| --- | --- |
| **Redemption Rate** | Exchange rate between stTokens and native tokens; increases over time with rewards |
| **Outer Bounds** | Wide safety net (typically ±5-10%) to catch catastrophic events |
| **Inner Bounds** | Tight protection (typically ±0.1%) for additional safety on specific host zones |
| **Default Thresholds** | Module parameters: min 0.90 (90%), max 1.50 (150%) |
| **Host Zone Overrides** | Custom bounds per host zone stored in `MinRedemptionRate`, `MaxRedemptionRate`, etc. |
| **Bound Validation** | `GetOuterSafetyBounds()` and `GetInnerSafetyBounds()` functions retrieve applicable bounds |
| **Error on Violation** | `ErrRedemptionRateOutsideSafetyBounds` raised when rate exceeds bounds |
| **Halting** | Host zone operations blocked when outer bounds violated; requires governance to resume |
| **Upgrade Updates** | Bounds adjusted during chain upgrades to adapt to protocol maturity |

**Sources:** [x/stakeibc/keeper/keeper.go136-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L167) [x/stakeibc/types/params.go24-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L24-L50) [x/stakeibc/types/errors.go35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L35-L35) [app/upgrades/v25/upgrades.go22-166](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L22-L166)
