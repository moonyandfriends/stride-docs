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

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-tx419hpwe2" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-tx419hpwe2 .edge-thickness-normal{stroke-width:1px}#mermaid-tx419hpwe2 .edge-pattern-solid{stroke-dasharray:0}#mermaid-tx419hpwe2 .edge-pattern-dotted{stroke-dasharray:2}#mermaid-tx419hpwe2 .marker{fill:#999;stroke:#999}#mermaid-tx419hpwe2 .marker.cross{stroke:#999}#mermaid-tx419hpwe2 .label,#mermaid-tx419hpwe2 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-tx419hpwe2 svg{font-size:16px}#mermaid-tx419hpwe2 .label{color:#333}#mermaid-tx419hpwe2 .node circle,#mermaid-tx419hpwe2 .node path,#mermaid-tx419hpwe2 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-tx419hpwe2 .node .label{text-align:center}#mermaid-tx419hpwe2 .flowchart-link{stroke:#999;fill:none}#mermaid-tx419hpwe2 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-tx419hpwe2_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-tx419hpwe2_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-tx419hpwe2_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-tx419hpwe2_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-tx419hpwe2_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-tx419hpwe2_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph0" d="M8 568h878.313v152H8z" class="cluster" data-look="classic" style="fill:#f8f8f8;stroke:#ddd;stroke-width:1px"/></g><g class="edgePaths"><path id="L_Dev_Input_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M520.523 86v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Dev_Input_0" data-points="W3sieCI6NTIwLjUyMzQzNzUsInkiOjg2fSx7IngiOjUyMC41MjM0Mzc1LCJ5IjoxMTF9LHsieCI6NTIwLjUyMzQzNzUsInkiOjEzNn1d"/><path id="L_Input_Branch_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M520.523 238v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Input_Branch_0" data-points="W3sieCI6NTIwLjUyMzQzNzUsInkiOjIzOH0seyJ4Ijo1MjAuNTIzNDM3NSwieSI6MjYzfSx7IngiOjUyMC41MjM0Mzc1LCJ5IjoyODh9XQ=="/><path id="L_Branch_UpdateImports_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M520.523 390v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Branch_UpdateImports_0" data-points="W3sieCI6NTIwLjUyMzQzNzUsInkiOjM5MH0seyJ4Ijo1MjAuNTIzNDM3NSwieSI6NDE1fSx7IngiOjUyMC41MjM0Mzc1LCJ5Ijo0NDB9XQ=="/><path id="L_UpdateImports_Commit1_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="m625.469 491.654 70.974 8.558c70.974 8.557 212.922 25.673 283.896 38.397s70.974 21.058 70.974 28.724V589" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateImports_Commit1_0" data-points="W3sieCI6NjI1LjQ2ODc1LCJ5Ijo0OTEuNjUzODAyNTYzOTg5MzZ9LHsieCI6MTA1MS4zMTI1LCJ5Ijo1NDN9LHsieCI6MTA1MS4zMTI1LCJ5Ijo1Njh9LHsieCI6MTA1MS4zMTI1LCJ5Ijo1OTN9XQ=="/><path id="L_Commit1_ProtoRegen_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M1051.313 695v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Commit1_ProtoRegen_0" data-points="W3sieCI6MTA1MS4zMTI1LCJ5Ijo2OTV9LHsieCI6MTA1MS4zMTI1LCJ5Ijo3MjB9LHsieCI6MTA1MS4zMTI1LCJ5Ijo3NDV9LHsieCI6MTA1MS4zMTI1LCJ5Ijo3NzB9XQ=="/><path id="L_ProtoRegen_Commit2_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M1051.313 848v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProtoRegen_Commit2_0" data-points="W3sieCI6MTA1MS4zMTI1LCJ5Ijo4NDh9LHsieCI6MTA1MS4zMTI1LCJ5Ijo4NzN9LHsieCI6MTA1MS4zMTI1LCJ5Ijo4OTh9XQ=="/><path id="L_Commit2_Push_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M1051.313 976v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Commit2_Push_0" data-points="W3sieCI6MTA1MS4zMTI1LCJ5Ijo5NzZ9LHsieCI6MTA1MS4zMTI1LCJ5IjoxMDAxfSx7IngiOjEwNTEuMzEyNSwieSI6MTAyNn1d"/><path id="L_Push_CreatePR_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M1051.313 1080v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Push_CreatePR_0" data-points="W3sieCI6MTA1MS4zMTI1LCJ5IjoxMDgwfSx7IngiOjEwNTEuMzEyNSwieSI6MTEwNX0seyJ4IjoxMDUxLjMxMjUsInkiOjExMzB9XQ=="/><path id="L_UpdateImports_GoMod_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="m415.578 494.993-52.502 8.001c-52.503 8.001-157.508 24.004-210.011 36.172s-52.502 20.501-52.502 32.167V613" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateImports_GoMod_0" data-points="W3sieCI6NDE1LjU3ODEyNSwieSI6NDk0Ljk5MzE1NDEyNTE5NzYzfSx7IngiOjEwMC41NjI1LCJ5Ijo1NDN9LHsieCI6MTAwLjU2MjUsInkiOjU2OH0seyJ4IjoxMDAuNTYyNSwieSI6NjE3fV0="/><path id="L_UpdateImports_GoFiles_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="m415.578 509.992-18.629 5.501c-18.629 5.502-55.886 16.504-74.515 26.172s-18.629 18.002-18.629 25.668V589" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateImports_GoFiles_0" data-points="W3sieCI6NDE1LjU3ODEyNSwieSI6NTA5Ljk5MTc4MDgyMTkxNzh9LHsieCI6MzAzLjgwNDY4NzUsInkiOjU0M30seyJ4IjozMDMuODA0Njg3NSwieSI6NTY4fSx7IngiOjMwMy44MDQ2ODc1LCJ5Ijo1OTN9XQ=="/><path id="L_UpdateImports_ProtoFiles_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="M520.523 518v95" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateImports_ProtoFiles_0" data-points="W3sieCI6NTIwLjUyMzQzNzUsInkiOjUxOH0seyJ4Ijo1MjAuNTIzNDM3NSwieSI6NTQzfSx7IngiOjUyMC41MjM0Mzc1LCJ5Ijo1Njh9LHsieCI6NTIwLjUyMzQzNzUsInkiOjYxN31d"/><path id="L_UpdateImports_ProtocGen_0" marker-end="url(#mermaid-tx419hpwe2_flowchart-v2-pointEnd)" d="m625.469 508.73 20.161 5.712c20.162 5.712 60.485 17.135 80.646 27.013s20.162 18.212 20.162 29.878V613" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateImports_ProtocGen_0" data-points="W3sieCI6NjI1LjQ2ODc1LCJ5Ijo1MDguNzMwMzMxNjM4ODI4NH0seyJ4Ijo3NDYuNDM3NSwieSI6NTQzfSx7IngiOjc0Ni40Mzc1LCJ5Ijo1Njh9LHsieCI6NzQ2LjQzNzUsInkiOjYxN31d"/></g><g class="nodes"><g id="flowchart-Dev-0" class="node default"><path d="M423.375 8h194.297v78H423.375z" class="basic label-container"/><rect class="label" transform="translate(453.375 23)"/></g><g id="flowchart-Input-1" class="node default"><path d="M399.773 136h241.5v102h-241.5z" class="basic label-container"/><rect class="label" transform="translate(429.773 151)"/></g><g id="flowchart-Branch-2" class="node default"><path d="M390.523 288h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(420.523 303)"/></g><g id="flowchart-UpdateImports-3" class="node default"><path d="M415.578 440H625.47v78H415.58z" class="basic label-container"/><rect class="label" transform="translate(445.578 455)"/></g><g id="flowchart-ProtoRegen-4" class="node default"><path d="M942.047 770h218.53v78h-218.53z" class="basic label-container"/><rect class="label" transform="translate(972.047 785)"/></g><g id="flowchart-Commit1-5" class="node default"><path d="M921.313 593h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(951.313 608)"/></g><g id="flowchart-Commit2-6" class="node default"><path d="M954.344 898h193.938v78H954.344z" class="basic label-container"/><rect class="label" transform="translate(984.344 913)"/></g><g id="flowchart-Push-7" class="node default"><path d="M966.407 1026h169.812v54H966.407z" class="basic label-container"/><rect class="label" transform="translate(996.406 1041)"/></g><g id="flowchart-CreatePR-8" class="node default"><path d="M947.86 1130h206.905v78H947.86z" class="basic label-container"/><rect class="label" transform="translate(977.86 1145)"/></g><g id="flowchart-GoMod-25" class="node default"><path d="M43 617h115.125v54H43z" class="basic label-container"/><rect class="label" transform="translate(73 632)"/></g><g id="flowchart-GoFiles-26" class="node default"><path d="M208.125 593h191.359v102h-191.36z" class="basic label-container"/><rect class="label" transform="translate(238.125 608)"/></g><g id="flowchart-ProtoFiles-27" class="node default"><path d="M449.484 617h142.078v54H449.484z" class="basic label-container"/><rect class="label" transform="translate(479.484 632)"/></g><g id="flowchart-ProtocGen-28" class="node default"><path d="M641.563 617h209.75v54h-209.75z" class="basic label-container"/><rect class="label" transform="translate(671.563 632)"/></g></g></g></svg>
</div>

**Diagram: Automated Version Update Workflow**

**Sources:** [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)

---

## Import Path Update Script

The `version.sh` script performs the following operations:

### 1. Validation

The script validates input parameters to ensure they match the expected format:

```
VERSION_REGEX='v[0-9]{1,2}$'  # Must be v{major} format
```

[scripts/version.sh5-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L27)

### 2. Package Name Updates

The script iterates through specific directories and updates all Go and protobuf files:

```
PACKAGE_PREFIX="github.com/Stride-Labs/stride"

for parent_directory in "app" "cmd" "proto" "testutil" "third_party" "utils" "x"; do
    for file in $(find $parent_directory -type f \( -name "*.go" -o -name "*.proto" \)); do 
        # Replace OLD_VERSION with NEW_VERSION in import paths
        sed -i.bak "s|$PACKAGE_PREFIX/$OLD_VERSION|$PACKAGE_PREFIX/$NEW_VERSION|g" $file
    done
done
```

**Updated Files:**

- All `.go` files in: `app/`, `cmd/`, `proto/`, `testutil/`, `third_party/`, `utils/`, `x/`
- All `.proto` files in the same directories
- `go.mod`
- `scripts/protocgen.sh`

[scripts/version.sh34-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L34-L50)

### 3. Protobuf Regeneration

After updating import paths, the script regenerates all protobuf files to ensure consistency:

```
make proto-all
```

[scripts/version.sh57-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L57-L62)

**Sources:** [scripts/version.sh1-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L1-L64)

---

## Changelog Generation

The changelog system automatically categorizes changes as **on-chain** or **off-chain** based on the files modified in each commit.

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-mgp24va7vmn" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-mgp24va7vmn .edge-thickness-normal{stroke-width:1px}#mermaid-mgp24va7vmn .edge-pattern-solid{stroke-dasharray:0}#mermaid-mgp24va7vmn .marker{fill:#999;stroke:#999}#mermaid-mgp24va7vmn .marker.cross{stroke:#999}#mermaid-mgp24va7vmn .label,#mermaid-mgp24va7vmn svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-mgp24va7vmn svg{font-size:16px}#mermaid-mgp24va7vmn .label{color:#333}#mermaid-mgp24va7vmn .node circle,#mermaid-mgp24va7vmn .node path,#mermaid-mgp24va7vmn .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-mgp24va7vmn .node .label{text-align:center}#mermaid-mgp24va7vmn .flowchart-link{stroke:#999;fill:none}#mermaid-mgp24va7vmn :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-mgp24va7vmn_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mgp24va7vmn_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mgp24va7vmn_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mgp24va7vmn_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mgp24va7vmn_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-mgp24va7vmn_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph0" d="M67.141 464h570.781v614.219H67.141z" class="cluster" data-look="classic" style="fill:#f8f8f8;stroke:#ddd;stroke-width:1px"/></g><g class="edgePaths"><path id="L_Trigger_Input_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 86v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Trigger_Input_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5Ijo4Nn0seyJ4IjozNTcuNTMxMjUsInkiOjExMX0seyJ4IjozNTcuNTMxMjUsInkiOjEzNn1d"/><path id="L_Input_GitLog_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 286v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Input_GitLog_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5IjoyODZ9LHsieCI6MzU3LjUzMTI1LCJ5IjozMTF9LHsieCI6MzU3LjUzMTI1LCJ5IjozMzZ9XQ=="/><path id="L_GitLog_ParseCommit_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 414v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GitLog_ParseCommit_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5Ijo0MTR9LHsieCI6MzU3LjUzMTI1LCJ5Ijo0Mzl9LHsieCI6MzU3LjUzMTI1LCJ5Ijo0NjR9LHsieCI6MzU3LjUzMTI1LCJ5Ijo0ODl9XQ=="/><path id="L_ParseCommit_CheckFiles_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 615v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ParseCommit_CheckFiles_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5Ijo2MTV9LHsieCI6MzU3LjUzMTI1LCJ5Ijo2NDB9LHsieCI6MzU3LjUzMTI1LCJ5Ijo2NjV9XQ=="/><path id="L_CheckFiles_Categorize_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 743v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckFiles_Categorize_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5Ijo3NDN9LHsieCI6MzU3LjUzMTI1LCJ5Ijo3Njh9LHsieCI6MzU3LjUzMTI1LCJ5Ijo3OTN9XQ=="/><path id="L_Categorize_OnChain_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M286.269 981.956 266.84 998c-19.429 16.044-58.287 48.131-77.716 70.342s-19.429 34.543-19.429 46.21v33.667" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Categorize_OnChain_0" data-points="W3sieCI6Mjg2LjI2ODUyODEwMjcxNzcsInkiOjk4MS45NTYwMjgxMDI3MTc3fSx7IngiOjE2OS42OTUzMTI1LCJ5IjoxMDc4LjIxODc1fSx7IngiOjE2OS42OTUzMTI1LCJ5IjoxMTE1LjIxODc1fSx7IngiOjE2OS42OTUzMTI1LCJ5IjoxMTUyLjIxODc1fV0="/><path id="L_Categorize_OffChain_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M428.794 981.956 448.223 998c19.429 16.044 58.286 48.131 77.715 70.342s19.429 34.543 19.429 46.21v33.667" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Categorize_OffChain_0" data-points="W3sieCI6NDI4Ljc5Mzk3MTg5NzI4MjMsInkiOjk4MS45NTYwMjgxMDI3MTc3fSx7IngiOjU0NS4zNjcxODc1LCJ5IjoxMDc4LjIxODc1fSx7IngiOjU0NS4zNjcxODc1LCJ5IjoxMTE1LjIxODc1fSx7IngiOjU0NS4zNjcxODc1LCJ5IjoxMTUyLjIxODc1fV0="/><path id="L_OnChain_BuildTemp_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M169.695 1230.219v4.166c0 4.167 0 12.5 11.598 20.619s34.794 16.021 46.392 19.973l11.597 3.952" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OnChain_BuildTemp_0" data-points="W3sieCI6MTY5LjY5NTMxMjUsInkiOjEyMzAuMjE4NzV9LHsieCI6MTY5LjY5NTMxMjUsInkiOjEyNTUuMjE4NzV9LHsieCI6MjQzLjA2ODcyNTU4NTkzNzUsInkiOjEyODAuMjE4NzV9XQ=="/><path id="L_OffChain_BuildTemp_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M545.367 1230.219v4.166c0 4.167 0 12.5-11.598 20.619s-34.793 16.021-46.391 19.973l-11.598 3.952" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OffChain_BuildTemp_0" data-points="W3sieCI6NTQ1LjM2NzE4NzUsInkiOjEyMzAuMjE4NzV9LHsieCI6NTQ1LjM2NzE4NzUsInkiOjEyNTUuMjE4NzV9LHsieCI6NDcxLjk5Mzc3NDQxNDA2MjUsInkiOjEyODAuMjE4NzV9XQ=="/><path id="L_BuildTemp_Insert_0" marker-end="url(#mermaid-mgp24va7vmn_flowchart-v2-pointEnd)" d="M357.531 1358.219v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BuildTemp_Insert_0" data-points="W3sieCI6MzU3LjUzMTI1LCJ5IjoxMzU4LjIxODc1fSx7IngiOjM1Ny41MzEyNSwieSI6MTM4My4yMTg3NX0seyJ4IjozNTcuNTMxMjUsInkiOjE0MDguMjE4NzV9XQ=="/></g><g class="nodes"><g id="flowchart-Trigger-0" class="node default"><path d="M254.914 8h205.234v78H254.914z" class="basic label-container"/><rect class="label" transform="translate(284.914 23)"/></g><g id="flowchart-Input-1" class="node default"><path d="M227.531 136h260v150h-260z" class="basic label-container"/><rect class="label" transform="translate(257.531 151)"/></g><g id="flowchart-GitLog-2" class="node default"><path d="M254.5 336h206.063v78H254.5z" class="basic label-container"/><rect class="label" transform="translate(284.5 351)"/></g><g id="flowchart-ParseCommit-3" class="node default"><path d="M250.86 489h213.343v126H250.86z" class="basic label-container"/><rect class="label" transform="translate(280.86 504)"/></g><g id="flowchart-CheckFiles-4" class="node default"><path d="M253.742 665H461.32v78H253.742z" class="basic label-container"/><rect class="label" transform="translate(283.742 680)"/></g><g id="flowchart-Categorize-5" class="node default"><path d="m130.11 0 130.109-130.11-130.11-130.109L0-130.109z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(227.922 1053.219)"/><rect class="label" transform="translate(278.422 887.11)"/></g><g id="flowchart-OnChain-6" class="node default"><path d="M8 1152.219h323.391v78H8.001z" class="basic label-container"/><rect class="label" transform="translate(38 1167.219)"/></g><g id="flowchart-OffChain-7" class="node default"><path d="M381.39 1152.219h327.953v78H381.39z" class="basic label-container"/><rect class="label" transform="translate(411.39 1167.219)"/></g><g id="flowchart-BuildTemp-8" class="node default"><path d="M215.961 1280.219h283.141v78h-283.14z" class="basic label-container"/><rect class="label" transform="translate(245.96 1295.219)"/></g><g id="flowchart-Insert-9" class="node default"><path d="M227.531 1408.219h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(257.531 1423.219)"/></g></g></g></svg>
</div>

**Diagram: Changelog Generation Flow**

**Sources:** [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)

---

## On-Chain vs Off-Chain Classification

The changelog script uses file pattern matching to determine if a commit affects on-chain behavior:

### On-Chain Criteria

A commit is classified as **on-chain** if it modifies any Go files matching these patterns:

```
GO_FILES='^x/.*\.go$|^app/.*\.go$'
TEST_FILES='.*_test\.go$'

# On-chain = files matching GO_FILES but NOT matching TEST_FILES
```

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

```
## <FileRef file-url="https://github.com/moonyandfriends/stride/blob/fec6f9e4/v31.0.0" undefined  file-path="v31.0.0">Hii</FileRef> - 2025-12-17

### On-Chain changes

1. Updated celestia unbonding period in staketia (<FileRef file-url="https://github.com/moonyandfriends/stride/blob/fec6f9e4/#1473" undefined  file-path="#1473">Hii</FileRef>)

### Off-Chain changes

1. Localstride v2 (<FileRef file-url="https://github.com/moonyandfriends/stride/blob/fec6f9e4/#1463" undefined  file-path="#1463">Hii</FileRef>)
```

The script extracts PR numbers from commit titles and converts them to hyperlinks automatically.

[scripts/changelog.sh78-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L78-L109)

**Sources:** [scripts/changelog.sh44-109](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L44-L109) [CHANGELOG.md1-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L1-L43)

---

## GitHub Actions Automation

### Version Update Workflow

The version workflow automates the import path update process:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-bnx2inb5a1" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-bnx2inb5a1 .edge-thickness-normal{stroke-width:1px}#mermaid-bnx2inb5a1 .edge-pattern-solid{stroke-dasharray:0}#mermaid-bnx2inb5a1 .edge-pattern-dotted{stroke-dasharray:2}#mermaid-bnx2inb5a1 .marker{fill:#999;stroke:#999}#mermaid-bnx2inb5a1 .marker.cross{stroke:#999}#mermaid-bnx2inb5a1 .label,#mermaid-bnx2inb5a1 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-bnx2inb5a1 svg{font-size:16px}#mermaid-bnx2inb5a1 .label{color:#333}#mermaid-bnx2inb5a1 .node circle,#mermaid-bnx2inb5a1 .node path,#mermaid-bnx2inb5a1 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-bnx2inb5a1 .node .label{text-align:center}#mermaid-bnx2inb5a1 .flowchart-link{stroke:#999;fill:none}#mermaid-bnx2inb5a1 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-bnx2inb5a1_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bnx2inb5a1_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bnx2inb5a1_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bnx2inb5a1_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bnx2inb5a1_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-bnx2inb5a1_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="Authentication" d="M1778.906 8h247.313v178h-247.313z" class="cluster" data-look="classic" style="fill:#f8f8f8;stroke:#ddd;stroke-width:1px"/></g><g class="edgePaths"><path id="L_Dispatch_GetInputs_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M202.719 102h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Dispatch_GetInputs_0" data-points="W3sieCI6MjAyLjcxODc1LCJ5IjoxMDJ9LHsieCI6MjI3LjcxODc1LCJ5IjoxMDJ9LHsieCI6MjUyLjcxODc1LCJ5IjoxMDJ9XQ=="/><path id="L_GetInputs_Checkout_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M406.797 102h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetInputs_Checkout_0" data-points="W3sieCI6NDA2Ljc5Njg3NSwieSI6MTAyfSx7IngiOjQzMS43OTY4NzUsInkiOjEwMn0seyJ4Ijo0NTYuNzk2ODc1LCJ5IjoxMDJ9XQ=="/><path id="L_Checkout_CreateBranch_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M679.906 102h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Checkout_CreateBranch_0" data-points="W3sieCI6Njc5LjkwNjI1LCJ5IjoxMDJ9LHsieCI6NzA0LjkwNjI1LCJ5IjoxMDJ9LHsieCI6NzI5LjkwNjI1LCJ5IjoxMDJ9XQ=="/><path id="L_CreateBranch_RunScript_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M989.906 102h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateBranch_RunScript_0" data-points="W3sieCI6OTg5LjkwNjI1LCJ5IjoxMDJ9LHsieCI6MTAxNC45MDYyNSwieSI6MTAyfSx7IngiOjEwMzkuOTA2MjUsInkiOjEwMn1d"/><path id="L_RunScript_Push_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M1237.047 102h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunScript_Push_0" data-points="W3sieCI6MTIzNy4wNDY4NzUsInkiOjEwMn0seyJ4IjoxMjYyLjA0Njg3NSwieSI6MTAyfSx7IngiOjEyODcuMDQ2ODc1LCJ5IjoxMDJ9XQ=="/><path id="L_Push_CreatePR_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="m1452.155 129 4.951 1.667c4.95 1.666 14.852 5 23.303 6.666 8.45 1.667 15.45 1.667 18.95 1.667h3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Push_CreatePR_0" data-points="W3sieCI6MTQ1Mi4xNTQ5ODMxMDgxMDgxLCJ5IjoxMjl9LHsieCI6MTQ4MS44NTkzNzUsInkiOjEzOX0seyJ4IjoxNTA2Ljg1OTM3NSwieSI6MTM5fV0="/><path id="L_Push_Token_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="m1452.155 75 4.951-1.667c4.95-1.666 14.852-5 39.437-6.666S1560.396 65 1602.701 65h117.519c29.874 0 44.28 0 55.011 1.056 10.731 1.055 17.787 3.167 21.315 4.222l3.528 1.056" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Push_Token_0" data-points="W3sieCI6MTQ1Mi4xNTQ5ODMxMDgxMDgxLCJ5Ijo3NX0seyJ4IjoxNDgxLjg1OTM3NSwieSI6NjV9LHsieCI6MTU5OS42NjQwNjI1LCJ5Ijo2NX0seyJ4IjoxNzM1LjY4NzUsInkiOjY1fSx7IngiOjE3NzguOTA2MjUsInkiOjY1fSx7IngiOjE4MDMuOTA2MjUsInkiOjcyLjQ4MDQxNDQ1NTM5NTV9XQ=="/><path id="L_CreatePR_Token_0" marker-end="url(#mermaid-bnx2inb5a1_flowchart-v2-pointEnd)" d="M1692.469 139h43.219c14.406 0 28.812 0 39.543-1.056 10.731-1.055 17.787-3.167 21.315-4.222l3.528-1.056" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreatePR_Token_0" data-points="W3sieCI6MTY5Mi40Njg3NSwieSI6MTM5fSx7IngiOjE3MzUuNjg3NSwieSI6MTM5fSx7IngiOjE3NzguOTA2MjUsInkiOjEzOX0seyJ4IjoxODAzLjkwNjI1LCJ5IjoxMzEuNTE5NTg1NTQ0NjA0NX1d"/></g><g class="nodes"><g id="flowchart-Dispatch-0" class="node default"><path d="M8 63h194.72v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 78)"/></g><g id="flowchart-GetInputs-1" class="node default"><path d="M252.719 51h154.078v102H252.719z" class="basic label-container"/><rect class="label" transform="translate(282.719 66)"/></g><g id="flowchart-Checkout-2" class="node default"><path d="M456.797 75h223.109v54h-223.11z" class="basic label-container"/><rect class="label" transform="translate(486.797 90)"/></g><g id="flowchart-CreateBranch-3" class="node default"><path d="M729.906 51h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(759.906 66)"/></g><g id="flowchart-RunScript-4" class="node default"><path d="M1039.907 63h197.14v78h-197.14z" class="basic label-container"/><rect class="label" transform="translate(1069.906 78)"/></g><g id="flowchart-Push-5" class="node default"><path d="M1287.047 75h169.813v54h-169.813z" class="basic label-container"/><rect class="label" transform="translate(1317.047 90)"/></g><g id="flowchart-CreatePR-6" class="node default"><path d="M1506.86 112h185.608v54H1506.86z" class="basic label-container"/><rect class="label" transform="translate(1536.86 127)"/></g><g id="flowchart-Token-19" class="node default"><path d="M1803.907 63h197.313v78h-197.313z" class="basic label-container"/><rect class="label" transform="translate(1833.906 78)"/></g></g></g></svg>
</div>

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

```
- name: Check Push Success
  if: ${{ steps.push.outcome == 'failure' }}
  run: |
    echo "Push failed. The token might be expired..."
    echo "The token can be found in the 'dev-stride' account..."
```

[.github/workflows/version.yml52-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml#L52-L71) [.github/workflows/changelog.yml62-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml#L62-L81)

**Sources:** [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml) [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)

---

## Integration with Upgrade System

Version management is the first step in the release process, followed by upgrade handler creation:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-361mdkgtm1t" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-361mdkgtm1t .edge-thickness-normal{stroke-width:1px}#mermaid-361mdkgtm1t .edge-pattern-solid{stroke-dasharray:0}#mermaid-361mdkgtm1t .marker{fill:#999;stroke:#999}#mermaid-361mdkgtm1t .marker.cross{stroke:#999}#mermaid-361mdkgtm1t .label,#mermaid-361mdkgtm1t svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-361mdkgtm1t svg{font-size:16px}#mermaid-361mdkgtm1t .label{color:#333}#mermaid-361mdkgtm1t .node circle,#mermaid-361mdkgtm1t .node path,#mermaid-361mdkgtm1t .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-361mdkgtm1t .node .label{text-align:center}#mermaid-361mdkgtm1t .flowchart-link{stroke:#999;fill:none}#mermaid-361mdkgtm1t .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-361mdkgtm1t :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-361mdkgtm1t_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-361mdkgtm1t_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-361mdkgtm1t_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-361mdkgtm1t_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-361mdkgtm1t_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-361mdkgtm1t_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph4" d="M21.117 1872h330v336h-330z" class="cluster" data-look="classic"/><path id="subGraph3" d="M21.117 1566h330v256h-330z" class="cluster" data-look="classic"/><path id="subGraph2" d="M21.117 1108h330v408h-330z" class="cluster" data-look="classic"/><path id="subGraph1" d="M8 650h356.234v408H8z" class="cluster" data-look="classic"/><path id="subGraph0" d="M32.375 112h307.484v488H32.375z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_Start_V1_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 62v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Start_V1_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjYyfSx7IngiOjE4Ni4xMTcxODc1LCJ5Ijo4N30seyJ4IjoxODYuMTE3MTg3NSwieSI6MTEyfSx7IngiOjE4Ni4xMTcxODc1LCJ5IjoxMzd9XQ=="/><path id="L_V1_V2_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 215v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_V1_V2_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjIxNX0seyJ4IjoxODYuMTE3MTg3NSwieSI6MjQwfSx7IngiOjE4Ni4xMTcxODc1LCJ5IjoyNjV9XQ=="/><path id="L_V2_V3_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 343v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_V2_V3_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjM0M30seyJ4IjoxODYuMTE3MTg3NSwieSI6MzY4fSx7IngiOjE4Ni4xMTcxODc1LCJ5IjozOTN9XQ=="/><path id="L_V3_V4_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 447v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_V3_V4_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjQ0N30seyJ4IjoxODYuMTE3MTg3NSwieSI6NDcyfSx7IngiOjE4Ni4xMTcxODc1LCJ5Ijo0OTd9XQ=="/><path id="L_V4_U1_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 575v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_V4_U1_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjU3NX0seyJ4IjoxODYuMTE3MTg3NSwieSI6NjAwfSx7IngiOjE4Ni4xMTcxODc1LCJ5Ijo2MjV9LHsieCI6MTg2LjExNzE4NzUsInkiOjY1MH0seyJ4IjoxODYuMTE3MTg3NSwieSI6Njc1fV0="/><path id="L_U1_U2_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 753v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_U1_U2_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjc1M30seyJ4IjoxODYuMTE3MTg3NSwieSI6Nzc4fSx7IngiOjE4Ni4xMTcxODc1LCJ5Ijo4MDN9XQ=="/><path id="L_U2_U3_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 905v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_U2_U3_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjkwNX0seyJ4IjoxODYuMTE3MTg3NSwieSI6OTMwfSx7IngiOjE4Ni4xMTcxODc1LCJ5Ijo5NTV9XQ=="/><path id="L_U3_C1_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1033v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_U3_C1_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjEwMzN9LHsieCI6MTg2LjExNzE4NzUsInkiOjEwNTh9LHsieCI6MTg2LjExNzE4NzUsInkiOjEwODN9LHsieCI6MTg2LjExNzE4NzUsInkiOjExMDh9LHsieCI6MTg2LjExNzE4NzUsInkiOjExMzN9XQ=="/><path id="L_C1_C2_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1235v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_C1_C2_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjEyMzV9LHsieCI6MTg2LjExNzE4NzUsInkiOjEyNjB9LHsieCI6MTg2LjExNzE4NzUsInkiOjEyODV9XQ=="/><path id="L_C2_C3_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1363v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_C2_C3_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjEzNjN9LHsieCI6MTg2LjExNzE4NzUsInkiOjEzODh9LHsieCI6MTg2LjExNzE4NzUsInkiOjE0MTN9XQ=="/><path id="L_C3_T1_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1491v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_C3_T1_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjE0OTF9LHsieCI6MTg2LjExNzE4NzUsInkiOjE1MTZ9LHsieCI6MTg2LjExNzE4NzUsInkiOjE1NDF9LHsieCI6MTg2LjExNzE4NzUsInkiOjE1NjZ9LHsieCI6MTg2LjExNzE4NzUsInkiOjE1OTF9XQ=="/><path id="L_T1_T2_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1693v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T1_T2_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjE2OTN9LHsieCI6MTg2LjExNzE4NzUsInkiOjE3MTh9LHsieCI6MTg2LjExNzE4NzUsInkiOjE3NDN9XQ=="/><path id="L_T2_D1_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1797v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T2_D1_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjE3OTd9LHsieCI6MTg2LjExNzE4NzUsInkiOjE4MjJ9LHsieCI6MTg2LjExNzE4NzUsInkiOjE4NDd9LHsieCI6MTg2LjExNzE4NzUsInkiOjE4NzJ9LHsieCI6MTg2LjExNzE4NzUsInkiOjE4OTd9XQ=="/><path id="L_D1_D2_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 1975v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_D1_D2_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjE5NzV9LHsieCI6MTg2LjExNzE4NzUsInkiOjIwMDB9LHsieCI6MTg2LjExNzE4NzUsInkiOjIwMjV9XQ=="/><path id="L_D2_D3_0" marker-end="url(#mermaid-361mdkgtm1t_flowchart-v2-pointEnd)" d="M186.117 2079v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_D2_D3_0" data-points="W3sieCI6MTg2LjExNzE4NzUsInkiOjIwNzl9LHsieCI6MTg2LjExNzE4NzUsInkiOjIxMDR9LHsieCI6MTg2LjExNzE4NzUsInkiOjIxMjl9XQ=="/></g><g class="nodes"><g id="flowchart-Start-0" class="node default"><path d="M78.773 8h214.688v54H78.773z" class="basic label-container"/><rect class="label" transform="translate(108.773 23)"/></g><g id="flowchart-V1-1" class="node default"><path d="M67.375 137H304.86v78H67.375z" class="basic label-container"/><rect class="label" transform="translate(97.375 152)"/></g><g id="flowchart-V2-2" class="node default"><path d="M77.351 265h217.531v78H77.352z" class="basic label-container"/><rect class="label" transform="translate(107.352 280)"/></g><g id="flowchart-V3-3" class="node default"><path d="M88.976 393h194.281v54H88.977z" class="basic label-container"/><rect class="label" transform="translate(118.977 408)"/></g><g id="flowchart-V4-4" class="node default"><path d="M90.734 497H281.5v78H90.734z" class="basic label-container"/><rect class="label" transform="translate(120.734 512)"/></g><g id="flowchart-U1-5" class="node default"><path d="M43 675h286.234v78H43z" class="basic label-container"/><rect class="label" transform="translate(73 690)"/></g><g id="flowchart-U2-6" class="node default"><path d="M83.133 803h205.97v102H83.132z" class="basic label-container"/><rect class="label" transform="translate(113.133 818)"/></g><g id="flowchart-U3-7" class="node default"><path d="M94.461 955h183.313v78H94.461z" class="basic label-container"/><rect class="label" transform="translate(124.46 970)"/></g><g id="flowchart-C1-8" class="node default"><path d="M56.117 1133h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(86.117 1148)"/></g><g id="flowchart-C2-9" class="node default"><path d="M79.578 1285h213.078v78H79.578z" class="basic label-container"/><rect class="label" transform="translate(109.578 1300)"/></g><g id="flowchart-C3-10" class="node default"><path d="M97.812 1413h176.61v78H97.811z" class="basic label-container"/><rect class="label" transform="translate(127.813 1428)"/></g><g id="flowchart-T1-11" class="node default"><path d="M56.117 1591h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(86.117 1606)"/></g><g id="flowchart-T2-12" class="node default"><path d="M86.937 1743h198.36v54H86.936z" class="basic label-container"/><rect class="label" transform="translate(116.938 1758)"/></g><g id="flowchart-D1-13" class="node default"><path d="M56.117 1897h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(86.117 1912)"/></g><g id="flowchart-D2-14" class="node default"><path d="M90.094 2025h192.047v54H90.094z" class="basic label-container"/><rect class="label" transform="translate(120.094 2040)"/></g><g id="flowchart-D3-15" class="node default"><path d="M68.812 2129h234.61v54H68.811z" class="basic label-container"/><rect class="label" transform="translate(98.813 2144)"/></g></g></g></svg>
</div>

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

```
var (
    UpgradeName = "v25"
    // ... other upgrade constants
)
```

[app/upgrades/v25/upgrades.go23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L23-L23) [app/upgrades/v24/upgrades.go18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L18-L18)

**Patch releases** (e.g., v26.0.1, v26.0.2) typically do not require on-chain upgrades and are handled through binary updates without governance proposals.

**Sources:** [app/upgrades/v25/upgrades.go23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L23-L23) [app/upgrades/v24/upgrades.go18](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L18-L18) [CHANGELOG.md106-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L106-L118)

---

## Changelog Insertion Mechanism

The changelog script uses a template marker to insert new version entries:

```
<!-- GH ACTIONS TEMPLATE - INSERT NEW VERSION HERE -->
```

The script builds a temporary changelog file and inserts it after this marker:

```
MAIN_CHANGELOG_INSERT_STATEMENT="<!-- GH ACTIONS TEMPLATE - INSERT NEW VERSION HERE -->"

sed -i -e "/$MAIN_CHANGELOG_INSERT_STATEMENT/r $TEMP_MAIN_CHANGELOG" $MAIN_CHANGELOG
```

This ensures new versions are always added at the top of the changelog, maintaining reverse chronological order.

[scripts/changelog.sh42-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L42-L113) [CHANGELOG.md43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L43-L43)

**Sources:** [scripts/changelog.sh42-113](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L42-L113) [CHANGELOG.md43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L43-L43)

---

## Version Validation

Both scripts include validation to prevent errors:

### Version Format Validation

```
# version.sh validates major version only (e.g., v8, v9)
VERSION_REGEX='v[0-9]{1,2}$'

# changelog.sh validates full semantic version (e.g., v8.0.0, v9.0.0)
VERSION_REGEX='v[0-9]{1,2}\.[0-9]{1}\.[0-9]{1}$'
```

[scripts/version.sh5-27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L5-L27) [scripts/changelog.sh5-26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L5-L26)

### Working Directory Check

The version script ensures it's run from the project root:

```
if [ "$(basename "$PWD")" != "stride" ]; then
    echo "The script must be run from the project home directory. Exiting..."
    exit 1
fi
```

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

```
rm -f $TEMP_COMMITS
rm -f $TEMP_MAIN_CHANGELOG
rm -f $TEMP_ON_CHAIN_CHANGELOG
rm -f $TEMP_OFF_CHAIN_CHANGELOG
```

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

```
export OLD_VERSION=v30
export NEW_VERSION=v31
```

### 2. Run Version Script

```
./scripts/version.sh
```

This creates two commits:

- `"updated package from v30 -> v31"`
- `"generated protos"`

### 3. Set Changelog Variables

```
export OLD_VERSION=v30.0.0
export NEW_VERSION=v31.0.0
```

### 4. Run Changelog Script

```
./scripts/changelog.sh
```

### 5. Review and Commit

```
git add CHANGELOG.md
git commit -m "updated changelog"
```

**Sources:** [scripts/version.sh8-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh#L8-L15) [scripts/changelog.sh8-15](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh#L8-L15)

---

## Protobuf Generation Integration

The version update process includes protobuf regeneration to ensure all generated Go code uses the new import paths:

```
make proto-all
```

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
