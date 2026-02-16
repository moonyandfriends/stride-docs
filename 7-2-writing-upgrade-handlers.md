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

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-o3h4jq7aegm" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-o3h4jq7aegm .edge-thickness-normal{stroke-width:1px}#mermaid-o3h4jq7aegm .edge-pattern-solid{stroke-dasharray:0}#mermaid-o3h4jq7aegm .marker{fill:#999;stroke:#999}#mermaid-o3h4jq7aegm .marker.cross{stroke:#999}#mermaid-o3h4jq7aegm .label,#mermaid-o3h4jq7aegm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-o3h4jq7aegm svg{font-size:16px}#mermaid-o3h4jq7aegm .label{color:#333}#mermaid-o3h4jq7aegm .node circle,#mermaid-o3h4jq7aegm .node path,#mermaid-o3h4jq7aegm .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-o3h4jq7aegm .node .label{text-align:center}#mermaid-o3h4jq7aegm .flowchart-link{stroke:#999;fill:none}#mermaid-o3h4jq7aegm :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-o3h4jq7aegm_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-o3h4jq7aegm_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-o3h4jq7aegm_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-o3h4jq7aegm_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-o3h4jq7aegm_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-o3h4jq7aegm_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_UpgradeDir_UpgradesGo_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m1342.066 40.778-134.162 7.704c-134.163 7.703-402.489 23.111-536.651 34.314C537.09 94 537.09 101 537.09 104.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeDir_UpgradesGo_0" data-points="W3sieCI6MTM0Mi4wNjY0MDYyNSwieSI6NDAuNzc3OTI3MzEwMDU4MDZ9LHsieCI6NTM3LjA4OTg0Mzc1LCJ5Ijo4N30seyJ4Ijo1MzcuMDg5ODQzNzUsInkiOjExMn1d"/><path id="L_UpgradeDir_UpgradesTestGo_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="M1442.691 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeDir_UpgradesTestGo_0" data-points="W3sieCI6MTQ0Mi42OTE0MDYyNSwieSI6NjJ9LHsieCI6MTQ0Mi42OTE0MDYyNSwieSI6ODd9LHsieCI6MTQ0Mi42OTE0MDYyNSwieSI6MTEyfV0="/><path id="L_UpgradeDir_OptionalFiles_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m1543.316 56.237 24.295 5.127c24.294 5.127 72.882 15.382 97.177 24.009C1689.082 94 1689.082 101 1689.082 104.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeDir_OptionalFiles_0" data-points="W3sieCI6MTU0My4zMTY0MDYyNSwieSI6NTYuMjM2NjAzNDYyNDg5N30seyJ4IjoxNjg5LjA4MjAzMTI1LCJ5Ijo4N30seyJ4IjoxNjg5LjA4MjAzMTI1LCJ5IjoxMTJ9XQ=="/><path id="L_UpgradesGo_UpgradeName_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m440.926 170.933-35.434 7.344c-35.433 7.345-106.301 22.034-141.734 36.878S228.324 245 228.324 252.5v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesGo_UpgradeName_0" data-points="W3sieCI6NDQwLjkyNTc4MTI1LCJ5IjoxNzAuOTMyNTk0NTA0MzI2NzJ9LHsieCI6MjI4LjMyNDIxODc1LCJ5IjoyMTV9LHsieCI6MjI4LjMyNDIxODc1LCJ5IjoyNjR9XQ=="/><path id="L_UpgradesGo_CreateHandler_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="M537.09 190v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesGo_CreateHandler_0" data-points="W3sieCI6NTM3LjA4OTg0Mzc1LCJ5IjoxOTB9LHsieCI6NTM3LjA4OTg0Mzc1LCJ5IjoyMTV9LHsieCI6NTM3LjA4OTg0Mzc1LCJ5IjoyNDB9XQ=="/><path id="L_UpgradesGo_MigrationFuncs_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m633.254 170.786 35.814 7.369c35.814 7.369 107.441 22.107 143.255 34.976S848.137 237 848.137 242.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesGo_MigrationFuncs_0" data-points="W3sieCI6NjMzLjI1MzkwNjI1LCJ5IjoxNzAuNzg2NDA2NzkxNTgwODR9LHsieCI6ODQ4LjEzNjcxODc1LCJ5IjoyMTV9LHsieCI6ODQ4LjEzNjcxODc1LCJ5IjoyNTJ9XQ=="/><path id="L_CreateHandler_UnwrapContext_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m394.848 316.492-46.972 8.418c-46.972 8.418-140.916 25.254-187.888 39.172S113.016 389 113.016 394.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateHandler_UnwrapContext_0" data-points="W3sieCI6Mzk0Ljg0NzY1NjI1LCJ5IjozMTYuNDkxNzc4OTY3MDUxNH0seyJ4IjoxMTMuMDE1NjI1LCJ5IjozNjd9LHsieCI6MTEzLjAxNTYyNSwieSI6NDA0fV0="/><path id="L_CreateHandler_ExecuteMigrations_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m442.474 342-7.73 4.167c-7.73 4.166-23.19 12.5-30.92 22.166s-7.73 20.667-7.73 26.167v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateHandler_ExecuteMigrations_0" data-points="W3sieCI6NDQyLjQ3NDA0Mzk5NjcxMDUsInkiOjM0Mn0seyJ4IjozOTYuMDkzNzUsInkiOjM2N30seyJ4IjozOTYuMDkzNzUsInkiOjQwNH1d"/><path id="L_CreateHandler_RunModuleMigrations_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m631.706 342 7.73 4.167c7.73 4.166 23.19 12.5 30.92 22.166s7.73 20.667 7.73 26.167v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateHandler_RunModuleMigrations_0" data-points="W3sieCI6NjMxLjcwNTY0MzUwMzI4OTUsInkiOjM0Mn0seyJ4Ijo2NzguMDg1OTM3NSwieSI6MzY3fSx7IngiOjY3OC4wODU5Mzc1LCJ5Ijo0MDR9XQ=="/><path id="L_CreateHandler_ReturnVersionMap_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m679.332 316.441 47.114 8.426c47.114 8.427 141.342 25.28 188.456 37.206S962.016 381 962.016 384.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateHandler_ReturnVersionMap_0" data-points="W3sieCI6Njc5LjMzMjAzMTI1LCJ5IjozMTYuNDQwNjkyNzY4MDM4NTZ9LHsieCI6OTYyLjAxNTYyNSwieSI6MzY3fSx7IngiOjk2Mi4wMTU2MjUsInkiOjM5Mn1d"/><path id="L_UpgradesTestGo_SetupTest_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m1348.746 171.085-34.236 7.319c-34.235 7.319-102.707 21.958-136.942 34.777S1143.332 237 1143.332 242.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesTestGo_SetupTest_0" data-points="W3sieCI6MTM0OC43NDYwOTM3NSwieSI6MTcxLjA4NDU1NTU2MTM1NX0seyJ4IjoxMTQzLjMzMjAzMTI1LCJ5IjoyMTV9LHsieCI6MTE0My4zMzIwMzEyNSwieSI6MjUyfV0="/><path id="L_UpgradesTestGo_TestUpgrade_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="M1442.691 190v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesTestGo_TestUpgrade_0" data-points="W3sieCI6MTQ0Mi42OTE0MDYyNSwieSI6MTkwfSx7IngiOjE0NDIuNjkxNDA2MjUsInkiOjIxNX0seyJ4IjoxNDQyLjY5MTQwNjI1LCJ5IjoyNTJ9XQ=="/><path id="L_UpgradesTestGo_TestIndividual_0" marker-end="url(#mermaid-o3h4jq7aegm_flowchart-v2-pointEnd)" d="m1536.637 171.386 33.497 7.269c33.498 7.269 100.492 21.807 133.99 36.576C1737.621 230 1737.621 245 1737.621 252.5v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradesTestGo_TestIndividual_0" data-points="W3sieCI6MTUzNi42MzY3MTg3NSwieSI6MTcxLjM4NjIxNDkzNDcwMzczfSx7IngiOjE3MzcuNjIxMDkzNzUsInkiOjIxNX0seyJ4IjoxNzM3LjYyMTA5Mzc1LCJ5IjoyNjR9XQ=="/></g><g class="nodes"><g id="flowchart-UpgradeDir-0" class="node default"><path d="M1342.066 8h201.25v54h-201.25z" class="basic label-container"/><rect class="label" transform="translate(1372.066 23)"/></g><g id="flowchart-UpgradesGo-2" class="node default"><path d="M440.926 112h192.328v78H440.926z" class="basic label-container"/><rect class="label" transform="translate(470.926 127)"/></g><g id="flowchart-UpgradesTestGo-4" class="node default"><path d="M1348.746 112h187.891v78h-187.89z" class="basic label-container"/><rect class="label" transform="translate(1378.746 127)"/></g><g id="flowchart-OptionalFiles-6" class="node default"><path d="M1586.637 112h204.891v78h-204.891z" class="basic label-container"/><rect class="label" transform="translate(1616.637 127)"/></g><g id="flowchart-UpgradeName-8" class="node default"><path d="M111.801 264h233.047v54H111.801z" class="basic label-container"/><rect class="label" transform="translate(141.8 279)"/></g><g id="flowchart-CreateHandler-10" class="node default"><path d="M394.848 240h284.484v102H394.848z" class="basic label-container"/><rect class="label" transform="translate(424.848 255)"/></g><g id="flowchart-MigrationFuncs-12" class="node default"><path d="M729.332 252H966.94v78H729.33z" class="basic label-container"/><rect class="label" transform="translate(759.332 267)"/></g><g id="flowchart-UnwrapContext-14" class="node default"><path d="M8 404h210.03v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 419)"/></g><g id="flowchart-ExecuteMigrations-16" class="node default"><path d="M268.03 404h256.126v54H268.03z" class="basic label-container"/><rect class="label" transform="translate(298.031 419)"/></g><g id="flowchart-RunModuleMigrations-18" class="node default"><path d="M574.156 404h207.859v54h-207.86z" class="basic label-container"/><rect class="label" transform="translate(604.156 419)"/></g><g id="flowchart-ReturnVersionMap-20" class="node default"><path d="M832.016 392h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(862.016 407)"/></g><g id="flowchart-SetupTest-22" class="node default"><path d="M1016.941 252h252.781v78h-252.781z" class="basic label-container"/><rect class="label" transform="translate(1046.941 267)"/></g><g id="flowchart-TestUpgrade-24" class="node default"><path d="M1319.722 252h245.938v78h-245.938z" class="basic label-container"/><rect class="label" transform="translate(1349.723 267)"/></g><g id="flowchart-TestIndividual-26" class="node default"><path d="M1615.66 264h243.922v54H1615.66z" class="basic label-container"/><rect class="label" transform="translate(1645.66 279)"/></g></g></g></svg>
</div>

**Sources:** [app/upgrades/v25/upgrades.go1-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L89) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157) [app/upgrades/v5/upgrades.go1-112](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L1-L112)

### Minimal Upgrade Handler Template

Every upgrade handler follows this basic structure:

```
package vN

import (
    "context"
    
    upgradetypes "cosmossdk.io/x/upgrade/types"
    sdk "github.com/cosmos/cosmos-sdk/types"
    "github.com/cosmos/cosmos-sdk/types/module"
)

var UpgradeName = "vN"

func CreateUpgradeHandler(
    mm *module.Manager,
    configurator module.Configurator,
    // Add required keepers as parameters
) upgradetypes.UpgradeHandler {
    return func(context context.Context, _ upgradetypes.Plan, vm module.VersionMap) (module.VersionMap, error) {
        ctx := sdk.UnwrapSDKContext(context)
        ctx.Logger().Info("Starting upgrade vN...")

        // Execute custom migrations here

        ctx.Logger().Info("Running module migrations...")
        return mm.RunMigrations(ctx, configurator, vm)
    }
}
```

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

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-ul2be5zt73o" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-ul2be5zt73o .edge-thickness-normal{stroke-width:1px}#mermaid-ul2be5zt73o .edge-pattern-solid{stroke-dasharray:0}#mermaid-ul2be5zt73o .marker{fill:#999;stroke:#999}#mermaid-ul2be5zt73o .marker.cross{stroke:#999}#mermaid-ul2be5zt73o .label,#mermaid-ul2be5zt73o svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-ul2be5zt73o svg{font-size:16px}#mermaid-ul2be5zt73o .label{color:#333}#mermaid-ul2be5zt73o .node circle,#mermaid-ul2be5zt73o .node path,#mermaid-ul2be5zt73o .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-ul2be5zt73o .node .label{text-align:center}#mermaid-ul2be5zt73o .flowchart-link{stroke:#999;fill:none}#mermaid-ul2be5zt73o :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-ul2be5zt73o_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ul2be5zt73o_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ul2be5zt73o_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ul2be5zt73o_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ul2be5zt73o_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-ul2be5zt73o_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_GetAll_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="M175.875 187h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_GetAll_0" data-points="W3sieCI6MTc1Ljg3NSwieSI6MTg3fSx7IngiOjIwMC44NzUsInkiOjE4N30seyJ4IjoyMjUuODc1LCJ5IjoxODd9XQ=="/><path id="L_GetAll_Loop_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="M446.688 187h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetAll_Loop_0" data-points="W3sieCI6NDQ2LjY4NzUsInkiOjE4N30seyJ4Ijo0NzEuNjg3NSwieSI6MTg3fSx7IngiOjQ5Ni42ODc1LCJ5IjoxODd9XQ=="/><path id="L_Loop_Update_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="m620.623 160 16.175-16.833c16.175-16.834 48.524-50.5 68.199-67.334C724.672 59 731.672 59 735.172 59h3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Loop_Update_0" data-points="W3sieCI6NjIwLjYyMzM1MjA1MDc4MTIsInkiOjE2MH0seyJ4Ijo3MTcuNjcxODc1LCJ5Ijo1OX0seyJ4Ijo3NDIuNjcxODc1LCJ5Ijo1OX1d"/><path id="L_Update_Save_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="M1002.672 59h4.167c4.166 0 12.5 0 31.326 8.985s48.146 26.955 62.805 35.94l14.66 8.985" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Update_Save_0" data-points="W3sieCI6MTAwMi42NzE4NzUsInkiOjU5fSx7IngiOjEwMjcuNjcxODc1LCJ5Ijo1OX0seyJ4IjoxMTE5LjA0MDI5NjA1MjYzMTcsInkiOjExNX1d"/><path id="L_Save_Loop_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="m1119.04 193-15.228 9.333c-15.228 9.334-45.684 28-86.745 37.334C976.005 249 924.339 249 872.672 249s-103.333 0-140.143-5.533-58.763-16.6-69.74-22.133l-10.976-5.533" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Save_Loop_0" data-points="W3sieCI6MTExOS4wNDAyOTYwNTI2MzE3LCJ5IjoxOTN9LHsieCI6MTAyNy42NzE4NzUsInkiOjI0OX0seyJ4Ijo4NzIuNjcxODc1LCJ5IjoyNDl9LHsieCI6NzE3LjY3MTg3NSwieSI6MjQ5fSx7IngiOjY0OC4yNDA4MDE0MTEyOTA0LCJ5IjoyMTR9XQ=="/><path id="L_Loop_End_0" marker-end="url(#mermaid-ul2be5zt73o_flowchart-v2-pointEnd)" d="M692.672 187h74.672" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Loop_End_0" data-points="W3sieCI6NjkyLjY3MTg3NSwieSI6MTg3fSx7IngiOjcxNy42NzE4NzUsInkiOjE4N30seyJ4Ijo3NzEuMzQzNzUsInkiOjE4N31d"/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M8 160h167.875v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 175)"/></g><g id="flowchart-GetAll-1" class="node default"><path d="M225.875 160h220.813v54H225.875z" class="basic label-container"/><rect class="label" transform="translate(255.875 175)"/></g><g id="flowchart-Loop-3" class="node default"><path d="M496.688 160h195.984v54H496.688z" class="basic label-container"/><rect class="label" transform="translate(526.688 175)"/></g><g id="flowchart-Update-5" class="node default"><path d="M742.672 8h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(772.672 23)"/></g><g id="flowchart-Save-7" class="node default"><path d="M1052.672 115h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(1082.672 130)"/></g><g id="flowchart-End-11" class="node default"><path d="M771.344 160H974v54H771.344z" class="basic label-container"/><rect class="label" transform="translate(801.344 175)"/></g></g></g></svg>
</div>

**Example from v24:** Setting redemptions enabled flag for all host zones.

```
func MigrateHostZones(ctx sdk.Context, k stakeibckeeper.Keeper) {
    ctx.Logger().Info("Migrating host zones...")
    
    for _, hostZone := range k.GetAllHostZone(ctx) {
        hostZone.RedemptionsEnabled = true
        k.SetHostZone(ctx, hostZone)
    }
}
```

**Sources:** [app/upgrades/v24/upgrades.go55-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L55-L62) [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89)

### Pattern 2: Updating Redemption Rate Bounds

This pattern recalculates safety bounds based on current redemption rates to maintain security thresholds.

**Example from v25:** Updating outer bounds with percentage adjustments.

```
func UpdateRedemptionRateBounds(ctx sdk.Context, k stakeibckeeper.Keeper) {
    ctx.Logger().Info("Updating redemption rate outer bounds...")
    
    for _, hostZone := range k.GetAllHostZone(ctx) {
        // Calculate adjustment (may vary by chain)
        outerAdjustment := RedemptionRateOuterMaxAdjustment
        if hostZone.ChainId == OsmosisChainId {
            outerAdjustment = outerAdjustment.Add(OsmosisRedemptionRateBuffer)
        }
        
        // Calculate new bounds
        outerMinDelta := hostZone.RedemptionRate.Mul(RedemptionRateOuterMinAdjustment)
        outerMaxDelta := hostZone.RedemptionRate.Mul(outerAdjustment)
        
        hostZone.MinRedemptionRate = hostZone.RedemptionRate.Sub(outerMinDelta)
        hostZone.MaxRedemptionRate = hostZone.RedemptionRate.Add(outerMaxDelta)
        
        k.SetHostZone(ctx, hostZone)
    }
}
```

**Sources:** [app/upgrades/v25/upgrades.go123-145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L123-L145) [app/upgrades/v24/upgrades.go135-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L135-L156)

### Pattern 3: Migrating Records

Records (deposit, unbonding, redemption) often require structural updates when new accounting fields are added.

**Example from v24:** Adding batched undelegation fields to epoch unbonding records.

The migration must handle different record statuses differently:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-wdyh45uxzr" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-wdyh45uxzr .edge-thickness-normal{stroke-width:1px}#mermaid-wdyh45uxzr .edge-pattern-solid{stroke-dasharray:0}#mermaid-wdyh45uxzr .marker{fill:#999;stroke:#999}#mermaid-wdyh45uxzr .marker.cross{stroke:#999}#mermaid-wdyh45uxzr .label,#mermaid-wdyh45uxzr svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-wdyh45uxzr svg{font-size:16px}#mermaid-wdyh45uxzr .label{color:#333}#mermaid-wdyh45uxzr .node circle,#mermaid-wdyh45uxzr .node path,#mermaid-wdyh45uxzr .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-wdyh45uxzr .node .label{text-align:center}#mermaid-wdyh45uxzr .flowchart-link{stroke:#999;fill:none}#mermaid-wdyh45uxzr :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-wdyh45uxzr_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-wdyh45uxzr_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-wdyh45uxzr_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-wdyh45uxzr_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-wdyh45uxzr_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-wdyh45uxzr_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_GetAll_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M734.91 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_GetAll_0" data-points="W3sieCI6NzM0LjkxMDE1NjI1LCJ5Ijo2Mn0seyJ4Ijo3MzQuOTEwMTU2MjUsInkiOjg3fSx7IngiOjczNC45MTAxNTYyNSwieSI6MTEyfV0="/><path id="L_GetAll_ForEach_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M734.91 190v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetAll_ForEach_0" data-points="W3sieCI6NzM0LjkxMDE1NjI1LCJ5IjoxOTB9LHsieCI6NzM0LjkxMDE1NjI1LCJ5IjoyMTV9LHsieCI6NzM0LjkxMDE1NjI1LCJ5IjoyNDB9XQ=="/><path id="L_ForEach_ForEachHZ_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M734.91 318v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ForEach_ForEachHZ_0" data-points="W3sieCI6NzM0LjkxMDE1NjI1LCJ5IjozMTh9LHsieCI6NzM0LjkxMDE1NjI1LCJ5IjozNDN9LHsieCI6NzM0LjkxMDE1NjI1LCJ5IjozNjh9XQ=="/><path id="L_ForEachHZ_CheckStatus_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="m604.91 436.286-25.683 5.785c-25.683 5.786-77.049 17.358-102.732 26.643S450.813 485 450.813 488.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ForEachHZ_CheckStatus_0" data-points="W3sieCI6NjA0LjkxMDE1NjI1LCJ5Ijo0MzYuMjg1NzA0NDY0NTE5fSx7IngiOjQ1MC44MTI1LCJ5Ijo0NzF9LHsieCI6NDUwLjgxMjUsInkiOjQ5Nn1d"/><path id="L_CheckStatus_SetZero_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="m398.365 594.318-43.238 18.908c-43.238 18.908-129.714 56.724-172.952 89.132s-43.237 59.408-43.237 72.908v13.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckStatus_SetZero_0" data-points="W3sieCI6Mzk4LjM2NDk3MDkzNzgzMjI1LCJ5Ijo1OTQuMzE4MDk1OTM3ODMyM30seyJ4IjoxMzguOTM3NSwieSI6NzA3Ljc2NTYyNX0seyJ4IjoxMzguOTM3NSwieSI6NzkyLjc2NTYyNX1d"/><path id="L_CheckStatus_SetInProgress_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M450.813 646.766v118" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckStatus_SetInProgress_0" data-points="W3sieCI6NDUwLjgxMjUsInkiOjY0Ni43NjU2MjV9LHsieCI6NDUwLjgxMjUsInkiOjcwNy43NjU2MjV9LHsieCI6NDUwLjgxMjUsInkiOjc2OC43NjU2MjV9XQ=="/><path id="L_CheckStatus_SetClaimable_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="m503.26 594.318 43.238 18.908c43.238 18.908 129.714 56.724 172.952 87.132s43.238 53.408 43.238 64.908v11.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckStatus_SetClaimable_0" data-points="W3sieCI6NTAzLjI2MDAyOTA2MjE2Nzc1LCJ5Ijo1OTQuMzE4MDk1OTM3ODMyM30seyJ4Ijo3NjIuNjg3NSwieSI6NzA3Ljc2NTYyNX0seyJ4Ijo3NjIuNjg3NSwieSI6NzgwLjc2NTYyNX1d"/><path id="L_SetZero_Save_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M138.938 942.766v8.166c0 8.167 0 24.5 39.139 38.179 39.14 13.678 117.42 24.702 156.56 30.213l39.14 5.512" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetZero_Save_0" data-points="W3sieCI6MTM4LjkzNzUsInkiOjk0Mi43NjU2MjV9LHsieCI6MTM4LjkzNzUsInkiOjk5MS43NjU2MjV9LHsieCI6Mzc3LjczODI4MTI1LCJ5IjoxMDI1LjM5MzkxNjI0ODM3MzR9XQ=="/><path id="L_SetInProgress_Save_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M450.813 966.766v4.166c0 4.167 0 12.5 4.104 20.386s12.313 15.324 16.417 19.043l4.104 3.719" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetInProgress_Save_0" data-points="W3sieCI6NDUwLjgxMjUsInkiOjk2Ni43NjU2MjV9LHsieCI6NDUwLjgxMjUsInkiOjk5MS43NjU2MjV9LHsieCI6NDc4LjQwMjI2ODYyOTgwNzcsInkiOjEwMTYuNzY1NjI1fV0="/><path id="L_SetClaimable_Save_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="M762.688 954.766v6.166c0 6.167 0 18.5-20.019 28.757s-60.054 18.438-80.072 22.528l-20.018 4.091" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetClaimable_Save_0" data-points="W3sieCI6NzYyLjY4NzUsInkiOjk1NC43NjU2MjV9LHsieCI6NzYyLjY4NzUsInkiOjk5MS43NjU2MjV9LHsieCI6NjM4LjY2MDE1NjI1LCJ5IjoxMDE3LjEwODMzMTcxODQ0NTR9XQ=="/><path id="L_Save_ForEachHZ_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="m638.66 1027.63 48.328-5.978c48.327-5.977 144.982-17.932 193.31-44.576 48.327-26.644 48.327-67.977 48.327-115.31V577.383c0-39.461 0-72.922-11.979-93.61s-35.936-28.603-47.914-32.561l-11.979-3.957" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Save_ForEachHZ_0" data-points="W3sieCI6NjM4LjY2MDE1NjI1LCJ5IjoxMDI3LjYyOTY3NjUxMDI4MDd9LHsieCI6OTI4LjYyNSwieSI6OTkxLjc2NTYyNX0seyJ4Ijo5MjguNjI1LCJ5Ijo4NjcuNzY1NjI1fSx7IngiOjkyOC42MjUsInkiOjcwNy43NjU2MjV9LHsieCI6OTI4LjYyNSwieSI6NTcxLjM4MjgxMjV9LHsieCI6OTI4LjYyNSwieSI6NDcxfSx7IngiOjg1Mi45NTUxMzkxNjAxNTYyLCJ5Ijo0NDZ9XQ=="/><path id="L_ForEachHZ_End_0" marker-end="url(#mermaid-wdyh45uxzr_flowchart-v2-pointEnd)" d="m769.88 446 3.736 4.167c3.736 4.166 11.209 12.5 14.945 28.23s3.736 38.858 3.736 50.422v11.564" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ForEachHZ_End_0" data-points="W3sieCI6NzY5Ljg4MDE4Nzk4ODI4MTIsInkiOjQ0Nn0seyJ4Ijo3OTIuMjk2ODc1LCJ5Ijo0NzF9LHsieCI6NzkyLjI5Njg3NSwieSI6NTQ0LjM4MjgxMjV9XQ=="/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M584.894 8h300.031v54h-300.03z" class="basic label-container"/><rect class="label" transform="translate(614.895 23)"/></g><g id="flowchart-GetAll-1" class="node default"><path d="M604.91 112h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(634.91 127)"/></g><g id="flowchart-ForEach-3" class="node default"><path d="M604.91 240h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(634.91 255)"/></g><g id="flowchart-ForEachHZ-5" class="node default"><path d="M604.91 368h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(634.91 383)"/></g><g id="flowchart-CheckStatus-7" class="node default"><path d="m75.383 0 75.383-75.383-75.383-75.383L0-75.383z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(375.93 646.766)"/><rect class="label" transform="translate(402.43 559.383)"/></g><g id="flowchart-SetZero-9" class="node default"><path d="M8 792.766h261.875v150H8z" class="basic label-container"/><rect class="label" transform="translate(38 807.766)"/></g><g id="flowchart-SetInProgress-11" class="node default"><path d="M319.875 768.766H581.75v198H319.875z" class="basic label-container"/><rect class="label" transform="translate(349.875 783.766)"/></g><g id="flowchart-SetClaimable-13" class="node default"><path d="M631.75 780.766h261.875v174H631.75z" class="basic label-container"/><rect class="label" transform="translate(661.75 795.766)"/></g><g id="flowchart-Save-15" class="node default"><path d="M377.738 1016.766H638.66v54H377.738z" class="basic label-container"/><rect class="label" transform="translate(407.738 1031.766)"/></g><g id="flowchart-End-23" class="node default"><path d="M690.969 544.383h202.656v54H690.969z" class="basic label-container"/><rect class="label" transform="translate(720.969 559.383)"/></g></g></g></svg>
</div>

**Sources:** [app/upgrades/v24/upgrades.go122-132](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L122-L132) [app/upgrades/v24/upgrades.go94-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L94-L118)

### Pattern 4: Adding Validators

When onboarding a new host zone or updating validator sets, validators must be added with proper weights and initial state.

**Example from v25:** Adding Celestia validators during staketia migration.

```
func AddCelestiaValidators(ctx sdk.Context, k stakeibckeeper.Keeper) error {
    for _, validatorConfig := range Validators {
        validator := stakeibctypes.Validator{
            Name:    validatorConfig.name,
            Address: validatorConfig.address,
            Weight:  validatorConfig.weight,
        }
        
        if err := k.AddValidatorToHostZone(ctx, staketiatypes.CelestiaChainId, validator, false); err != nil {
            return err
        }
        
        // Query and store the validator's sharesToTokens rate
        if err := k.QueryValidatorSharesToTokensRate(ctx, staketiatypes.CelestiaChainId, validatorConfig.address); err != nil {
            return err
        }
    }
    return nil
}
```

Validator configurations are typically stored in a separate file like `validators.go` containing structs with address, name, and weight fields.

**Sources:** [app/upgrades/v25/upgrades.go92-110](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L92-L110) [app/upgrades/v25/validators.go1-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go#L1-L94)

### Pattern 5: Executing Governance Proposals

Sometimes upgrade handlers execute the logic of passed governance proposals that require state changes.

**Example from v25:** Executing Proposal #256 to transfer funds.

```
func ExecuteProp256(ctx sdk.Context, k bankkeeper.Keeper) error {
    communityPoolGrowthAddress := sdk.MustAccAddressFromBech32(CommunityPoolGrowthAddress)
    bnocsCustodianAddress := sdk.MustAccAddressFromBech32(BnocsCustodian)
    transferCoin := sdk.NewCoin(Ustrd, BnocsProposalAmount)
    return utils.SafeSendCoins(false, k, ctx, communityPoolGrowthAddress, bnocsCustodianAddress, sdk.NewCoins(transferCoin))
}
```

**Sources:** [app/upgrades/v25/upgrades.go116-121](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L116-L121)

### Pattern 6: Store Migrations

For breaking changes to protobuf definitions or store schemas, explicit store migrations are required.

**Example from v5:** Migrating multiple module stores after uint to sdkmath.Int changes.

```
// Migrate claim module store
logModuleMigration(ctx, currentVersions, claimtypes.ModuleName)
if err := claimmigration.MigrateStore(ctx, claimStoreKey, cdc); err != nil {
    return vm, errorsmod.Wrapf(err, "unable to migrate claim store")
}

// Update version map to prevent re-running
vm[claimtypes.ModuleName] = currentVersions[claimtypes.ModuleName]
```

Store migrations require:

1. A migration package (e.g., `x/claim/migrations/v2`)
2. Explicit version map updates to prevent `mm.RunMigrations` from re-running them
3. Careful handling of codec and store keys

**Sources:** [app/upgrades/v5/upgrades.go76-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L76-L108)

---

## Creating a New Upgrade Handler

### Step-by-Step Process

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-bbam8rhxgy" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-bbam8rhxgy .edge-thickness-normal{stroke-width:1px}#mermaid-bbam8rhxgy .edge-pattern-solid{stroke-dasharray:0}#mermaid-bbam8rhxgy .marker{fill:#999;stroke:#999}#mermaid-bbam8rhxgy .marker.cross{stroke:#999}#mermaid-bbam8rhxgy .label,#mermaid-bbam8rhxgy svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-bbam8rhxgy svg{font-size:16px}#mermaid-bbam8rhxgy .label{color:#333}#mermaid-bbam8rhxgy .node circle,#mermaid-bbam8rhxgy .node path,#mermaid-bbam8rhxgy .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-bbam8rhxgy .node .label{text-align:center}#mermaid-bbam8rhxgy .flowchart-link{stroke:#999;fill:none}#mermaid-bbam8rhxgy :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-bbam8rhxgy_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bbam8rhxgy_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bbam8rhxgy_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bbam8rhxgy_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bbam8rhxgy_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-bbam8rhxgy_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_CreateDir_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_CreateDir_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5Ijo2Mn0seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjg3fSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTEyfV0="/><path id="L_CreateDir_CreateFiles_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 190v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateDir_CreateFiles_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxOTB9LHsieCI6NTE2LjE5OTIxODc1LCJ5IjoyMTV9LHsieCI6NTE2LjE5OTIxODc1LCJ5IjoyNDB9XQ=="/><path id="L_CreateFiles_DefineConstants_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 318v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateFiles_DefineConstants_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjozMTh9LHsieCI6NTE2LjE5OTIxODc1LCJ5IjozNDN9LHsieCI6NTE2LjE5OTIxODc1LCJ5IjozNjh9XQ=="/><path id="L_DefineConstants_CreateHandler_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 446v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DefineConstants_CreateHandler_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5Ijo0NDZ9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo0NzF9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo0OTZ9XQ=="/><path id="L_CreateHandler_AddKeepers_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 574v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateHandler_AddKeepers_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5Ijo1NzR9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo1OTl9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo2MjR9XQ=="/><path id="L_AddKeepers_ImplementMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 702v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddKeepers_ImplementMigrations_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5Ijo3MDJ9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo3Mjd9LHsieCI6NTE2LjE5OTIxODc1LCJ5Ijo3NTJ9XQ=="/><path id="L_ImplementMigrations_MigrateData_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="m386.199 812.153-43.888 7.141c-43.889 7.141-131.666 21.424-175.555 32.065S122.867 869 122.867 872.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ImplementMigrations_MigrateData_0" data-points="W3sieCI6Mzg2LjE5OTIxODc1LCJ5Ijo4MTIuMTUyNjEyMzk2MDk1fSx7IngiOjEyMi44NjcxODc1LCJ5Ijo4NTV9LHsieCI6MTIyLjg2NzE4NzUsInkiOjg4MH1d"/><path id="L_ImplementMigrations_UpdateParams_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="m437.906 830-8.364 4.167c-8.365 4.166-25.094 12.5-33.459 20.166-8.364 7.667-8.364 14.667-8.364 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ImplementMigrations_UpdateParams_0" data-points="W3sieCI6NDM3LjkwNjQzMzEwNTQ2ODc1LCJ5Ijo4MzB9LHsieCI6Mzg3LjcxODc1LCJ5Ijo4NTV9LHsieCI6Mzg3LjcxODc1LCJ5Ijo4ODB9XQ=="/><path id="L_ImplementMigrations_AddEntities_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="m594.492 830 8.365 4.167c8.364 4.166 25.093 12.5 33.458 20.166S644.68 869 644.68 872.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ImplementMigrations_AddEntities_0" data-points="W3sieCI6NTk0LjQ5MjAwNDM5NDUzMTIsInkiOjgzMH0seyJ4Ijo2NDQuNjc5Njg3NSwieSI6ODU1fSx7IngiOjY0NC42Nzk2ODc1LCJ5Ijo4ODB9XQ=="/><path id="L_ImplementMigrations_ExecuteProposals_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="m646.199 812.785 41.985 7.036c41.985 7.036 125.955 21.107 167.94 31.643S898.109 869 898.109 872.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ImplementMigrations_ExecuteProposals_0" data-points="W3sieCI6NjQ2LjE5OTIxODc1LCJ5Ijo4MTIuNzg1MjI4NDQ2NjQ0Nn0seyJ4Ijo4OTguMTA5Mzc1LCJ5Ijo4NTV9LHsieCI6ODk4LjEwOTM3NSwieSI6ODgwfV0="/><path id="L_MigrateData_CallMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M122.867 934v4.167c0 4.166 0 12.5 43.231 23.7 43.231 11.201 129.692 25.27 172.922 32.304l43.231 7.034" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MigrateData_CallMigrations_0" data-points="W3sieCI6MTIyLjg2NzE4NzUsInkiOjkzNH0seyJ4IjoxMjIuODY3MTg3NSwieSI6OTU5fSx7IngiOjM4Ni4xOTkyMTg3NSwieSI6MTAwMS44NDczODc2MDM5MDV9XQ=="/><path id="L_UpdateParams_CallMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M387.719 934v4.167c0 4.166 0 12.5 7.768 20.536s23.303 15.775 31.071 19.644l7.768 3.87" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateParams_CallMigrations_0" data-points="W3sieCI6Mzg3LjcxODc1LCJ5Ijo5MzR9LHsieCI6Mzg3LjcxODc1LCJ5Ijo5NTl9LHsieCI6NDM3LjkwNjQzMzEwNTQ2ODc1LCJ5Ijo5ODR9XQ=="/><path id="L_AddEntities_CallMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M644.68 934v4.167c0 4.166 0 12.5-7.768 20.536s-23.304 15.775-31.072 19.644l-7.768 3.87" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddEntities_CallMigrations_0" data-points="W3sieCI6NjQ0LjY3OTY4NzUsInkiOjkzNH0seyJ4Ijo2NDQuNjc5Njg3NSwieSI6OTU5fSx7IngiOjU5NC40OTIwMDQzOTQ1MzEyLCJ5Ijo5ODR9XQ=="/><path id="L_ExecuteProposals_CallMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M898.109 934v4.167c0 4.166 0 12.5-41.327 23.592-41.328 11.092-123.983 24.943-165.31 31.869l-41.328 6.926" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ExecuteProposals_CallMigrations_0" data-points="W3sieCI6ODk4LjEwOTM3NSwieSI6OTM0fSx7IngiOjg5OC4xMDkzNzUsInkiOjk1OX0seyJ4Ijo2NDYuMTk5MjE4NzUsInkiOjEwMDEuMjE0NzcxNTUzMzU1NH1d"/><path id="L_CallMigrations_RunModuleMigrations_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 1062v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CallMigrations_RunModuleMigrations_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxMDYyfSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTA4N30seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjExMTJ9XQ=="/><path id="L_RunModuleMigrations_WriteTests_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 1166v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunModuleMigrations_WriteTests_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxMTY2fSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTE5MX0seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjEyMTZ9XQ=="/><path id="L_WriteTests_RegisterHandler_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 1270v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_WriteTests_RegisterHandler_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxMjcwfSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTI5NX0seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjEzMjB9XQ=="/><path id="L_RegisterHandler_UpdateVersion_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 1398v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RegisterHandler_UpdateVersion_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxMzk4fSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTQyM30seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjE0NDh9XQ=="/><path id="L_UpdateVersion_End_0" marker-end="url(#mermaid-bbam8rhxgy_flowchart-v2-pointEnd)" d="M516.199 1526v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateVersion_End_0" data-points="W3sieCI6NTE2LjE5OTIxODc1LCJ5IjoxNTI2fSx7IngiOjUxNi4xOTkyMTg3NSwieSI6MTU1MX0seyJ4Ijo1MTYuMTk5MjE4NzUsInkiOjE1NzZ9XQ=="/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M416.597 8H615.8v54H416.597z" class="basic label-container"/><rect class="label" transform="translate(446.598 23)"/></g><g id="flowchart-CreateDir-1" class="node default"><path d="M386.2 112h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 127)"/></g><g id="flowchart-CreateFiles-3" class="node default"><path d="M386.2 240h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 255)"/></g><g id="flowchart-DefineConstants-5" class="node default"><path d="M386.2 368h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 383)"/></g><g id="flowchart-CreateHandler-7" class="node default"><path d="M386.2 496h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 511)"/></g><g id="flowchart-AddKeepers-9" class="node default"><path d="M386.2 624h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 639)"/></g><g id="flowchart-ImplementMigrations-11" class="node default"><path d="M386.2 752h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 767)"/></g><g id="flowchart-MigrateData-13" class="node default"><path d="M8 880h229.734v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 895)"/></g><g id="flowchart-UpdateParams-15" class="node default"><path d="M287.735 880h199.969v54h-199.97z" class="basic label-container"/><rect class="label" transform="translate(317.734 895)"/></g><g id="flowchart-AddEntities-17" class="node default"><path d="M537.703 880h213.953v54H537.703z" class="basic label-container"/><rect class="label" transform="translate(567.703 895)"/></g><g id="flowchart-ExecuteProposals-19" class="node default"><path d="M801.656 880h192.906v54H801.656z" class="basic label-container"/><rect class="label" transform="translate(831.656 895)"/></g><g id="flowchart-CallMigrations-21" class="node default"><path d="M386.2 984h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 999)"/></g><g id="flowchart-RunModuleMigrations-29" class="node default"><path d="M387.621 1112h257.156v54H387.621z" class="basic label-container"/><rect class="label" transform="translate(417.621 1127)"/></g><g id="flowchart-WriteTests-31" class="node default"><path d="M422.59 1216h187.22v54H422.59z" class="basic label-container"/><rect class="label" transform="translate(452.59 1231)"/></g><g id="flowchart-RegisterHandler-33" class="node default"><path d="M386.2 1320h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 1335)"/></g><g id="flowchart-UpdateVersion-35" class="node default"><path d="M386.2 1448h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(416.2 1463)"/></g><g id="flowchart-End-37" class="node default"><path d="M399.45 1576h233.5v54h-233.5z" class="basic label-container"/><rect class="label" transform="translate(429.45 1591)"/></g></g></g></svg>
</div>

**Sources:** [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157)

### Step 1-3: File Structure Setup

Create the upgrade directory and define constants:

```
// app/upgrades/v27/upgrades.go
package v27

import (
    "context"
    
    errorsmod "cosmossdk.io/errors"
    sdkmath "cosmossdk.io/math"
    upgradetypes "cosmossdk.io/x/upgrade/types"
    sdk "github.com/cosmos/cosmos-sdk/types"
    "github.com/cosmos/cosmos-sdk/types/module"
)

var (
    UpgradeName = "v27"
    
    // Define any constants needed for migrations
    // Examples:
    // - Adjustment percentages
    // - Chain IDs
    // - Account addresses
    // - Token amounts
)
```

### Step 4-6: Implement Handler and Migrations

```
func CreateUpgradeHandler(
    mm *module.Manager,
    configurator module.Configurator,
    // Add keepers you need:
    stakeibcKeeper stakeibckeeper.Keeper,
    recordsKeeper recordskeeper.Keeper,
    bankKeeper bankkeeper.Keeper,
    // etc.
) upgradetypes.UpgradeHandler {
    return func(context context.Context, _ upgradetypes.Plan, vm module.VersionMap) (module.VersionMap, error) {
        ctx := sdk.UnwrapSDKContext(context)
        ctx.Logger().Info("Starting upgrade v27...")

        // Call your migration functions
        if err := MigrateHostZones(ctx, stakeibcKeeper); err != nil {
            return vm, errorsmod.Wrapf(err, "unable to migrate host zones")
        }
        
        UpdateParameters(ctx, stakeibcKeeper)
        
        // Always run module migrations last
        ctx.Logger().Info("Running module migrations...")
        return mm.RunMigrations(ctx, configurator, vm)
    }
}

// Implement migration helper functions
func MigrateHostZones(ctx sdk.Context, k stakeibckeeper.Keeper) error {
    // Migration logic
    return nil
}

func UpdateParameters(ctx sdk.Context, k stakeibckeeper.Keeper) {
    // Parameter update logic
}
```

**Sources:** [app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89) [app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51)

### Step 7-8: Handler Execution Order

The order of operations in the handler is important:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-4sappifsx9" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-4sappifsx9 .edge-thickness-normal{stroke-width:1px}#mermaid-4sappifsx9 .edge-pattern-solid{stroke-dasharray:0}#mermaid-4sappifsx9 .marker{fill:#999;stroke:#999}#mermaid-4sappifsx9 .marker.cross{stroke:#999}#mermaid-4sappifsx9 .label,#mermaid-4sappifsx9 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-4sappifsx9 svg{font-size:16px}#mermaid-4sappifsx9 .label{color:#333}#mermaid-4sappifsx9 .node circle,#mermaid-4sappifsx9 .node path,#mermaid-4sappifsx9 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-4sappifsx9 .node .label{text-align:center}#mermaid-4sappifsx9 .flowchart-link{stroke:#999;fill:none}#mermaid-4sappifsx9 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-4sappifsx9_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4sappifsx9_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4sappifsx9_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4sappifsx9_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4sappifsx9_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-4sappifsx9_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_UnwrapCtx_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M525.383 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_UnwrapCtx_0" data-points="W3sieCI6NTI1LjM4MjgxMjUsInkiOjYyfSx7IngiOjUyNS4zODI4MTI1LCJ5Ijo4N30seyJ4Ijo1MjUuMzgyODEyNSwieSI6MTEyfV0="/><path id="L_UnwrapCtx_LogStart_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M525.383 166v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UnwrapCtx_LogStart_0" data-points="W3sieCI6NTI1LjM4MjgxMjUsInkiOjE2Nn0seyJ4Ijo1MjUuMzgyODEyNSwieSI6MTkxfSx7IngiOjUyNS4zODI4MTI1LCJ5IjoyMTZ9XQ=="/><path id="L_LogStart_CustomMigrations_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M525.383 270v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LogStart_CustomMigrations_0" data-points="W3sieCI6NTI1LjM4MjgxMjUsInkiOjI3MH0seyJ4Ijo1MjUuMzgyODEyNSwieSI6Mjk1fSx7IngiOjUyNS4zODI4MTI1LCJ5IjozMjB9XQ=="/><path id="L_CustomMigrations_DataMigrations_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m395.383 380.058-44.184 7.157c-44.183 7.157-132.551 21.471-176.734 32.128S130.281 437 130.281 440.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CustomMigrations_DataMigrations_0" data-points="W3sieCI6Mzk1LjM4MjgxMjUsInkiOjM4MC4wNTc4NzY3MzI2NDM5fSx7IngiOjEzMC4yODEyNSwieSI6NDIzfSx7IngiOjEzMC4yODEyNSwieSI6NDQ4fV0="/><path id="L_CustomMigrations_ParamUpdates_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m449.854 398-8.07 4.167c-8.069 4.166-24.208 12.5-32.277 20.166S401.438 437 401.438 440.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CustomMigrations_ParamUpdates_0" data-points="W3sieCI6NDQ5Ljg1MzYzNzY5NTMxMjUsInkiOjM5OH0seyJ4Ijo0MDEuNDM3NSwieSI6NDIzfSx7IngiOjQwMS40Mzc1LCJ5Ijo0NDh9XQ=="/><path id="L_CustomMigrations_EntityAdditions_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m600.912 398 8.069 4.167c8.07 4.166 24.208 12.5 32.278 20.166s8.069 14.667 8.069 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CustomMigrations_EntityAdditions_0" data-points="W3sieCI6NjAwLjkxMTk4NzMwNDY4NzUsInkiOjM5OH0seyJ4Ijo2NDkuMzI4MTI1LCJ5Ijo0MjN9LHsieCI6NjQ5LjMyODEyNSwieSI6NDQ4fV0="/><path id="L_CustomMigrations_ProposalExecution_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m655.383 381.379 40.297 6.937c40.297 6.937 120.89 20.81 161.187 31.247S897.164 437 897.164 440.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CustomMigrations_ProposalExecution_0" data-points="W3sieCI6NjU1LjM4MjgxMjUsInkiOjM4MS4zNzg3NTA5NDU2MTY1Nn0seyJ4Ijo4OTcuMTY0MDYyNSwieSI6NDIzfSx7IngiOjg5Ny4xNjQwNjI1LCJ5Ijo0NDh9XQ=="/><path id="L_DataMigrations_CheckErrors_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M130.281 526v4.167c0 4.166 0 12.5 54.037 31.824s162.112 49.64 216.149 64.798l54.038 15.157" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DataMigrations_CheckErrors_0" data-points="W3sieCI6MTMwLjI4MTI1LCJ5Ijo1MjZ9LHsieCI6MTMwLjI4MTI1LCJ5Ijo1NTF9LHsieCI6NDU4LjM1NjA1NTM2MDA2NTgsInkiOjY0My4wMjY3NTcxMzk5MzQzfV0="/><path id="L_ParamUpdates_CheckErrors_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M401.438 526v4.167c0 4.166 0 12.5 12.608 27.941s37.826 37.989 50.435 49.263l12.608 11.275" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ParamUpdates_CheckErrors_0" data-points="W3sieCI6NDAxLjQzNzUsInkiOjUyNn0seyJ4Ijo0MDEuNDM3NSwieSI6NTUxfSx7IngiOjQ4MC4wNzEwNjkwMjY0MDUxLCJ5Ijo2MjEuMzExNzQzNDczNTk0OX1d"/><path id="L_EntityAdditions_CheckErrors_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M649.328 526v4.167c0 4.166 0 12.5-12.609 27.941s-37.825 37.989-50.434 49.263l-12.609 11.275" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EntityAdditions_CheckErrors_0" data-points="W3sieCI6NjQ5LjMyODEyNSwieSI6NTI2fSx7IngiOjY0OS4zMjgxMjUsInkiOjU1MX0seyJ4Ijo1NzAuNjk0NTU1OTczNTk0OSwieSI6NjIxLjMxMTc0MzQ3MzU5NDl9XQ=="/><path id="L_ProposalExecution_CheckErrors_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M897.164 526v4.167c0 4.166 0 12.5-50.305 31.662-50.305 19.163-150.915 49.155-201.22 64.151l-50.305 14.996" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProposalExecution_CheckErrors_0" data-points="W3sieCI6ODk3LjE2NDA2MjUsInkiOjUyNn0seyJ4Ijo4OTcuMTY0MDYyNSwieSI6NTUxfSx7IngiOjU5MS41MDEwNjMwOTg5NTc1LCJ5Ijo2NDIuMTE4MjUwNTk4OTU3NX1d"/><path id="L_CheckErrors_ReturnError_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m478.536 700.809-16.795 13.975c-16.794 13.974-50.383 41.923-67.177 61.398-16.794 19.474-16.794 30.474-16.794 35.974v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckErrors_ReturnError_0" data-points="W3sieCI6NDc4LjUzNTgwMjkwMDE3MDQ0LCJ5Ijo3MDAuODA5MjQwNDAwMTcwNH0seyJ4IjozNzcuNzY5NTMxMjUsInkiOjc4NC42NTYyNX0seyJ4IjozNzcuNzY5NTMxMjUsInkiOjgyMS42NTYyNX1d"/><path id="L_CheckErrors_LogModuleMigrations_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="m572.23 700.809 16.794 13.975c16.795 13.974 50.383 41.923 67.178 61.398 16.794 19.474 16.794 30.474 16.794 35.974v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckErrors_LogModuleMigrations_0" data-points="W3sieCI6NTcyLjIyOTgyMjA5OTgyOTYsInkiOjcwMC44MDkyNDA0MDAxNzA0fSx7IngiOjY3Mi45OTYwOTM3NSwieSI6Nzg0LjY1NjI1fSx7IngiOjY3Mi45OTYwOTM3NSwieSI6ODIxLjY1NjI1fV0="/><path id="L_LogModuleMigrations_RunMigrations_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M672.996 875.656v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LogModuleMigrations_RunMigrations_0" data-points="W3sieCI6NjcyLjk5NjA5Mzc1LCJ5Ijo4NzUuNjU2MjV9LHsieCI6NjcyLjk5NjA5Mzc1LCJ5Ijo5MDAuNjU2MjV9LHsieCI6NjcyLjk5NjA5Mzc1LCJ5Ijo5MjUuNjU2MjV9XQ=="/><path id="L_RunMigrations_ReturnVM_0" marker-end="url(#mermaid-4sappifsx9_flowchart-v2-pointEnd)" d="M672.996 979.656v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunMigrations_ReturnVM_0" data-points="W3sieCI6NjcyLjk5NjA5Mzc1LCJ5Ijo5NzkuNjU2MjV9LHsieCI6NjcyLjk5NjA5Mzc1LCJ5IjoxMDA0LjY1NjI1fSx7IngiOjY3Mi45OTYwOTM3NSwieSI6MTAyOS42NTYyNX1d"/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M429.453 8h191.859v54h-191.86z" class="basic label-container"/><rect class="label" transform="translate(459.453 23)"/></g><g id="flowchart-UnwrapCtx-1" class="node default"><path d="M411.445 112H639.32v54H411.445z" class="basic label-container"/><rect class="label" transform="translate(441.445 127)"/></g><g id="flowchart-LogStart-3" class="node default"><path d="M421.852 216h207.063v54H421.852z" class="basic label-container"/><rect class="label" transform="translate(451.852 231)"/></g><g id="flowchart-CustomMigrations-5" class="node default"><path d="M395.383 320h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(425.383 335)"/></g><g id="flowchart-DataMigrations-7" class="node default"><path d="M8 448h244.563v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 463)"/></g><g id="flowchart-ParamUpdates-9" class="node default"><path d="M302.563 448h197.75v78h-197.75z" class="basic label-container"/><rect class="label" transform="translate(332.563 463)"/></g><g id="flowchart-EntityAdditions-11" class="node default"><path d="M550.312 448h198.031v78h-198.03z" class="basic label-container"/><rect class="label" transform="translate(580.313 463)"/></g><g id="flowchart-ProposalExecution-13" class="node default"><path d="M798.344 448h197.641v78h-197.64z" class="basic label-container"/><rect class="label" transform="translate(828.344 463)"/></g><g id="flowchart-CheckErrors-15" class="node default"><path d="m85.828 0 85.828-85.828-85.828-85.828L0-85.828z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(440.055 747.656)"/><rect class="label" transform="translate(466.555 649.828)"/></g><g id="flowchart-ReturnError-23" class="node default"><path d="M254.348 821.656h246.844v54H254.348z" class="basic label-container"/><rect class="label" transform="translate(284.348 836.656)"/></g><g id="flowchart-LogModuleMigrations-25" class="node default"><path d="M551.191 821.656h243.61v54H551.19z" class="basic label-container"/><rect class="label" transform="translate(581.191 836.656)"/></g><g id="flowchart-RunMigrations-27" class="node default"><path d="M560.238 925.656h225.516v54H560.238z" class="basic label-container"/><rect class="label" transform="translate(590.238 940.656)"/></g><g id="flowchart-ReturnVM-29" class="node default"><path d="M542.996 1029.656h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(572.996 1044.656)"/></g></g></g></svg>
</div>

**Key principles:**

1. Custom migrations run first
2. Each migration should have error handling
3. `mm.RunMigrations()` always runs last
4. Return the updated version map

**Sources:** [app/upgrades/v25/upgrades.go58-87](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L58-L87) [app/upgrades/v24/upgrades.go38-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L38-L50)

### Step 9: Write Test Suite

Create a test suite that verifies the upgrade behavior:

```
// app/upgrades/v27/upgrades_test.go
package v27_test

import (
    "testing"
    
    sdkmath "cosmossdk.io/math"
    "github.com/stretchr/testify/suite"
    
    "github.com/Stride-Labs/stride/v31/app/apptesting"
    v27 "github.com/Stride-Labs/stride/v31/app/upgrades/v27"
)

type UpgradeTestSuite struct {
    apptesting.AppTestHelper
}

func (s *UpgradeTestSuite) SetupTest() {
    s.Setup()
}

func TestKeeperTestSuite(t *testing.T) {
    suite.Run(t, new(UpgradeTestSuite))
}

func (s *UpgradeTestSuite) TestUpgrade() {
    // Setup: Create pre-upgrade state
    checkMigration := s.SetupPreUpgradeState()
    
    // Execute: Run the upgrade
    s.ConfirmUpgradeSucceeded(v27.UpgradeName)
    
    // Verify: Check post-upgrade state
    checkMigration()
}

func (s *UpgradeTestSuite) SetupPreUpgradeState() func() {
    // Create initial state (host zones, records, etc.)
    
    // Return a callback function that verifies the state after upgrade
    return func() {
        // Verify expected changes occurred
    }
}
```

**Test patterns:**

1. Use `SetupTest()` to initialize the test app
2. Create a `TestUpgrade()` function that runs the full upgrade
3. Use setup functions that return verification callbacks
4. Test individual migration functions separately
5. Use `s.ConfirmUpgradeSucceeded()` to run the upgrade

**Sources:** [app/upgrades/v25/upgrades\_test.go1-231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L1-L231) [app/upgrades/v24/upgrades\_test.go1-314](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L1-L314)

### Step 10: Register in app/upgrades.go

The upgrade handler must be registered in `app/upgrades.go`:

```
// In setupUpgradeHandlers function
func (app *StrideApp) setupUpgradeHandlers() {
    // ... previous upgrade handlers ...
    
    app.UpgradeKeeper.SetUpgradeHandler(
        v27.UpgradeName,
        v27.CreateUpgradeHandler(
            app.mm,
            app.configurator,
            app.StakeibcKeeper,
            app.RecordsKeeper,
            app.BankKeeper,
        ),
    )
}
```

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

```
func CreateUpgradeHandler(...) upgradetypes.UpgradeHandler {
    return func(context context.Context, _ upgradetypes.Plan, vm module.VersionMap) (module.VersionMap, error) {
        ctx := sdk.UnwrapSDKContext(context)
        
        // Use errorsmod.Wrapf for clear error context
        if err := MigrationFunction(ctx, keeper); err != nil {
            return vm, errorsmod.Wrapf(err, "unable to perform migration X")
        }
        
        // For non-critical operations, log errors but don't halt
        if err := OptionalMigration(ctx, keeper); err != nil {
            ctx.Logger().Error("Optional migration failed", "error", err)
            // Continue execution
        }
        
        return mm.RunMigrations(ctx, configurator, vm)
    }
}
```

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

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-m0kf2t7ii8e" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-m0kf2t7ii8e .edge-thickness-normal{stroke-width:1px}#mermaid-m0kf2t7ii8e .edge-pattern-solid{stroke-dasharray:0}#mermaid-m0kf2t7ii8e .marker{fill:#999;stroke:#999}#mermaid-m0kf2t7ii8e .marker.cross{stroke:#999}#mermaid-m0kf2t7ii8e .label,#mermaid-m0kf2t7ii8e svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-m0kf2t7ii8e svg{font-size:16px}#mermaid-m0kf2t7ii8e .label{color:#333}#mermaid-m0kf2t7ii8e .node circle,#mermaid-m0kf2t7ii8e .node path,#mermaid-m0kf2t7ii8e .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-m0kf2t7ii8e .node .label{text-align:center}#mermaid-m0kf2t7ii8e .flowchart-link{stroke:#999;fill:none}#mermaid-m0kf2t7ii8e :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-m0kf2t7ii8e_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_Start_CheckVersions_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M215.859 102.82h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_CheckVersions_0" data-points="W3sieCI6MjE1Ljg1OTM3NSwieSI6MTAyLjgyMDMxMjV9LHsieCI6MjQwLjg1OTM3NSwieSI6MTAyLjgyMDMxMjV9LHsieCI6MjY1Ljg1OTM3NSwieSI6MTAyLjgyMDMxMjV9XQ=="/><path id="L_CheckVersions_FindDiff_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M492.031 102.82h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckVersions_FindDiff_0" data-points="W3sieCI6NDkyLjAzMTI1LCJ5IjoxMDIuODIwMzEyNX0seyJ4Ijo1MTcuMDMxMjUsInkiOjEwMi44MjAzMTI1fSx7IngiOjU0Mi4wMzEyNSwieSI6MTAyLjgyMDMxMjV9XQ=="/><path id="L_FindDiff_RunMigrator_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="m704.975 76.123 10.76-4.217c10.761-4.217 32.283-12.651 48.688-16.869 16.405-4.217 27.694-4.217 33.339-4.217h5.644" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_FindDiff_RunMigrator_0" data-points="W3sieCI6NzA0Ljk3NDU4MjI3NTgwMzgsInkiOjc2LjEyMzAxOTc3NTgwMzczfSx7IngiOjc2OS41MzkwNjI1LCJ5Ijo1MC44MjAzMTI1fSx7IngiOjgwNy40MDYyNSwieSI6NTAuODIwMzEyNX1d"/><path id="L_FindDiff_Skip_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="m704.975 129.518 10.76 4.217c10.761 4.217 32.283 12.651 65.939 16.868 33.657 4.217 79.448 4.217 123.096 4.217h183.121" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_FindDiff_Skip_0" data-points="W3sieCI6NzA0Ljk3NDU4MjI3NTgwMzgsInkiOjEyOS41MTc2MDUyMjQxOTYyN30seyJ4Ijo3NjkuNTM5MDYyNSwieSI6MTU0LjgyMDMxMjV9LHsieCI6OTA2LjkxNDA2MjUsInkiOjE1NC44MjAzMTI1fSx7IngiOjEwMzEuNDIxODc1LCJ5IjoxNTQuODIwMzEyNX0seyJ4IjoxMDkxLjg5MDYyNSwieSI6MTU0LjgyMDMxMjV9XQ=="/><path id="L_RunMigrator_UpdateStore_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M1006.422 50.82h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunMigrator_UpdateStore_0" data-points="W3sieCI6MTAwNi40MjE4NzUsInkiOjUwLjgyMDMxMjV9LHsieCI6MTAzMS40MjE4NzUsInkiOjUwLjgyMDMxMjV9LHsieCI6MTA1Ni40MjE4NzUsInkiOjUwLjgyMDMxMjV9XQ=="/><path id="L_UpdateStore_Next_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M1276.75 50.82h4.167c4.166 0 12.5 0 24.155 3.861s26.632 11.584 34.121 15.445l7.488 3.861" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateStore_Next_0" data-points="W3sieCI6MTI3Ni43NSwieSI6NTAuODIwMzEyNX0seyJ4IjoxMzAxLjc1LCJ5Ijo1MC44MjAzMTI1fSx7IngiOjEzNTAuMjM2MzI4MTI1LCJ5Ijo3NS44MjAzMTI1fV0="/><path id="L_Skip_Next_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M1241.281 154.82h10.078c10.079 0 30.235 0 47.801-3.861s32.544-11.583 40.033-15.444l7.488-3.862" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Skip_Next_0" data-points="W3sieCI6MTI0MS4yODEyNSwieSI6MTU0LjgyMDMxMjV9LHsieCI6MTMwMS43NSwieSI6MTU0LjgyMDMxMjV9LHsieCI6MTM1MC4yMzYzMjgxMjUsInkiOjEyOS44MjAzMTI1fV0="/><path id="L_Next_Done_0" marker-end="url(#mermaid-m0kf2t7ii8e_flowchart-v2-pointEnd)" d="M1478.453 102.82h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Next_Done_0" data-points="W3sieCI6MTQ3OC40NTMxMjUsInkiOjEwMi44MjAzMTI1fSx7IngiOjE1MDMuNDUzMTI1LCJ5IjoxMDIuODIwMzEyNX0seyJ4IjoxNTI4LjQ1MzEyNSwieSI6MTAyLjgyMDMxMjV9XQ=="/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M8 75.82h207.859v54H7.999z" class="basic label-container"/><rect class="label" transform="translate(38 90.82)"/></g><g id="flowchart-CheckVersions-1" class="node default"><path d="M265.86 63.82h226.17v78H265.86z" class="basic label-container"/><rect class="label" transform="translate(295.86 78.82)"/></g><g id="flowchart-FindDiff-3" class="node default"><path d="m94.82 0 94.82-94.82-94.82-94.82L0-94.82z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(542.531 197.64)"/><rect class="label" transform="translate(569.031 90.82)"/></g><g id="flowchart-RunMigrator-5" class="node default"><path d="M807.406 11.82h199.016v78H807.406z" class="basic label-container"/><rect class="label" transform="translate(837.406 26.82)"/></g><g id="flowchart-Skip-7" class="node default"><path d="M1091.89 127.82h149.392v54H1091.89z" class="basic label-container"/><rect class="label" transform="translate(1121.89 142.82)"/></g><g id="flowchart-UpdateStore-9" class="node default"><path d="M1056.422 23.82h220.328v54h-220.328z" class="basic label-container"/><rect class="label" transform="translate(1086.422 38.82)"/></g><g id="flowchart-Next-11" class="node default"><path d="M1326.75 75.82h151.703v54H1326.75z" class="basic label-container"/><rect class="label" transform="translate(1356.75 90.82)"/></g><g id="flowchart-Done-15" class="node default"><path d="M1528.453 75.82h198.063v54h-198.063z" class="basic label-container"/><rect class="label" transform="translate(1558.453 90.82)"/></g></g></g></svg>
</div>

### Manual Version Map Updates

When performing store migrations outside of the module's registered migrator (as in v5), you must manually update the version map:

```
// Execute migration directly
if err := claimmigration.MigrateStore(ctx, claimStoreKey, cdc); err != nil {
    return vm, errorsmod.Wrapf(err, "unable to migrate claim store")
}

// Prevent mm.RunMigrations from re-running it
vm[claimtypes.ModuleName] = currentVersions[claimtypes.ModuleName]
```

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

```
lsmDeposit, found := k.GetLSMTokenDeposit(ctx, chainId, denom)
if !found {
    ctx.Logger().Error("LSM deposit record not found")
    return // or handle appropriately
}
```

**Sources:** [app/upgrades/v25/upgrades.go173-177](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L173-L177)

### Pitfall 4: Forgetting to Test All Record Statuses

**Problem:** Record migrations that don't handle all possible status enums fail on edge cases.

**Solution:** Use switch statements or if-else chains covering all statuses, as shown in the v24 epoch unbonding record migration.

**Sources:** [app/upgrades/v24/upgrades.go94-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L94-L118)
