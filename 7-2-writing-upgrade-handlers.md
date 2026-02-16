# Writing Upgrade Handlers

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
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)

## Purpose and Scope

This document provides a practical guide for creating upgrade handlers in the Stride blockchain. An upgrade handler is a Go function that executes state migrations and initialization logic during a blockchain upgrade. This page covers the structure, common patterns, and step-by-step process for writing new upgrade handlers.

For information about the overall upgrade system architecture, see [Upgrade System](/7-1-upgrade-system). For testing upgrade handlers, see [Testing Upgrades](/7-3-testing-upgrades). For automated version management workflows, see [Version Management](/7-4-version-management).

---

## Upgrade Handler File Structure

Each upgrade is implemented as a package in the `app/upgrades/` directory. The package contains the upgrade logic, constants, and helper functions needed for the migration.

### Standard File Layout

**Sources:** [app/upgrades/v25/upgrades.go1-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L89) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157) [app/upgrades/v5/upgrades.go1-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L1-L112)

### Minimal Upgrade Handler Template

Every upgrade handler follows this basic structure:

The handler receives three parameters:

- `context`: The execution context
- `_ upgradetypes.Plan`: The upgrade plan (typically unused in the handler itself)
- `vm module.VersionMap`: Current module consensus versions

**Sources:** [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89) [app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51) [app/upgrades/v6/upgrades.go20-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v6/upgrades.go#L20-L39)

---

## Common Migration Patterns

Upgrade handlers typically perform one or more of the following migration types:

### Migration Type Summary

| Migration Type | Purpose | Example Version |
| --- | --- | --- |
| Host Zone Migration | Update host zone data structures | v24, v25 |
| Record Migration | Update deposit/unbonding records | v24, v5 |
| Parameter Updates | Modify module parameters | v5, v24, v25 |
| Validator Management | Add/update validators | v25 |
| Store Migrations | Change store schemas | v5 |
| Governance Execution | Execute passed proposals | v25 |
| Module Version Updates | Update consensus versions | All versions |

**Sources:** [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89) [app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51)

### Pattern 1: Migrating Host Zones

Host zones often require structural updates to accommodate new features. This pattern iterates through all host zones and updates their fields.

**Example from v24:** Setting redemptions enabled flag for all host zones.

**Sources:** [app/upgrades/v24/upgrades.go55-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L55-L62) [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89)

### Pattern 2: Updating Redemption Rate Bounds

This pattern recalculates safety bounds based on current redemption rates to maintain security thresholds.

**Example from v25:** Updating outer bounds with percentage adjustments.

**Sources:** [app/upgrades/v25/upgrades.go123-145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L123-L145) [app/upgrades/v24/upgrades.go135-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L135-L156)

### Pattern 3: Migrating Records

Records (deposit, unbonding, redemption) often require structural updates when new accounting fields are added.

**Example from v24:** Adding batched undelegation fields to epoch unbonding records.

The migration must handle different record statuses differently:

**Sources:** [app/upgrades/v24/upgrades.go122-132](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L122-L132) [app/upgrades/v24/upgrades.go94-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L94-L118)

### Pattern 4: Adding Validators

When onboarding a new host zone or updating validator sets, validators must be added with proper weights and initial state.

**Example from v25:** Adding Celestia validators during staketia migration.

Validator configurations are typically stored in a separate file like `validators.go` containing structs with address, name, and weight fields.

**Sources:** [app/upgrades/v25/upgrades.go92-110](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L92-L110) [app/upgrades/v25/validators.go1-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go#L1-L94)

### Pattern 5: Executing Governance Proposals

Sometimes upgrade handlers execute the logic of passed governance proposals that require state changes.

**Example from v25:** Executing Proposal #256 to transfer funds.

**Sources:** [app/upgrades/v25/upgrades.go116-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L116-L121)

### Pattern 6: Store Migrations

For breaking changes to protobuf definitions or store schemas, explicit store migrations are required.

**Example from v5:** Migrating multiple module stores after uint to sdkmath.Int changes.

Store migrations require:

1. A migration package (e.g., `x/claim/migrations/v2`)
2. Explicit version map updates to prevent `mm.RunMigrations` from re-running them
3. Careful handling of codec and store keys

**Sources:** [app/upgrades/v5/upgrades.go76-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L76-L108)

---

## Creating a New Upgrade Handler

### Step-by-Step Process

**Sources:** [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157)

### Step 1-3: File Structure Setup

Create the upgrade directory and define constants:

### Step 4-6: Implement Handler and Migrations

**Sources:** [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89) [app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51)

### Step 7-8: Handler Execution Order

The order of operations in the handler is important:

**Key principles:**

1. Custom migrations run first
2. Each migration should have error handling
3. `mm.RunMigrations()` always runs last
4. Return the updated version map

**Sources:** [app/upgrades/v25/upgrades.go58-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L58-L87) [app/upgrades/v24/upgrades.go38-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L38-L50)

### Step 9: Write Test Suite

Create a test suite that verifies the upgrade behavior:

**Test patterns:**

1. Use `SetupTest()` to initialize the test app
2. Create a `TestUpgrade()` function that runs the full upgrade
3. Use setup functions that return verification callbacks
4. Test individual migration functions separately
5. Use `s.ConfirmUpgradeSucceeded()` to run the upgrade

**Sources:** [app/upgrades/v25/upgrades\_test.go1-231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L1-L231) [app/upgrades/v24/upgrades\_test.go1-314](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L1-L314)

### Step 10: Register in app/upgrades.go

The upgrade handler must be registered in `app/upgrades.go`:

**Sources:** Referenced in system diagrams, actual file not provided but pattern evident from upgrade handler signatures

### Step 11: Version Management

After creating the upgrade handler, update import paths using the automated workflow:

1. Run the version update GitHub Action with old and new version numbers
2. This executes [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh) which:
   - Updates package names in all Go and proto files
   - Regenerates protobuf files
   - Creates a PR with the changes

**Sources:** [scripts/version.sh1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L64) [.github/workflows/version.yml1-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L91)

---

## Keeper Parameter Patterns

When adding keeper parameters to `CreateUpgradeHandler`, follow these guidelines:

### Required Keepers by Migration Type

| Migration Type | Required Keepers | Example |
| --- | --- | --- |
| Host Zone Updates | `stakeibckeeper.Keeper` | v24, v25 |
| Record Migrations | `recordskeeper.Keeper` | v24, v5 |
| Fund Transfers | `bankkeeper.Keeper` | v25 |
| Store Schema Changes | Store keys, codec | v5 |
| Validator Additions | `stakeibckeeper.Keeper` | v25 |
| Claim Resets | `claimkeeper.Keeper` | v6 |

**Sources:** [app/upgrades/v25/upgrades.go50-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L50-L57) [app/upgrades/v24/upgrades.go31-37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L31-L37) [app/upgrades/v5/upgrades.go44-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L44-L54)

---

## Error Handling Best Practices

### Migration Error Handling Pattern

**Error handling rules:**

1. Critical migrations should return errors that halt the upgrade
2. Use `errorsmod.Wrapf` to add context to errors
3. Non-critical operations can log errors and continue
4. Never panic in upgrade handlers
5. Always check for not-found cases when reading state

**Sources:** [app/upgrades/v25/upgrades.go63-65](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L63-L65) [app/upgrades/v25/upgrades.go173-177](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L173-L177)

---

## Module Version Management

### Understanding mm.RunMigrations()

The `mm.RunMigrations()` call at the end of every upgrade handler triggers module-specific migrations:

### Manual Version Map Updates

When performing store migrations outside of the module's registered migrator (as in v5), you must manually update the version map:

**Sources:** [app/upgrades/v5/upgrades.go76-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L76-L108)

---

## Changelog Integration

After completing the upgrade handler, the changelog must be updated to document the changes. This is automated via GitHub Actions:

1. The changelog workflow ([.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)) is triggered
2. It executes [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh) which:
   - Extracts commits between the old and new version
   - Separates on-chain vs off-chain changes based on file modifications
   - Generates formatted changelog entries
   - Inserts them into [CHANGELOG.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md)

The script determines on-chain changes by checking if commits modified files matching:

- Pattern: `^x/.*\.go$|^app/.*\.go$`
- Excluding: `.*_test\.go$`

**Sources:** [scripts/changelog.sh1-120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L1-L120) [.github/workflows/changelog.yml1-101](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L1-L101) [CHANGELOG.md1-120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L120)

---

## Testing Checklist

Before submitting an upgrade handler, verify:

- Upgrade handler registered in `app/upgrades.go`
- All migration functions have unit tests
- Integration test with `TestUpgrade()` passes
- State-export testing completed (see [Testing Upgrades](/7-3-testing-upgrades))
- Error cases handled appropriately
- Logging statements added for observability
- Version map properly updated if doing manual store migrations
- Keeper dependencies correctly declared
- Constants documented with comments
- Helper files (like `validators.go`) included if needed

**Sources:** [app/upgrades/v25/upgrades\_test.go47-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L47-L64) [app/upgrades/v24/upgrades\_test.go34-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L34-L91)

---

## Common Pitfalls

### Pitfall 1: Incorrect Migration Order

**Problem:** Running `mm.RunMigrations()` before custom migrations can cause issues if module migrations depend on custom state changes.

**Solution:** Always run custom migrations first, then `mm.RunMigrations()` last.

### Pitfall 2: Not Updating Version Map

**Problem:** Manually running store migrations without updating the version map causes `mm.RunMigrations()` to attempt re-running them.

**Solution:** Update `vm[moduleName]` after manual store migrations.

**Sources:** [app/upgrades/v5/upgrades.go104-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L104-L107)

### Pitfall 3: Missing Not-Found Checks

**Problem:** Attempting to migrate state that doesn't exist causes panics.

**Solution:** Always check if records/entities exist before migrating:

**Sources:** [app/upgrades/v25/upgrades.go173-177](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L173-L177)

### Pitfall 4: Forgetting to Test All Record Statuses

**Problem:** Record migrations that don't handle all possible status enums fail on edge cases.

**Solution:** Use switch statements or if-else chains covering all statuses, as shown in the v24 epoch unbonding record migration.

**Sources:** [app/upgrades/v24/upgrades.go94-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L94-L118)
