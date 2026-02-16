# CI/CD Pipeline

Relevant source files

- [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
- [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml)
- [.gitignore](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.gitignore)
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

This document describes the continuous integration and continuous deployment (CI/CD) infrastructure for the Stride blockchain. It covers automated version management, changelog generation, and upgrade testing workflows that ensure safe and reliable releases. For information about building and testing locally, see [Build System](/6-1-build-system) and [Testing Infrastructure](/6-2-testing-infrastructure). For details on blockchain upgrades, see [Upgrade System](/7-1-upgrade-system).

## Overview

The CI/CD pipeline consists of three primary automated workflows:

1. **Version Management** - Automatically updates import paths when version numbers change
2. **Changelog Generation** - Generates structured changelogs from git commit history
3. **Integration Testing** - Validates upgrades in multi-chain dockernet environments

All workflows are orchestrated through GitHub Actions and can be manually triggered via `workflow_dispatch` events.

## Version Management Workflow

### Workflow Architecture

**Diagram: Version Management Workflow Execution Flow**

Sources: [.github/workflows/version.yml1-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L91) [scripts/version.sh1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L64)

### Version Update Script

The `version.sh` script performs systematic updates across the codebase:

| Operation | Files Affected | Purpose |
| --- | --- | --- |
| Import Path Update | `app/**/*.go`, `cmd/**/*.go`, `x/**/*.go`, `proto/**/*.proto` | Replace old version in package imports |
| Module Definition | `go.mod` | Update module declaration |
| Proto Generation | `scripts/protocgen.sh` | Update proto generator script |
| Protobuf Rebuild | All generated proto files | Regenerate with new import paths |

The script validates input versions using regex pattern `v[0-9]{1,2}$` and must be run from the project root directory.

**Key Implementation Details:**

```
PACKAGE_PREFIX="github.com/Stride-Labs/stride"
VERSION_REGEX='v[0-9]{1,2}$'

# Updates each file matching pattern
for file in $(find $parent_directory -type f \( -name "*.go" -o -name "*.proto" \)); do
    sed -i.bak "s|$PACKAGE_PREFIX/$OLD_VERSION|$PACKAGE_PREFIX/$NEW_VERSION|g" $file
done
```

Sources: [scripts/version.sh1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L64)

### GitHub Actions Integration

The workflow authenticates using `GH_ACTIONS_PAT` secret token and performs the following:

1. Sets up Git configuration with `stride-dev` identity
2. Creates feature branch with naming convention `actions/update-stride-version-{NEW_VERSION}`
3. Executes version update script with environment variables
4. Pushes changes to remote repository
5. Creates pull request via GitHub REST API with standardized title and description

If the push operation fails, the workflow provides detailed troubleshooting instructions for token renewal in the `dev-stride` GitHub account.

Sources: [.github/workflows/version.yml1-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L91)

## Changelog Generation Workflow

### Commit Classification System

**Diagram: Changelog Generation Commit Classification Logic**

Sources: [scripts/changelog.sh1-120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L1-L120)

### On-Chain vs Off-Chain Detection

The changelog script distinguishes between changes that affect on-chain behavior and those that don't:

**On-Chain Changes:**

- Files matching `^x/.*\.go$` or `^app/.*\.go$`
- Excluding test files matching `.*_test\.go$`
- These changes require governance proposals and network coordination

**Off-Chain Changes:**

- Documentation updates
- Test modifications
- Build system changes
- Development tooling improvements

Sources: [scripts/changelog.sh30-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L30-L62)

### Changelog Format

The generated changelog follows Keep a Changelog format with semantic versioning:

The script automatically:

- Extracts PR numbers from commit messages
- Converts PR references to hyperlinks
- Maintains sequential numbering within each section
- Inserts new version at designated marker: `<!-- GH ACTIONS TEMPLATE - INSERT NEW VERSION HERE -->`

Sources: [CHANGELOG.md1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L45) [scripts/changelog.sh96-114](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L96-L114)

### Workflow Execution

| Step | Action | Files Modified |
| --- | --- | --- |
| 1. Checkout | Fetch main branch with full history | N/A |
| 2. Create Branch | Create `actions/changelog-version-{MAJOR_VERSION}` | N/A |
| 3. Fetch Main | Update main reference | N/A |
| 4. Generate | Execute `changelog.sh` | `CHANGELOG.md` |
| 5. Commit | Stage and commit changes | N/A |
| 6. Push | Push to remote | N/A |
| 7. Create PR | Submit via GitHub API | N/A |

Sources: [.github/workflows/changelog.yml1-101](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L1-L101)

## Upgrade Testing Infrastructure

### Cosmovisor Integration

The upgrade testing system uses Cosmovisor for automatic binary swapping during upgrades:

**Diagram: Cosmovisor Upgrade Testing Binary Management**

Sources: [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

### Upgrade Proposal Submission

The `submit_upgrade.sh` script automates the governance proposal process for testing:

| Action | Command | Timing |
| --- | --- | --- |
| Submit Proposal | `tx gov submit-legacy-proposal software-upgrade` | Immediate |
| Deposit | `tx gov deposit $PROPOSAL_ID 10000001ustrd` | +5 seconds |
| Vote (val1) | `tx gov vote $PROPOSAL_ID yes` | +10 seconds |
| Vote (val2) | `tx gov vote $PROPOSAL_ID yes` | +10 seconds |
| Vote (val3) | `tx gov vote $PROPOSAL_ID yes` | +10 seconds |
| Poll Status | `query gov proposal $PROPOSAL_ID` | Until PASSED/REJECTED |

Default upgrade height: `UPGRADE_HEIGHT=150`

Sources: [dockernet/upgrades/submit\_upgrade.sh1-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh#L1-L55)

### Upgrade Testing Workflow

**Diagram: End-to-End Upgrade Testing Sequence**

Sources: [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57) [dockernet/upgrades/submit\_upgrade.sh1-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh#L1-L55)

## Upgrade Handler Testing

### Test Structure Pattern

Upgrade handlers include comprehensive test suites that validate migrations:

**Diagram: Upgrade Handler Test Pattern (v25 Example)**

Sources: [app/upgrades/v25/upgrades\_test.go1-231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L1-L231)

### Migration Testing Strategy

Each upgrade handler test follows this pattern:

1. **Setup Phase** - Create pre-upgrade state that matches production
2. **Return Callbacks** - Each setup function returns validation callback
3. **Execute Upgrade** - Run upgrade handler via `ConfirmUpgradeSucceeded()`
4. **Validate Phase** - Execute all callbacks to verify post-upgrade state

Example test cases from v25 upgrade:

| Test Case | Pre-Upgrade State | Post-Upgrade Validation |
| --- | --- | --- |
| Staketia Migration | Legacy staketia host zone | Stakeibc host zone created with validators |
| Prop 256 Execution | Community pool funded | Transfer to Bnocs custodian completed |
| Redemption Rate Bounds | Host zones with current rates | Outer bounds updated based on formula |
| Celestia Inner Bounds | Celestia host zone at 1.2 RR | Inner bounds tightened to ±0.1% |
| LSM Record Reset | Failed detokenization record | Status reset, amount decremented by 1 |

Sources: [app/upgrades/v25/upgrades\_test.go47-230](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L47-L230)

### Upgrade Handler Implementation

Upgrade handlers are registered in `app/upgrades.go` and follow standardized structure:

```
CreateUpgradeHandler(
    mm *module.Manager,
    configurator module.Configurator,
    ...keepers
) upgradetypes.UpgradeHandler {
    return func(context, plan, vm) (module.VersionMap, error) {
        ctx := sdk.UnwrapSDKContext(context)

        // 1. State Migrations
        MigrateHostZones(ctx, keeper)
        MigrateRecords(ctx, keeper)

        // 2. Parameter Updates
        UpdateRedemptionRateBounds(ctx, keeper)

        // 3. Special Operations
        ExecuteProp256(ctx, keeper)

        // 4. Module Migrations
        return mm.RunMigrations(ctx, configurator, vm)
    }
}
```

Common migration operations:

- `MigrateHostZones` - Update host zone data structures
- `MigrateDepositRecords` - Update deposit record fields
- `MigrateEpochUnbondingRecords` - Update unbonding records
- `UpdateRedemptionRateBounds` - Adjust safety bounds
- `AddValidators` - Register new validator set
- `ExecuteProp{N}` - Execute community pool transfers

Sources: [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157)

## Integration Test Automation

### Multi-Stage Upgrade Testing

The dockernet environment supports automated integration testing across upgrades:

```
# Stage 1: Start network with old binary and run initial tests
make UPGRADE_OLD_VERSION=v8.0.0 UPGRADE_NAME=v10 upgrade-integration-tests-part-1

# Stage 2: Wait for upgrade at block 500

# Stage 3: Run post-upgrade tests
make UPGRADE_NAME=v10 finish-upgrade-integration-tests
```

This workflow enables:

- **Pre-upgrade validation** - Tests run against old binary
- **Upgrade execution** - Governance proposal submitted, upgrade occurs
- **Post-upgrade validation** - Tests run against new binary
- **Continuity verification** - Ensure existing functionality preserved

Sources: [dockernet/upgrades/README.md33-56](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L33-L56)

## Security and Access Control

### GitHub Token Management

CI/CD workflows use `GH_ACTIONS_PAT` (Personal Access Token) for authenticated operations:

**Token Location:**

- Account: `dev-stride` GitHub user
- Path: Profile → Settings → Developer Settings → Personal Access Tokens → Tokens (classic) → "GH Actions"

**Required Permissions:**

- Repository write access
- Pull request creation
- Workflow dispatch

**Token Renewal Process:**

1. Login to `dev-stride` account
2. Navigate to token management
3. Select "Regenerate Token"
4. Update `GH_ACTIONS_PAT` secret in repository Settings → Secrets and variables → Actions

Both version and changelog workflows include failure handlers that print detailed token renewal instructions.

Sources: [.github/workflows/version.yml46-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L46-L71) [.github/workflows/changelog.yml54-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L54-L81)

## Best Practices

### Version Update Checklist

When triggering version workflow:

1. Ensure all PRs for the release are merged to main
2. Input version must follow format `v{major}` (e.g., `v9`, not `v9.0.0`)
3. Review generated PR for completeness
4. Verify proto regeneration succeeded
5. Run `make test` locally before merging

### Changelog Generation Checklist

When triggering changelog workflow:

1. Use full semantic version (e.g., `v9.0.0`, not `v9`)
2. Review on-chain vs off-chain categorization
3. Verify all PR links are valid
4. Check for any commits missing PR numbers
5. Update release notes if needed

### Upgrade Testing Checklist

Before mainnet upgrade:

1. Compile old binary from tagged release
2. Test upgrade in dockernet environment
3. Run state-export tests against mainnet state (see [State-Export Testing](/6-4-state-export-testing))
4. Validate all migration functions
5. Compare before/after state snapshots
6. Document breaking changes in changelog

Sources: [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57) [CHANGELOG.md1-45](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L45)
