# Version Management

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

## Purpose and Scope

This document describes Stride's version management system, which handles version numbering, import path updates, changelog generation, and automation workflows. Version management ensures that each release is properly tracked, documented, and follows consistent conventions across the codebase.

For information about the blockchain upgrade process that executes after version management is complete, see [Upgrade System](/7-1-upgrade-system). For testing upgrades locally, see [Testing Upgrades](/7-3-testing-upgrades).

---

## Version Numbering Scheme

Stride uses a two-tiered versioning approach:

| Version Type | Format | Example | Usage |
| --- | --- | --- | --- |
| **Major Version** | `v{major}` | `v31` | Go module import paths |
| **Release Version** | `v{major}.{minor}.{patch}` | `v31.0.0` | Git tags, changelogs, upgrade names |

The major version number is embedded in all Go import paths throughout the codebase (e.g., `github.com/Stride-Labs/stride/v31`). This follows Go module versioning conventions for major versions v2+.

**Version Constraints:**

- Major version: 1-2 digits
- Minor version: 1 digit
- Patch version: 1 digit

**Sources:** [scripts/version.sh5](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L5) [scripts/changelog.sh5](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L5-L5)

---

## Version Update Process

**Diagram: Automated Version Update Workflow**

**Sources:** [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)

---

## Import Path Update Script

The `version.sh` script performs the following operations:

### 1. Validation

The script validates input parameters to ensure they match the expected format:

[scripts/version.sh5-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L27)

### 2. Package Name Updates

The script iterates through specific directories and updates all Go and protobuf files:

**Updated Files:**

- All `.go` files in: `app/`, `cmd/`, `proto/`, `testutil/`, `third_party/`, `utils/`, `x/`
- All `.proto` files in the same directories
- `go.mod`
- `scripts/protocgen.sh`

[scripts/version.sh34-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L34-L50)

### 3. Protobuf Regeneration

After updating import paths, the script regenerates all protobuf files to ensure consistency:

[scripts/version.sh57-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L57-L62)

**Sources:** [scripts/version.sh1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L64)

---

## Changelog Generation

The changelog system automatically categorizes changes as **on-chain** or **off-chain** based on the files modified in each commit.

**Diagram: Changelog Generation Flow**

**Sources:** [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)

---

## On-Chain vs Off-Chain Classification

The changelog script uses file pattern matching to determine if a commit affects on-chain behavior:

### On-Chain Criteria

A commit is classified as **on-chain** if it modifies any Go files matching these patterns:

**On-Chain File Patterns:**

- `x/**/*.go` (excluding test files)
- `app/**/*.go` (excluding test files)

**Off-Chain File Patterns:**

- Test files (`*_test.go`)
- Scripts in `scripts/`, `dockernet/`
- Documentation files
- CI/CD configuration files
- Integration test files

[scripts/changelog.sh30-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L30-L62)

### Changelog Format

Each commit is formatted with its PR link:

The script extracts PR numbers from commit titles and converts them to hyperlinks automatically.

[scripts/changelog.sh78-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L78-L109)

**Sources:** [scripts/changelog.sh44-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L44-L109) [CHANGELOG.md1-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L43)

---

## GitHub Actions Automation

### Version Update Workflow

The version workflow automates the import path update process:

**Diagram: Version Update GitHub Actions Workflow**

**Workflow Configuration:**

- **Name:** Version
- **Trigger:** Manual (`workflow_dispatch`)
- **Inputs:** `old_version` (e.g., v8), `new_version` (e.g., v9)
- **Branch Name:** `actions/update-stride-version-${new_version}`
- **PR Title:** `"${NEW_VERSION} Import Paths"`

[.github/workflows/version.yml1-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L1-L91)

### Changelog Update Workflow

The changelog workflow automates changelog generation:

**Workflow Configuration:**

- **Name:** Changelog
- **Trigger:** Manual (`workflow_dispatch`)
- **Inputs:** `old_version` (e.g., v30.0.0), `new_version` (e.g., v31.0.0)
- **Branch Name:** `actions/changelog-version-${new_major_version}`
- **PR Title:** `"${NEW_MAJOR_VERSION} Changelog"`

[.github/workflows/changelog.yml1-101](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L1-L101)

### Authentication Token

Both workflows require a Personal Access Token (`GH_ACTIONS_PAT`) with repository write permissions. If the push fails, the workflow provides detailed instructions for token regeneration:

[.github/workflows/version.yml52-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L52-L71) [.github/workflows/changelog.yml62-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L62-L81)

**Sources:** [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)

---

## Integration with Upgrade System

Version management is the first step in the release process, followed by upgrade handler creation:

**Diagram: Version Management in Release Cycle**

**Sources:** [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml) [app/upgrades/v25/upgrades.go1-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L89)

---

## Upgrade Name Conventions

Upgrade names follow a specific pattern based on the version number:

| Release Version | Major Version | Upgrade Name |
| --- | --- | --- |
| v31.0.0 | v31 | `"v31"` |
| v25.1.0 | v25 | `"v25"` |
| v24.0.0 | v24 | `"v24"` |

The upgrade name is defined in each upgrade handler file:

[app/upgrades/v25/upgrades.go23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L23-L23) [app/upgrades/v24/upgrades.go18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L18-L18)

**Patch releases** (e.g., v26.0.1, v26.0.2) typically do not require on-chain upgrades and are handled through binary updates without governance proposals.

**Sources:** [app/upgrades/v25/upgrades.go23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L23-L23) [app/upgrades/v24/upgrades.go18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L18-L18) [CHANGELOG.md106-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L106-L118)

---

## Changelog Insertion Mechanism

The changelog script uses a template marker to insert new version entries:

The script builds a temporary changelog file and inserts it after this marker:

This ensures new versions are always added at the top of the changelog, maintaining reverse chronological order.

[scripts/changelog.sh42-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L42-L113) [CHANGELOG.md43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L43-L43)

**Sources:** [scripts/changelog.sh42-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L42-L113) [CHANGELOG.md43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L43-L43)

---

## Version Validation

Both scripts include validation to prevent errors:

### Version Format Validation

[scripts/version.sh5-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L27) [scripts/changelog.sh5-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L5-L26)

### Working Directory Check

The version script ensures it's run from the project root:

[scripts/version.sh29-32](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L29-L32)

**Sources:** [scripts/version.sh5-32](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L32) [scripts/changelog.sh5-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L5-L26)

---

## Temporary Files

The changelog script uses temporary files during generation:

| File | Purpose |
| --- | --- |
| `TEMP_COMMITS.txt` | List of all commits between versions |
| `TEMP_ON_CHAIN_CHANGELOG.md` | Numbered list of on-chain changes |
| `TEMP_OFF_CHAIN_CHANGELOG.md` | Numbered list of off-chain changes |
| `TEMP_MAIN_CHANGELOG.md` | Combined changelog section for insertion |

All temporary files are deleted after successful changelog generation:

[scripts/changelog.sh36-119](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L36-L119)

**Sources:** [scripts/changelog.sh36-119](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L36-L119)

---

## Historical Version Examples

The changelog file contains the complete version history:

| Version | Date | Notable Changes |
| --- | --- | --- |
| v31.0.0 | 2025-12-17 | Celestia unbonding period update |
| v30.0.0 | 2025-11-18 | New validator to PSS set |
| v29.0.0 | 2025-10-08 | ICS Migration, deprecation feature, burn tx |
| v28.0.0 | 2025-08-02 | SDK v0.50 upgrade |
| v27.0.0 | 2025-06-05 | LSM liquid stake migration |
| v26.0.0 | 2025-02-28 | Buyback and Burn |
| v25.1.0 | 2025-02-03 | stTIA Migration |

Patch releases (e.g., v26.0.1, v26.0.2, v26.0.3) contain bug fixes and off-chain improvements that don't require governance proposals.

[CHANGELOG.md45-163](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L45-L163)

**Sources:** [CHANGELOG.md45-163](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L45-L163)

---

## Manual Version Update Steps

If running the scripts manually (outside GitHub Actions):

### 1. Set Environment Variables

### 2. Run Version Script

This creates two commits:

- `"updated package from v30 -> v31"`
- `"generated protos"`

### 3. Set Changelog Variables

### 4. Run Changelog Script

### 5. Review and Commit

**Sources:** [scripts/version.sh8-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L8-L15) [scripts/changelog.sh8-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L8-L15)

---

## Protobuf Generation Integration

The version update process includes protobuf regeneration to ensure all generated Go code uses the new import paths:

This Make target executes `scripts/protocgen.sh`, which:

1. Generates Go code from `.proto` files
2. Updates import statements in generated files
3. Ensures consistency with the new version

The `protocgen.sh` script is also updated by the version script to reference the new import path.

[scripts/version.sh49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L49-L49) [scripts/version.sh57-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L57-L62)

**Sources:** [scripts/version.sh49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L49-L49) [scripts/version.sh57-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L57-L62)

---

## Best Practices

### Version Update Workflow

1. **Always update import paths before writing upgrade handlers** - This ensures upgrade code uses the correct import paths from the start
2. **Review generated files** - Check that protobuf generation completed successfully
3. **Test locally** - Verify the codebase compiles after version updates: `make build`
4. **Update in sequence** - Complete version update PR before changelog PR

### Changelog Generation

1. **Wait for all PRs to merge** - Run changelog generation after all feature work is complete
2. **Review categorization** - Verify on-chain/off-chain classification is correct
3. **Check PR links** - Ensure all PR numbers are properly extracted and linked
4. **Manual adjustments** - Add context or group related changes if needed

**Sources:** [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh) [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh) [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
