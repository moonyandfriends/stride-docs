# Testing Upgrades

Relevant source files

- [.github/workflows/changelog.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/changelog.yml)
- [.github/workflows/version.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/.github/workflows/version.yml)
- [CHANGELOG.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md)
- [Makefile](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile)
- [app/upgrades/v24/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go)
- [app/upgrades/v24/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go)
- [app/upgrades/v25/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go)
- [app/upgrades/v25/upgrades\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go)
- [app/upgrades/v25/validators.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/validators.go)
- [app/upgrades/v26/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v26/upgrades.go)
- [app/upgrades/v5/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go)
- [app/upgrades/v6/upgrades.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v6/upgrades.go)
- [dockernet/upgrades/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md)
- [dockernet/upgrades/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh)
- [integration-tests/network/scripts/propose\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/propose_upgrade.sh)
- [integration-tests/network/scripts/upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/integration-tests/network/scripts/upgrade.sh)
- [scripts/changelog.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/changelog.sh)
- [scripts/version.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/scripts/version.sh)
- [testutil/localstride/README.md](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md)
- [testutil/localstride/localnet/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/localnet/scripts/start.sh)
- [testutil/localstride/state-export/docker-compose.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml)
- [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py)
- [testutil/localstride/state-export/scripts/setup\_node.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh)
- [testutil/localstride/state-export/scripts/start.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh)
- [testutil/localstride/state-export/scripts/submit\_upgrade.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh)
- [testutil/localstride/state-export/scripts/testnetify.py](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py)
- [testutil/localstride/state-export/scripts/update\_peers.sh](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh)

## Purpose and Scope

This document describes the complete workflow for testing blockchain upgrades before deploying them to mainnet. It covers the testing infrastructure, processes, and validation techniques used to ensure upgrades execute successfully and produce the expected state changes.

For information about the upgrade system architecture, see [Upgrade System](/7-1-upgrade-system). For guidance on writing upgrade handlers, see [Writing Upgrade Handlers](/7-2-writing-upgrade-handlers). For version management automation, see [Version Management](/7-4-version-management).

## Overview of Testing Environments

Stride provides two primary environments for testing upgrades:

| Environment | Use Case | State Source | Chains Involved |
| --- | --- | --- | --- |
| **LocalStride State-Export** | Production-like upgrade testing | Mainnet state export | Stride only |
| **DockerNet** | Multi-chain integration testing | Clean genesis | Stride + 6 host chains |

LocalStride State-Export is the primary method for validating upgrades because it tests against real mainnet state, catching edge cases that may not exist in synthetic test data. DockerNet is used for testing cross-chain functionality and integration tests.

**Sources:** [testutil/localstride/README.md1-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L1-L320) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

## LocalStride State-Export Testing

### Architecture

LocalStride State-Export creates a testnet by forking mainnet state and modifying it to run locally with a single validator controlled by the developer.

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-svv4r63rger" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-svv4r63rger .edge-thickness-normal{stroke-width:1px}#mermaid-svv4r63rger .edge-pattern-solid{stroke-dasharray:0}#mermaid-svv4r63rger .marker{fill:#999;stroke:#999}#mermaid-svv4r63rger .marker.cross{stroke:#999}#mermaid-svv4r63rger .label,#mermaid-svv4r63rger svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-svv4r63rger svg{font-size:16px}#mermaid-svv4r63rger .label{color:#333}#mermaid-svv4r63rger .node circle,#mermaid-svv4r63rger .node path,#mermaid-svv4r63rger .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-svv4r63rger .node .label{text-align:center}#mermaid-svv4r63rger .flowchart-link{stroke:#999;fill:none}#mermaid-svv4r63rger .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-svv4r63rger :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-svv4r63rger_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-svv4r63rger_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-svv4r63rger_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-svv4r63rger_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-svv4r63rger_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-svv4r63rger_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph4" d="M458.785 1456h493.531v232H458.785z" class="cluster" data-look="classic"/><path id="subGraph3" d="M412.703 869h598.008v537H412.703z" class="cluster" data-look="classic"/><path id="subGraph2" d="M8 692h384.703v305H8z" class="cluster" data-look="classic"/><path id="subGraph1" d="M14.25 362h330.164v280H14.25z" class="cluster" data-look="classic"/><path id="subGraph0" d="M72.664 8h255.375v304H72.664z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_MainnetNode_StateExport_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M200.352 111v94" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MainnetNode_StateExport_0" data-points="W3sieCI6MjAwLjM1MTU2MjUsInkiOjExMX0seyJ4IjoyMDAuMzUxNTYyNSwieSI6MTYwfSx7IngiOjIwMC4zNTE1NjI1LCJ5IjoyMDl9XQ=="/><path id="L_StateExport_Testnetify_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M200.352 287v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StateExport_Testnetify_0" data-points="W3sieCI6MjAwLjM1MTU2MjUsInkiOjI4N30seyJ4IjoyMDAuMzUxNTYyNSwieSI6MzEyfSx7IngiOjIwMC4zNTE1NjI1LCJ5IjozMzd9LHsieCI6MjAwLjM1MTU2MjUsInkiOjM2Mn0seyJ4IjoyMDAuMzUxNTYyNSwieSI6Mzg3fV0="/><path id="L_Testnetify_ModifiedGenesis_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M200.352 441v118" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Testnetify_ModifiedGenesis_0" data-points="W3sieCI6MjAwLjM1MTU2MjUsInkiOjQ0MX0seyJ4IjoyMDAuMzUxNTYyNSwieSI6NTAyfSx7IngiOjIwMC4zNTE1NjI1LCJ5Ijo1NjN9XQ=="/><path id="L_ModifiedGenesis_Stride1_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="m233.643 617 5.138 4.167c5.137 4.166 15.413 12.5 20.55 20.833s5.138 16.667 5.138 25v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ModifiedGenesis_Stride1_0" data-points="W3sieCI6MjMzLjY0MzE3OTA4NjUzODQ1LCJ5Ijo2MTd9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo2NDJ9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo2Njd9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo2OTJ9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo3MTd9XQ=="/><path id="L_ModifiedGenesis_Stride2_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="m150.424 617-7.705 4.167c-7.704 4.166-23.114 12.5-30.819 20.833s-7.705 16.667-7.705 25v158.5c0 18.833 0 31.167 1.788 40.904 1.787 9.737 5.362 16.878 7.15 20.449l1.787 3.57" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ModifiedGenesis_Stride2_0" data-points="W3sieCI6MTUwLjQyNDI3ODg0NjE1Mzg0LCJ5Ijo2MTd9LHsieCI6MTA0LjE5NTMxMjUsInkiOjY0Mn0seyJ4IjoxMDQuMTk1MzEyNSwieSI6NjY3fSx7IngiOjEwNC4xOTUzMTI1LCJ5Ijo2OTJ9LHsieCI6MTA0LjE5NTMxMjUsInkiOjc1Nn0seyJ4IjoxMDQuMTk1MzEyNSwieSI6ODMyfSx7IngiOjEwNC4xOTUzMTI1LCJ5Ijo4Njl9LHsieCI6MTE2LjcxMDU3MTI4OTA2MjUsInkiOjg5NH1d"/><path id="L_Stride1_Stride2_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" marker-start="url(#mermaid-svv4r63rger_flowchart-v2-pointStart)" d="m211.987 797.48-7.279 5.754c-7.279 5.753-21.837 17.259-29.116 29.179s-7.279 24.254-9.069 33.991-5.369 16.879-7.159 20.449l-1.79 3.571" class="edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Stride1_Stride2_0" data-points="W3sieCI6MjE1LjEyNTQxMTE4NDIxMDUyLCJ5Ijo3OTV9LHsieCI6MTY4LjMxMjUsInkiOjgzMn0seyJ4IjoxNjguMzEyNSwieSI6ODY5fSx7IngiOjE1NS43ODE5ODI0MjE4NzUsInkiOjg5NH1d" style="stroke-dasharray:2"/><path id="L_Stride1_BeforeExport_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M264.469 795v138c0 21.333 0 42.667 50.655 57.5s151.965 23.167 202.619 38c50.655 14.833 50.655 36.167 50.655 57.5v237" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Stride1_BeforeExport_0" data-points="W3sieCI6MjY0LjQ2ODc1LCJ5Ijo3OTV9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo4MzJ9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo4Njl9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo5MzN9LHsieCI6MjY0LjQ2ODc1LCJ5Ijo5OTd9LHsieCI6NTY4LjM5ODQzNzUsInkiOjEwMjJ9LHsieCI6NTY4LjM5ODQzNzUsInkiOjEwODZ9LHsieCI6NTY4LjM5ODQzNzUsInkiOjExNTB9LHsieCI6NTY4LjM5ODQzNzUsInkiOjEyMTR9LHsieCI6NTY4LjM5ODQzNzUsInkiOjEyOTB9LHsieCI6NTY4LjM5ODQzNzUsInkiOjEzMjd9XQ=="/><path id="L_Stride1_UpgradeProposal_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="m297.371 795 5.202 6.167c5.203 6.166 15.608 18.5 20.81 30.833 5.203 12.333 5.203 24.667 71.393 38.916s198.569 30.414 264.759 38.496l66.19 8.083" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Stride1_UpgradeProposal_0" data-points="W3sieCI6Mjk3LjM3MDk5MDk1Mzk0NzQsInkiOjc5NX0seyJ4IjozMjguNTg1OTM3NSwieSI6ODMyfSx7IngiOjMyOC41ODU5Mzc1LCJ5Ijo4Njl9LHsieCI6NzI5LjY5NTMxMjUsInkiOjkxNy45Nzk1MDQyMjU4NTZ9XQ=="/><path id="L_UpgradeProposal_UpgradeHeight_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M852.703 972v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeProposal_UpgradeHeight_0" data-points="W3sieCI6ODUyLjcwMzEyNSwieSI6OTcyfSx7IngiOjg1Mi43MDMxMjUsInkiOjk5N30seyJ4Ijo4NTIuNzAzMTI1LCJ5IjoxMDIyfSx7IngiOjg1Mi43MDMxMjUsInkiOjEwNDd9XQ=="/><path id="L_UpgradeHeight_NewBinary_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M852.703 1125v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeHeight_NewBinary_0" data-points="W3sieCI6ODUyLjcwMzEyNSwieSI6MTEyNX0seyJ4Ijo4NTIuNzAzMTI1LCJ5IjoxMTUwfSx7IngiOjg1Mi43MDMxMjUsInkiOjExNzV9XQ=="/><path id="L_NewBinary_AfterExport_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M852.703 1253v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_NewBinary_AfterExport_0" data-points="W3sieCI6ODUyLjcwMzEyNSwieSI6MTI1M30seyJ4Ijo4NTIuNzAzMTI1LCJ5IjoxMjkwfSx7IngiOjg1Mi43MDMxMjUsInkiOjEzMjd9XQ=="/><path id="L_BeforeExport_CompareScript_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M568.398 1381v50c0 8.333 0 16.667 10.765 24.771 10.764 8.104 32.293 15.98 43.057 19.917l10.764 3.938" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeExport_CompareScript_0" data-points="W3sieCI6NTY4LjM5ODQzNzUsInkiOjEzODF9LHsieCI6NTY4LjM5ODQzNzUsInkiOjE0MDZ9LHsieCI6NTY4LjM5ODQzNzUsInkiOjE0MzF9LHsieCI6NTY4LjM5ODQzNzUsInkiOjE0NTZ9LHsieCI6NjM2Ljc0MDkxMDQ1NjczMDcsInkiOjE0ODF9XQ=="/><path id="L_AfterExport_CompareScript_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M852.703 1381v50c0 8.333 0 16.667-10.764 24.771-10.765 8.104-32.293 15.98-43.057 19.917l-10.765 3.938" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AfterExport_CompareScript_0" data-points="W3sieCI6ODUyLjcwMzEyNSwieSI6MTM4MX0seyJ4Ijo4NTIuNzAzMTI1LCJ5IjoxNDA2fSx7IngiOjg1Mi43MDMxMjUsInkiOjE0MzF9LHsieCI6ODUyLjcwMzEyNSwieSI6MTQ1Nn0seyJ4Ijo3ODQuMzYwNjUyMDQzMjY5MywieSI6MTQ4MX1d"/><path id="L_CompareScript_DiffReport_0" marker-end="url(#mermaid-svv4r63rger_flowchart-v2-pointEnd)" d="M710.551 1535v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CompareScript_DiffReport_0" data-points="W3sieCI6NzEwLjU1MDc4MTI1LCJ5IjoxNTM1fSx7IngiOjcxMC41NTA3ODEyNSwieSI6MTU3Mn0seyJ4Ijo3MTAuNTUwNzgxMjUsInkiOjE2MDl9XQ=="/></g><g class="nodes"><g id="flowchart-MainnetNode-0" class="node default"><path d="M115.829 33h169.047v78H115.829z" class="basic label-container"/><rect class="label" transform="translate(145.828 48)"/></g><g id="flowchart-StateExport-1" class="node default"><path d="M107.664 209h185.375v78H107.664z" class="basic label-container"/><rect class="label" transform="translate(137.664 224)"/></g><g id="flowchart-Testnetify-4" class="node default"><path d="M125.688 387h149.328v54H125.688z" class="basic label-container"/><rect class="label" transform="translate(155.688 402)"/></g><g id="flowchart-ModifiedGenesis-5" class="node default"><path d="M95.46 563h209.782v54H95.46z" class="basic label-container"/><rect class="label" transform="translate(125.46 578)"/></g><g id="flowchart-Stride1-10" class="node default"><path d="M171.235 717h186.469v78h-186.47z" class="basic label-container"/><rect class="label" transform="translate(201.234 732)"/></g><g id="flowchart-Stride2-11" class="node default"><path d="M43 894h186.47v78H43z" class="basic label-container"/><rect class="label" transform="translate(73 909)"/></g><g id="flowchart-BeforeExport-18" class="node default"><path d="M447.703 1327h241.391v54h-241.39z" class="basic label-container"/><rect class="label" transform="translate(477.703 1342)"/></g><g id="flowchart-UpgradeProposal-19" class="node default"><path d="M729.695 894h246.016v78H729.695z" class="basic label-container"/><rect class="label" transform="translate(759.695 909)"/></g><g id="flowchart-UpgradeHeight-20" class="node default"><path d="M731.305 1047h242.797v78H731.305z" class="basic label-container"/><rect class="label" transform="translate(761.305 1062)"/></g><g id="flowchart-NewBinary-21" class="node default"><path d="M779.36 1175h146.687v78H779.36z" class="basic label-container"/><rect class="label" transform="translate(809.36 1190)"/></g><g id="flowchart-AfterExport-22" class="node default"><path d="M739.094 1327h227.22v54h-227.22z" class="basic label-container"/><rect class="label" transform="translate(769.094 1342)"/></g><g id="flowchart-CompareScript-33" class="node default"><path d="M566.324 1481h288.453v54H566.324z" class="basic label-container"/><rect class="label" transform="translate(596.324 1496)"/></g><g id="flowchart-DiffReport-39" class="node default"><path d="M619.973 1609h181.156v54H619.973z" class="basic label-container"/><rect class="label" transform="translate(649.973 1624)"/></g></g></g></svg>
</div>

**Sources:** [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387)

### Prerequisites

Before testing an upgrade with state-export, ensure you have:

1. **Mainnet state export**: A JSON export from a mainnet node at the current version
2. **Mainnet binary**: The binary version currently running on mainnet
3. **Upgrade binary**: The new binary with upgrade handler code
4. **Docker and docker-compose**: For running LocalStride containers

The state export process is memory-intensive and should be run on a machine with at least 15GB of RAM allocated to Docker.

**Sources:** [testutil/localstride/README.md77-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L77-L81)

### Step 1: Create Mainnet State Export

State exports must be created from a node running the mainnet version:

```
# 1. SSH into biggie-smalls (or your mainnet node)
cd stride
git fetch --all
git checkout v{MAINNET_VERSION}
make install

# 2. Setup node with snapshots
cd .. 
bash setup_node.sh

# 3. Start node and sync
strided start

# 4. Once synced, stop node and export state
# (Ctrl+C to stop)
strided export > state_export.json
```

This creates `state_export.json` containing the complete blockchain state at the current block height.

**Sources:** [testutil/localstride/README.md180-217](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L180-L217) [testutil/localstride/state-export/scripts/setup\_node.sh1-21](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/setup_node.sh#L1-L21)

### Step 2: Initialize LocalStride State-Export

Copy the state export to the repository and build the Docker environment:

```
# Copy state export to localstride directory
cp state_export.json stride/testutil/localstride/state-export/

# Build Docker image and clean state directories
cd stride
make localnet-state-export-init
```

The `localnet-state-export-init` target performs:

- Builds Docker image with mainnet binary
- Removes existing `~/.stride1/` and `~/.stride2/` directories
- Prepares clean environment for state-export

**Sources:** [Makefile231-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L234) [testutil/localstride/README.md220-237](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L220-L237)

### Step 3: Start and Peer Nodes

Start the LocalStride nodes and configure peering:

```
# Start both nodes (first time runs testnetify.py)
make localnet-state-export-start

# Wait for initialization to complete, then stop
# (Ctrl+C when you see "Please run 'make localnet-state-export-stop && make localnet-state-export-peer'")
make localnet-state-export-stop

# Configure peer connections between nodes
make localnet-state-export-peer

# Start again with peering configured
make localnet-state-export-start
```

On first start, the `start.sh` script detects that no config exists and runs the initialization sequence:

1. Installs Python prerequisites
2. Initializes node with `strided init`
3. Adds validator key from mnemonic
4. Runs `testnetify.py` to transform genesis
5. Edits config files
6. Writes node ID for later peering

**Sources:** [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/update_peers.sh#L1-L28)

### Testnetify Transformations

The `testnetify.py` script performs critical transformations to make mainnet state runnable as a testnet:

| Transformation | Purpose | Details |
| --- | --- | --- |
| **Chain ID** | Distinguish from mainnet | Changes to `localstride` |
| **Validator Replacement** | Single local validator | Replaces "Mendel" validator with your validator |
| **Account Replacement** | Control validator account | Replaces account associated with validator |
| **Voting Period** | Faster governance | Changes to 180s from mainnet default |
| **Epoch Durations** | Faster testing | day: 86400s, stride\_epoch: 21600s |
| **Token Balances** | Ensure validator power | Adds `TOKEN_INCREASE` (1e15) tokens |
| **Bonded Pool Balance** | Maintain consistency | Recalculates from validator states |
| **IBC Pruning** | Optional cleanup | Removes IBC channels/clients if specified |

The script uses a recursive `replace()` function to find and replace values throughout the genesis JSON, including validator addresses, consensus addresses, and public keys.

**Sources:** [testutil/localstride/state-export/scripts/testnetify.py23-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L23-L387)

### Step 4: Take Pre-Upgrade State Export

Before submitting the upgrade, export the state for later comparison:

```
# Export state from first node
strided export --home /home/stride/.stride1 > testutil/localstride/state-export/state_export_before.json
```

This creates a baseline for validating that the upgrade produces expected state changes. Take this export close to the upgrade height and avoid epoch boundaries (every hour on mainnet) to minimize unrelated state changes.

**Sources:** [testutil/localstride/README.md263-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L263-L267)

### Step 5: Submit Upgrade Proposal

Start the network in detached mode and submit the upgrade proposal:

```
# Start in background
make localnet-state-export-startd

# Check current block height
docker logs state-export-stride1-1 --tail 100

# Fix permissions for script execution
make localnet-state-export-perms

# Submit and vote on upgrade
make localnet-state-export-upgrade upgrade_name=v{VERSION}
```

The `submit_upgrade.sh` script performs the complete governance flow:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-21wigklsq7d" aria-roledescription="sequence" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><rect width="166" height="65" x="410" y="1023" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="493" y="1055.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="493" dy="0">Governance Module</tspan></text><rect width="150" height="65" x="210" y="1023" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="285" y="1055.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="285" dy="0">stride1</tspan></text><rect width="160" height="65" y="1023" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="80" y="1055.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="80" dy="0">submit_upgrade.sh</tspan></text><path id="actor2" stroke="#999" stroke-width=".5" d="M493 65v958" class="actor-line 200"/><g id="root-2"><rect width="166" height="65" x="410" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="493" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="493" dy="0">Governance Module</tspan></text></g><path id="actor1" stroke="#999" stroke-width=".5" d="M285 65v958" class="actor-line 200"/><g id="root-1"><rect width="150" height="65" x="210" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="285" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="285" dy="0">stride1</tspan></text></g><path id="actor0" stroke="#999" stroke-width=".5" d="M80 65v958" class="actor-line 200"/><g id="root-0"><rect width="160" height="65" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="80" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="80" dy="0">submit_upgrade.sh</tspan></text></g><style><![CDATA[@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-21wigklsq7d svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px}#mermaid-21wigklsq7d .actor{stroke:#ccc;fill:#fff}#mermaid-21wigklsq7d text.actor>tspan{fill:#333;stroke:none}#mermaid-21wigklsq7d .actor-line{stroke:#ccc}#mermaid-21wigklsq7d .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#999}#mermaid-21wigklsq7d .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#999}#mermaid-21wigklsq7d .labelText>tspan,#mermaid-21wigklsq7d .loopText,#mermaid-21wigklsq7d .messageText{fill:#333;stroke:none}#mermaid-21wigklsq7d .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:#ddd;fill:#ddd}#mermaid-21wigklsq7d .note{stroke:#e6d280;fill:#fff5ad}#mermaid-21wigklsq7d .noteText,#mermaid-21wigklsq7d .noteText>tspan{fill:#333;stroke:none}#mermaid-21wigklsq7d :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif}]]></style><defs><symbol id="computer"><path d="M1 1v6.5h10V1zm9 5.5H2V2h8zm-5.114 3 .233-.5h1.762l.234.5zM12 11H0l1-3h1.052l-.665 2h9.225l-.648-2H11zM9.5 6h-7V2.5h7z"/></symbol></defs><defs><symbol id="database" fill-rule="evenodd" clip-rule="evenodd"><path d="m6.129 0 .128.003.128.002.126.004.126.005.124.006.124.008.123.008.12.009.121.01.12.012.118.012.116.013.116.014.114.016.113.016.111.017.11.018.109.019.106.02.106.02.104.021.102.023.101.023.099.024.097.025.095.026L9.18.4l.091.027.09.028.088.029.086.029.084.03.081.03.08.032.078.032.075.033.037.017.036.016.036.017.035.017.034.018.034.017.034.018.033.017.032.018.032.018.031.018.03.018.03.019.029.018.029.019.027.018.028.02.026.019.026.019.026.019.025.02.024.019.023.02.023.02.022.02.021.02.021.02.02.02.02.02.018.021.018.02.017.021.016.021.016.021.015.021.015.021.013.021.013.021.012.022.012.021.01.022.01.022.01.022.008.021.007.022.007.022.006.022.006.023.004.022.004.022.003.023.002.022v.023L11 1.75v8.523l-.001.022-.002.023-.003.022-.004.023-.004.022-.006.022-.006.022-.006.022-.008.022-.009.022-.009.022-.01.021-.01.022-.012.021-.012.022-.013.021-.013.021-.015.021-.015.021-.016.021-.016.021-.017.02-.018.021-.019.02-.019.021-.02.02-.02.02-.022.02-.022.02-.023.02-.023.02-.024.02-.025.019-.026.02-.026.019-.026.019-.028.019-.027.019-.029.018-.029.019-.03.018-.03.018-.031.018-.032.018-.032.018-.033.018-.034.017-.034.018-.034.017-.035.017-.036.017-.036.017-.037.016-.075.033-.078.032-.08.032-.081.03-.084.03-.086.03-.088.028-.09.028-.091.027-.094.027-.095.025-.097.025-.099.024-.1.023-.103.023-.104.021-.106.02-.107.02-.108.02-.11.018-.111.017-.113.016-.114.015-.116.014-.116.014-.118.012-.12.011-.12.01-.121.01-.123.008-.124.007-.124.006-.126.005-.126.004-.128.003-.128.002h-.258l-.128-.002-.127-.003-.127-.004-.125-.005-.125-.006-.123-.007-.123-.008-.121-.01-.121-.01-.119-.011-.118-.012-.117-.014-.115-.014-.114-.015-.113-.016-.112-.017-.11-.018-.108-.02-.107-.02-.106-.02-.104-.021-.102-.023-.1-.023-.1-.024-.097-.025-.095-.025-.094-.027-.092-.027-.089-.028-.088-.028-.086-.03-.084-.03-.082-.03-.079-.032-.078-.032-.075-.033-.037-.016-.036-.017-.036-.017-.035-.017-.035-.017-.034-.018-.033-.017-.033-.018-.032-.018-.032-.018-.03-.018-.031-.018-.03-.018-.029-.019-.029-.018-.028-.02-.027-.018-.027-.02-.026-.018-.025-.02-.025-.02-.024-.019-.023-.02-.023-.02-.022-.02-.021-.02-.021-.02-.02-.02-.02-.02-.018-.021-.018-.02-.017-.021-.016-.021-.016-.021-.015-.021-.015-.021-.013-.021-.013-.021-.012-.022-.012-.021-.01-.022-.01-.021-.01-.022-.008-.022-.007-.022-.007-.022-.006-.022-.005-.022-.005-.022-.003-.023-.003-.022-.002-.023L1 10.273V1.728l.002-.023.002-.022.003-.023.003-.022.005-.022.005-.023.006-.022.007-.022.007-.022.009-.021.009-.022.01-.022.01-.021.012-.022.012-.022.013-.021.013-.021.015-.021.015-.021.016-.021.016-.021.017-.02.018-.021.018-.02.02-.021.02-.02.02-.02.022-.02.022-.02.023-.02.023-.02.024-.02.025-.019.025-.02.026-.019.027-.019.027-.019.028-.019.029-.018.029-.019.03-.018.03-.018.031-.018.032-.018.032-.018.033-.018.033-.017.034-.017.035-.018.035-.017.036-.017.036-.016.037-.017.075-.033.078-.032.08-.031.081-.031.084-.03.086-.03.088-.028.09-.028L2.82.4l.094-.026.095-.026.098-.025.098-.024.101-.023.102-.023.104-.021.106-.02.107-.02.108-.02.11-.017.112-.017.113-.016.114-.016.115-.014.117-.013.118-.012.119-.012.12-.01.122-.01.123-.007.123-.008.125-.006.125-.005.127-.004.127-.002L5.871 0H6zM1.5 10.25v.015l.002.011.002.011.003.01.003.012.003.01.005.012.004.011.006.011.006.012.006.011.008.012.008.012.008.011.01.012.009.012.01.012.011.013.012.012.012.013.026.024.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.025.053.026.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.023.078.024.08.022.081.023.084.021.085.022.088.02.089.021.092.02.093.019.095.018.097.018.099.017.1.017.103.015.104.015.106.015.108.013.11.013.11.012.114.01.115.01.116.01.118.007.12.008.122.006.123.005.124.004.127.002.128.002L6 11.5h.13l.129-.003.127-.002.125-.004.123-.006.122-.006.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.013.108-.013.106-.014.105-.016.103-.015.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.025.046-.027.044-.026.041-.025.04-.026.037-.026.035-.026.032-.025.03-.026.028-.025.026-.025.011-.012.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V8.187l-.038.027-.04.027-.042.027-.042.026-.044.026-.045.026-.046.026-.048.025-.048.025-.05.024-.051.025-.053.024-.053.023-.054.024-.056.023-.057.022-.057.023-.06.022-.06.021-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.019-.07.017-.07.018-.072.017-.072.016-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 9.028l-.08.012-.081.011-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.003-.091.003-.091.002-.092.001-.092.001h-.185l-.092-.001-.092-.001-.091-.002-.091-.003-.091-.003-.09-.004-.089-.004-.089-.005-.088-.005-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.011L4 9.028l-.08-.013-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.016-.071-.017-.071-.018-.07-.017-.068-.019-.068-.018-.067-.02-.066-.018-.065-.02-.064-.02-.063-.021-.062-.021-.061-.021-.06-.022-.059-.021-.058-.023-.056-.022-.056-.023-.055-.024-.053-.023-.052-.024-.051-.025-.05-.024-.049-.025-.047-.025-.047-.026-.045-.026-.043-.026-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.827v.016l.002.01.002.011.003.011.003.011.003.011.005.011.004.011.006.012.006.011.006.012.008.012.008.011.008.012.01.012.009.012.01.012.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.026.055.025.057.026.059.026.062.025.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.022.085.021.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.011.115.01.116.009.118.008.12.007.122.006.123.005.124.004.127.003.128.001.129.001h.13l.129-.002.127-.003.125-.004.123-.005.122-.006.12-.008.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.025.063-.026.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.025.035-.026.032-.026.03-.025.028-.025.026-.025.011-.012.012-.012.01-.013.01-.012.01-.012.009-.012.008-.012.008-.011.007-.012.006-.012.006-.01.005-.012.005-.012.004-.01.003-.012.003-.01.002-.011.002-.011v-.01l.001-.011v-2.07l-.038.027-.04.027-.042.027-.042.026-.044.027-.045.025-.046.026-.048.025-.048.025-.05.025-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.018-.068.019-.069.018-.07.018-.07.017-.072.017-.072.016-.073.017-.074.015-.075.015-.076.015-.076.014-.077.014-.078.014-.08.013L8 6.194l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.008-.085.008-.087.008-.086.007-.088.006-.087.006-.089.006-.089.004-.09.005-.089.003-.09.004-.091.002-.091.002-.092.002-.092.001h-.185l-.092-.001-.092-.002-.091-.002-.091-.002-.091-.004-.09-.003-.089-.005-.089-.004-.088-.006-.088-.006L4.92 6.3l-.087-.007-.086-.008-.085-.008-.085-.008-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 6.194l-.08-.012-.078-.013-.078-.014-.077-.014-.077-.014-.075-.015-.075-.015-.074-.015-.073-.017-.073-.016-.071-.017-.071-.017-.07-.018-.068-.018-.068-.019-.067-.019-.066-.019-.065-.02-.064-.02-.063-.02-.062-.021-.061-.022-.06-.021-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.023-.052-.025-.051-.024-.05-.025-.049-.025-.047-.025-.047-.026-.045-.025-.043-.027-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.833v.016l.002.01.002.011.003.011.003.01.003.012.005.011.004.011.006.012.006.011.006.012.008.011.008.012.008.012.01.011.009.012.01.013.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.025.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.021.085.022.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.01.115.01.116.01.118.008.12.007.122.006.123.005.124.004.127.003.128.001L6 5.84h.13l.129-.002.127-.003.125-.004.123-.005.122-.007.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.026.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.025.032-.025.03-.026.028-.025.026-.025.011-.012.012-.013.01-.012.01-.012.01-.011.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V2.514l-.038.027-.04.027-.042.026-.042.027-.044.026-.045.026-.046.025-.048.026-.048.025-.05.024-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.018-.07.018-.07.017-.072.017-.072.017-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 3.354l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.002-.091.004-.091.002-.092.001h-.092L6 3.5h-.092l-.092-.001-.092-.001-.091-.003-.091-.002-.091-.003-.09-.004-.089-.004-.089-.006-.088-.004-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 3.354l-.08-.012-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.017-.071-.017-.071-.017-.07-.018-.068-.018-.068-.018-.067-.02-.066-.019-.065-.02-.064-.02-.063-.02L2.505 3l-.061-.021-.06-.022-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.024-.052-.024-.051-.024-.05-.025-.049-.024-.047-.026-.047-.025-.045-.026-.043-.026-.043-.027-.041-.026-.04-.027-.039-.027zM5.87.5l-.128.002-.127.003-.125.004-.124.005-.122.006-.12.007-.119.008-.116.01-.116.01-.113.011-.112.011-.11.013-.108.014-.106.014-.105.015-.102.016-.102.017-.099.017-.097.018-.095.019-.094.019-.091.02-.09.02L3.262.8l-.086.022-.084.021-.082.023-.08.023-.077.023-.076.024-.074.024-.072.024-.069.024-.068.025-.066.025-.063.026-.061.025-.059.026-.057.026-.055.026-.053.026-.05.026-.049.026-.046.026-.044.026-.041.026-.04.026-.037.025-.035.026-.032.026-.03.025-.028.025-.026.025-.011.012-.012.012-.01.012-.01.013-.01.012-.009.012-.008.011-.008.012-.007.012-.006.011-.006.012-.005.012-.005.01-.004.011-.003.012-.003.01-.002.011-.002.011v.01L1.5 1.75v.01l.001.011.002.01.002.011.003.011.003.011.004.011.005.011.005.012.006.011.006.012.007.011.008.012.008.012.01.012.009.012.01.012.01.012.012.012.011.013.026.025.028.025.03.025.032.025.035.026.037.026.04.026.041.026.044.026.046.026.048.026.051.026.053.026.055.026.057.026.059.025.061.026.063.025.066.025.068.025.07.025.071.024.074.024.076.024.077.023.08.023.082.022.084.022.086.021.087.021.09.021.091.02.094.019.095.019.097.018.1.017.1.016.103.016.105.016.106.014.108.013.11.013.112.012.113.011.116.01.116.01.119.007.12.007.122.006.124.006.125.004.127.002L5.87 3h.26l.129-.003.126-.002.125-.004.124-.006.122-.006.12-.007.119-.008.116-.009.116-.01.113-.011.112-.012.11-.013.108-.013.106-.014.105-.016.103-.016.1-.016.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.022.086-.021.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.026.059-.025.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.026.032-.025.03-.025.028-.025.026-.025.011-.013.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.011.006-.012.006-.011.005-.012.005-.01.004-.012.003-.011.003-.01.002-.012.002-.01v-.01l.001-.011v-.01l-.001-.011-.002-.01-.002-.012-.003-.01-.003-.011-.004-.011-.005-.011-.005-.012-.006-.011-.006-.012-.007-.011-.008-.013-.008-.011-.01-.012-.009-.012-.01-.013-.01-.012-.012-.012-.011-.012-.026-.025-.028-.025-.03-.025-.032-.025-.035-.026-.037-.026-.04-.026-.041-.026-.044-.026-.046-.026-.048-.026-.051-.026-.053-.026-.055-.026-.057-.026-.059-.026-.061-.025-.063-.026-.066-.025-.068-.025-.07-.024-.07-.024-.075-.024-.076-.024L9.07.889 8.99.866 8.907.843 8.824.822 8.738.8 8.651.78 8.56.758 8.47.739 8.376.72 8.281.701 8.182.683 8.086.666 7.983.649 7.882.633 7.776.618 7.67.604 7.562.59l-.11-.013L7.34.566 7.227.555l-.116-.01-.116-.01-.119-.008-.12-.007-.122-.006L6.51.51 6.385.505 6.259.502 6.13.5z"/></symbol></defs><defs><symbol id="clock"><path d="M6 1c2.757 0 5 2.243 5 5s-2.243 5-5 5-5-2.243-5-5 2.243-5 5-5m0-1a6 6 0 1 0 0 12A6 6 0 0 0 6 0m2.924 6.23c.101.018.101.166 0 .185-.953.181-3.022.556-3.273.556a.65.65 0 0 1-.65-.65c0-.256.384-2.724.562-3.723.017-.096.156-.09.172.007l.492 3.119z"/></symbol></defs><defs><marker id="arrowhead" orient="auto-start-reverse"><path d="m-1 0 11 5-10 5z" style="fill:#999;stroke:#999"/></marker></defs><defs><marker id="crosshead" orient="auto"><path stroke-width="1pt" d="m1 2 5 5m0-5L1 7" style="fill:#999;stroke:#999;stroke-dasharray:0,0"/></marker></defs><defs><marker id="filled-head" orient="auto"><path d="m18 7-9 6 5-6-5-6Z"/></marker></defs><defs><marker id="sequencenumber" orient="auto" style="fill:#999"><circle cx="15" cy="15" r="6"/></marker></defs><path fill="#edf2ae" stroke="#666" d="M410 313h166v38H410z" class="note"/><text x="493" y="318" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="493">Proposal ID: 1</tspan></text><path fill="#edf2ae" stroke="#666" d="M403.5 413h179v38h-179z" class="note"/><text x="493" y="418" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="493">Move to voting period</tspan></text><path fill="#edf2ae" stroke="#666" d="M55 565h463v38H55z" class="note"/><text x="287" y="570" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="287">Poll every 5 seconds</tspan></text><path d="M-4 613h508m0 0v390m-508 0h508M-4 613v390" class="loopLine"/><path d="M-4 798h508" class="loopLine" style="stroke-dasharray:3,3"/><path d="M-4 613h50v13l-8.4 7H-4z" style="stroke:#ddd;fill:#fff"/><text x="21" y="626" alignment-baseline="middle" class="labelText" dominant-baseline="middle" style="fill:#333;stroke:none;font-size:16px;font-weight:400" text-anchor="middle">alt</text><text x="275" y="631" class="loopText" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="275" style="fill:#333;stroke:none">[Proposal Passes]</tspan></text><text x="250" y="816" class="loopText" style="font-size:16px;font-weight:400" text-anchor="middle">[Proposal Fails]</text><text x="181" y="80" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Get current height</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 117h200" class="messageLine0" style="fill:none"/><text x="184" y="132" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Returns height H</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 169H84" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="81" y="184" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Calculate upgrade_height = H + 75</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 221c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="285" y="266" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">tx gov submit-legacy-proposal software-upgrade</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 303h408" class="messageLine0" style="fill:none"/><text x="285" y="366" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">tx gov deposit 20000000001ustrd</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 403h408" class="messageLine0" style="fill:none"/><text x="285" y="466" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">tx gov vote yes</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 503h408" class="messageLine0" style="fill:none"/><text x="285" y="518" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Query proposal status (loop)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 555h408" class="messageLine0" style="fill:none"/><text x="288" y="664" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">PROPOSAL_STATUS_PASSED</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M492 701H84" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="81" y="716" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Exit success</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 753c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="288" y="844" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">PROPOSAL_STATUS_REJECTED</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M492 881H84" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="81" y="896" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Exit error</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M81 933c60-10 60 30 0 20" class="messageLine0" style="fill:none"/></svg>
</div>

**Sources:** [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69) [Makefile249](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L249-L249)

### Step 6: Execute Upgrade

Monitor the node logs and wait for the upgrade height:

```
# Watch logs
docker logs state-export-stride1-1 -f --tail 100

# Once upgrade height reached and node crashes:
make localnet-state-export-stop
```

At the upgrade height, the node will halt with a message like:

```
UPGRADE "v25" NEEDED at height: 12345
```

**Sources:** [testutil/localstride/README.md288-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L288-L294)

### Step 7: Restart with New Binary

Switch to the upgrade branch and rebuild with the new binary:

```
# Checkout branch with upgrade handler
git checkout v{NEW_VERSION}

# Rebuild Docker image WITHOUT clearing state
make localnet-state-export-build

# Start with new binary
make localnet-state-export-start
```

The new binary will:

1. Detect the upgrade height
2. Execute the upgrade handler code
3. Run module migrations
4. Resume block production

Watch the logs to confirm successful upgrade execution and continued block production.

**Sources:** [testutil/localstride/README.md297-308](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L297-L308) [Makefile233-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L233-L234)

### Step 8: Take Post-Upgrade State Export

After the upgrade completes and blocks are being produced:

```
# Fix permissions
make localnet-state-export-perms

# Export post-upgrade state
strided export --home /home/stride/.stride1 > testutil/localstride/state-export/state_export_after.json
```

**Sources:** [testutil/localstride/README.md310-313](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L310-L313)

## State Comparison and Validation

### Using compare\_before\_after\_state.py

The state comparison script validates that only expected portions of state changed during the upgrade:

```
BEFORE_PATH = 'state_export_before_upgrade.json'
AFTER_PATH = 'state_export_after_upgrade.json'

EXPECTED_DIFFS = [
    '/interchainquery/queries',
    '/auth/accounts',
    '/bank/balances',
    '/bank/supply',
    '/epochs/epochs',
    '/staking/last_total_power',
    '/staking/delegations',
    '/staking/validators',
    '/staking/last_validator_powers',
    '/staking/unbonding_delegations',
    '/gov/proposals',
    '/gov/voting_params/voting_period',
    '/gov/starting_proposal_id',
    '/interchainaccounts/controller_genesis_state/ports',
    '/slashing/missed_blocks',
    '/slashing/signing_infos',
    '/distribution/delegator_starting_infos',
    '/distribution/previous_proposer',
]
```

The script categorizes differences as:

- **Expected diffs**: Changes that occur naturally (governance, epochs, staking)
- **Unexpected diffs**: Changes that require investigation

**Sources:** [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108)

### Validation Process

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-6k3fhki6enl" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-6k3fhki6enl .edge-thickness-normal{stroke-width:1px}#mermaid-6k3fhki6enl .edge-pattern-solid{stroke-dasharray:0}#mermaid-6k3fhki6enl .marker{fill:#999;stroke:#999}#mermaid-6k3fhki6enl .marker.cross{stroke:#999}#mermaid-6k3fhki6enl .label,#mermaid-6k3fhki6enl svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-6k3fhki6enl svg{font-size:16px}#mermaid-6k3fhki6enl .label{color:#333}#mermaid-6k3fhki6enl .node circle,#mermaid-6k3fhki6enl .node path,#mermaid-6k3fhki6enl .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-6k3fhki6enl .node .label{text-align:center}#mermaid-6k3fhki6enl .flowchart-link{stroke:#999;fill:none}#mermaid-6k3fhki6enl :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-6k3fhki6enl_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-6k3fhki6enl_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-6k3fhki6enl_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-6k3fhki6enl_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-6k3fhki6enl_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-6k3fhki6enl_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_BeforeState_Parse1_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M280.336 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeState_Parse1_0" data-points="W3sieCI6MjgwLjMzNTkzNzUsInkiOjYyfSx7IngiOjI4MC4zMzU5Mzc1LCJ5Ijo4N30seyJ4IjoyODAuMzM1OTM3NSwieSI6MTEyfV0="/><path id="L_AfterState_Parse2_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M564.641 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AfterState_Parse2_0" data-points="W3sieCI6NTY0LjY0MDYyNSwieSI6NjJ9LHsieCI6NTY0LjY0MDYyNSwieSI6ODd9LHsieCI6NTY0LjY0MDYyNSwieSI6MTEyfV0="/><path id="L_Parse1_Compare_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M280.336 166v4.167c0 4.166 0 12.5 10.764 20.604 10.765 8.104 32.293 15.98 43.058 19.917l10.764 3.938" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Parse1_Compare_0" data-points="W3sieCI6MjgwLjMzNTkzNzUsInkiOjE2Nn0seyJ4IjoyODAuMzM1OTM3NSwieSI6MTkxfSx7IngiOjM0OC42Nzg0MTA0NTY3MzA4LCJ5IjoyMTZ9XQ=="/><path id="L_Parse2_Compare_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M564.641 166v4.167c0 4.166 0 12.5-10.765 20.604-10.764 8.104-32.293 15.98-43.057 19.917l-10.764 3.938" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Parse2_Compare_0" data-points="W3sieCI6NTY0LjY0MDYyNSwieSI6MTY2fSx7IngiOjU2NC42NDA2MjUsInkiOjE5MX0seyJ4Ijo0OTYuMjk4MTUyMDQzMjY5MiwieSI6MjE2fV0="/><path id="L_Compare_Categorize_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M422.488 270v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Compare_Categorize_0" data-points="W3sieCI6NDIyLjQ4ODI4MTI1LCJ5IjoyNzB9LHsieCI6NDIyLjQ4ODI4MTI1LCJ5IjoyOTV9LHsieCI6NDIyLjQ4ODI4MTI1LCJ5IjozMjB9XQ=="/><path id="L_Categorize_Expected_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="m351.606 469.399-36.075 19.98c-36.075 19.981-108.225 59.942-144.3 94.589s-36.075 63.98-36.075 91.313v411.61" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Categorize_Expected_0" data-points="W3sieCI6MzUxLjYwNjE1ODc2OTc1MTIsInkiOjQ2OS4zOTkxMjc1MTk3NTEyfSx7IngiOjEzNS4xNTYyNSwieSI6NTg5LjI4MTI1fSx7IngiOjEzNS4xNTYyNSwieSI6Njc3LjI4MTI1fSx7IngiOjEzNS4xNTYyNSwieSI6NzUzLjI4MTI1fSx7IngiOjEzNS4xNTYyNSwieSI6ODkxLjU4NTkzNzV9LHsieCI6MTM1LjE1NjI1LCJ5IjoxMDQxLjg5MDYyNX0seyJ4IjoxMzUuMTU2MjUsInkiOjEwOTAuODkwNjI1fV0="/><path id="L_Categorize_Unexpected_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="m475.809 486.961 16.003 17.053c16.003 17.053 48.01 51.16 64.013 75.714 16.003 24.553 16.003 39.553 16.003 47.053v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Categorize_Unexpected_0" data-points="W3sieCI6NDc1LjgwODk0NjIzMzAzMTc1LCJ5Ijo0ODYuOTYwNTg1MDE2OTY4MjV9LHsieCI6NTcxLjgyODEyNSwieSI6NTg5LjI4MTI1fSx7IngiOjU3MS44MjgxMjUsInkiOjYzOC4yODEyNX1d"/><path id="L_Unexpected_Investigate_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M571.828 716.281v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Unexpected_Investigate_0" data-points="W3sieCI6NTcxLjgyODEyNSwieSI6NzE2LjI4MTI1fSx7IngiOjU3MS44MjgxMjUsInkiOjc1My4yODEyNX0seyJ4Ijo1NzEuODI4MTI1LCJ5Ijo3OTAuMjgxMjV9XQ=="/><path id="L_Investigate_AddExpected_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="m523.339 944.402-14.917 16.248c-14.917 16.248-44.752 48.744-59.669 72.492s-14.917 38.749-14.917 46.249v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Investigate_AddExpected_0" data-points="W3sieCI6NTIzLjMzOTAyNjk3NTE2NCwieSI6OTQ0LjQwMTUyNjk3NTE2NH0seyJ4Ijo0MzMuODM1OTM3NSwieSI6MTA0MS44OTA2MjV9LHsieCI6NDMzLjgzNTkzNzUsInkiOjEwOTAuODkwNjI1fV0="/><path id="L_Investigate_FixUpgrade_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="m620.317 944.402 14.917 16.248c14.918 16.248 44.752 48.744 59.669 72.492s14.917 38.749 14.917 46.249v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Investigate_FixUpgrade_0" data-points="W3sieCI6NjIwLjMxNzIyMzAyNDgzNiwieSI6OTQ0LjQwMTUyNjk3NTE2NH0seyJ4Ijo3MDkuODIwMzEyNSwieSI6MTA0MS44OTA2MjV9LHsieCI6NzA5LjgyMDMxMjUsInkiOjEwOTAuODkwNjI1fV0="/><path id="L_Expected_Pass_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M135.156 1168.891v4.166c0 4.167 0 12.5 11.337 20.614s34.01 16.009 45.347 19.957l11.337 3.947" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Expected_Pass_0" data-points="W3sieCI6MTM1LjE1NjI1LCJ5IjoxMTY4Ljg5MDYyNX0seyJ4IjoxMzUuMTU2MjUsInkiOjExOTMuODkwNjI1fSx7IngiOjIwNi45NTQyNTE4MDI4ODQ2LCJ5IjoxMjE4Ljg5MDYyNX1d"/><path id="L_AddExpected_Pass_0" marker-end="url(#mermaid-6k3fhki6enl_flowchart-v2-pointEnd)" d="M433.836 1168.891v4.166c0 4.167 0 12.5-11.337 20.614s-34.01 16.009-45.347 19.957l-11.337 3.947" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddExpected_Pass_0" data-points="W3sieCI6NDMzLjgzNTkzNzUsInkiOjExNjguODkwNjI1fSx7IngiOjQzMy44MzU5Mzc1LCJ5IjoxMTkzLjg5MDYyNX0seyJ4IjozNjIuMDM3OTM1Njk3MTE1MzYsInkiOjEyMTguODkwNjI1fV0="/></g><g class="nodes"><g id="flowchart-BeforeState-0" class="node default"><path d="M159.64 8h241.392v54H159.64z" class="basic label-container"/><rect class="label" transform="translate(189.64 23)"/></g><g id="flowchart-AfterState-1" class="node default"><path d="M451.032 8H678.25v54H451.03z" class="basic label-container"/><rect class="label" transform="translate(481.031 23)"/></g><g id="flowchart-Parse1-3" class="node default"><path d="M207.07 112H353.6v54H207.07z" class="basic label-container"/><rect class="label" transform="translate(237.07 127)"/></g><g id="flowchart-Parse2-5" class="node default"><path d="M491.375 112h146.53v54h-146.53z" class="basic label-container"/><rect class="label" transform="translate(521.375 127)"/></g><g id="flowchart-Compare-7" class="node default"><path d="M311.34 216h222.297v54H311.34z" class="basic label-container"/><rect class="label" transform="translate(341.34 231)"/></g><g id="flowchart-Categorize-11" class="node default"><path d="m422.988 540.281 110.14-110.14L422.989 320l-110.14 110.14z" class="label-container"/><rect class="label" transform="translate(339.348 418.14)"/></g><g id="flowchart-Expected-13" class="node default"><path d="M8 1090.89h254.313v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 1105.89)"/></g><g id="flowchart-Unexpected-15" class="node default"><path d="M454.125 638.281h235.406v78H454.125z" class="basic label-container"/><rect class="label" transform="translate(484.125 653.281)"/></g><g id="flowchart-Investigate-17" class="node default"><path d="m572.328 992.89 101.305-101.304L572.328 790.28 471.023 891.586z" class="label-container"/><rect class="label" transform="translate(497.523 879.586)"/></g><g id="flowchart-AddExpected-19" class="node default"><path d="M312.313 1090.89H555.36v78H312.313z" class="basic label-container"/><rect class="label" transform="translate(342.313 1105.89)"/></g><g id="flowchart-FixUpgrade-21" class="node default"><path d="M605.36 1090.89h208.92v78H605.36z" class="basic label-container"/><rect class="label" transform="translate(635.36 1105.89)"/></g><g id="flowchart-Pass-23" class="node default"><path d="M157.16 1218.89h254.672v54H157.16z" class="basic label-container"/><rect class="label" transform="translate(187.16 1233.89)"/></g></g></g></svg>
</div>

### Example Validation Workflow

For each unexpected diff:

1. **Identify the module**: Determine which module's state changed
2. **Check upgrade handler**: Review upgrade handler code for intentional changes
3. **Examine migration functions**: Check if module migrations caused the change
4. **Determine if expected**: Decide if change is acceptable
5. **Document**: If expected, add to `EXPECTED_DIFFS` with comment

Example from v25 upgrade test:

```
// v25 adds celestia host zone and validators
func (s *UpgradeTestSuite) SetupStaketiaMigration() func() {
    // ... setup code ...
    
    return func() {
        // Confirm the stakeibc host zone was created
        hostZone, found := s.App.StakeibcKeeper.GetHostZone(s.Ctx, staketiatypes.CelestiaChainId)
        s.Require().True(found, "Host zone should have been found")
        
        // Confirm the validator set was registered
        s.Require().Equal(len(hostZone.Validators), len(v25.Validators), "Number of validators")
    }
}
```

**Sources:** [app/upgrades/v25/upgrades\_test.go66-122](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L66-L122) [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py36-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L36-L94)

## DockerNet Upgrade Testing

### DockerNet Upgrade Architecture

DockerNet provides a multi-chain environment for testing upgrades with IBC connectivity:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-82r66k1grne" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-82r66k1grne .edge-thickness-normal{stroke-width:1px}#mermaid-82r66k1grne .edge-pattern-solid{stroke-dasharray:0}#mermaid-82r66k1grne .marker{fill:#999;stroke:#999}#mermaid-82r66k1grne .marker.cross{stroke:#999}#mermaid-82r66k1grne .label,#mermaid-82r66k1grne svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-82r66k1grne svg{font-size:16px}#mermaid-82r66k1grne .label{color:#333}#mermaid-82r66k1grne .node circle,#mermaid-82r66k1grne .node path,#mermaid-82r66k1grne .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-82r66k1grne .node .label{text-align:center}#mermaid-82r66k1grne .flowchart-link{stroke:#999;fill:none}#mermaid-82r66k1grne .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-82r66k1grne :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-82r66k1grne_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-82r66k1grne_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-82r66k1grne_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-82r66k1grne_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-82r66k1grne_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-82r66k1grne_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="nodes"><g class="root"><g class="clusters"><path id="subGraph1" d="M8 8h608v276H8z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_CosmovisorDir_GenesisDir_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="m211.495 119 13.79-6.167c13.79-6.166 41.37-18.5 64.81-24.666S332.839 82 342.49 82h9.651" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CosmovisorDir_GenesisDir_0" data-points="W3sieCI6MjExLjQ5NDc1MDk3NjU2MjUsInkiOjExOX0seyJ4IjoyOTQuMjM0Mzc1LCJ5Ijo4Mn0seyJ4IjozNTYuMTQwNjI1LCJ5Ijo4Mn1d"/><path id="L_CosmovisorDir_UpgradesDir_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="m211.495 173 13.79 6.167c13.79 6.166 41.37 18.5 60.743 24.666S316.568 210 322.151 210h5.583" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CosmovisorDir_UpgradesDir_0" data-points="W3sieCI6MjExLjQ5NDc1MDk3NjU2MjUsInkiOjE3M30seyJ4IjoyOTQuMjM0Mzc1LCJ5IjoyMTB9LHsieCI6MzMxLjczNDM3NSwieSI6MjEwfV0="/></g><g class="nodes"><g id="flowchart-CosmovisorDir-22" class="node default"><path d="M45.5 119h211.234v54H45.5z" class="basic label-container"/><rect class="label" transform="translate(75.5 134)"/></g><g id="flowchart-GenesisDir-23" class="node default"><path d="M356.14 43h197.953v78H356.14z" class="basic label-container"/><rect class="label" transform="translate(386.14 58)"/></g><g id="flowchart-UpgradesDir-24" class="node default"><path d="M331.734 171H578.5v78H331.734z" class="basic label-container"/><rect class="label" transform="translate(361.734 186)"/></g></g></g><g class="root"><g class="clusters" transform="translate(658 64)"><path id="subGraph0" d="M8 8h2395.25v148H8z" class="cluster" data-look="classic"/></g><g class="edgePaths" transform="translate(658 64)"><path id="L_OldBinary_BuildDocker_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M220.891 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OldBinary_BuildDocker_0" data-points="W3sieCI6MjIwLjg5MDYyNSwieSI6ODJ9LHsieCI6MjU4LjM5MDYyNSwieSI6ODJ9LHsieCI6Mjk1Ljg5MDYyNSwieSI6ODJ9XQ=="/><path id="L_BuildDocker_StartNetwork_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M504.5 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BuildDocker_StartNetwork_0" data-points="W3sieCI6NTA0LjUsInkiOjgyfSx7IngiOjU0MiwieSI6ODJ9LHsieCI6NTc5LjUsInkiOjgyfV0="/><path id="L_StartNetwork_RunTests1_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M828.563 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StartNetwork_RunTests1_0" data-points="W3sieCI6ODI4LjU2MjUsInkiOjgyfSx7IngiOjg2Ni4wNjI1LCJ5Ijo4Mn0seyJ4Ijo5MDMuNTYyNSwieSI6ODJ9XQ=="/><path id="L_RunTests1_SubmitUpgrade_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M1116.859 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunTests1_SubmitUpgrade_0" data-points="W3sieCI6MTExNi44NTkzNzUsInkiOjgyfSx7IngiOjExNTQuMzU5Mzc1LCJ5Ijo4Mn0seyJ4IjoxMTkxLjg1OTM3NSwieSI6ODJ9XQ=="/><path id="L_SubmitUpgrade_WaitUpgrade_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M1437.875 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SubmitUpgrade_WaitUpgrade_0" data-points="W3sieCI6MTQzNy44NzUsInkiOjgyfSx7IngiOjE0NzUuMzc1LCJ5Ijo4Mn0seyJ4IjoxNTEyLjg3NSwieSI6ODJ9XQ=="/><path id="L_WaitUpgrade_AutoUpgrade_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M1748.625 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_WaitUpgrade_AutoUpgrade_0" data-points="W3sieCI6MTc0OC42MjUsInkiOjgyfSx7IngiOjE3ODYuMTI1LCJ5Ijo4Mn0seyJ4IjoxODIzLjYyNSwieSI6ODJ9XQ=="/><path id="L_AutoUpgrade_RunTests2_0" marker-end="url(#mermaid-82r66k1grne_flowchart-v2-pointEnd)" d="M2077.453 82h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AutoUpgrade_RunTests2_0" data-points="W3sieCI6MjA3Ny40NTMxMjUsInkiOjgyfSx7IngiOjIxMTQuOTUzMTI1LCJ5Ijo4Mn0seyJ4IjoyMTUyLjQ1MzEyNSwieSI6ODJ9XQ=="/></g><g class="nodes" transform="translate(658 64)"><g id="flowchart-OldBinary-0" class="node default"><path d="M45.5 43h175.391v78H45.501z" class="basic label-container"/><rect class="label" transform="translate(75.5 58)"/></g><g id="flowchart-BuildDocker-1" class="node default"><path d="M295.89 43H504.5v78H295.89z" class="basic label-container"/><rect class="label" transform="translate(325.89 58)"/></g><g id="flowchart-StartNetwork-2" class="node default"><path d="M579.5 43h249.063v78H579.5z" class="basic label-container"/><rect class="label" transform="translate(609.5 58)"/></g><g id="flowchart-RunTests1-3" class="node default"><path d="M903.563 43h213.297v78H903.563z" class="basic label-container"/><rect class="label" transform="translate(933.563 58)"/></g><g id="flowchart-SubmitUpgrade-4" class="node default"><path d="M1191.86 43h246.015v78H1191.86z" class="basic label-container"/><rect class="label" transform="translate(1221.86 58)"/></g><g id="flowchart-WaitUpgrade-5" class="node default"><path d="M1512.875 55h235.75v54h-235.75z" class="basic label-container"/><rect class="label" transform="translate(1542.875 70)"/></g><g id="flowchart-AutoUpgrade-6" class="node default"><path d="M1823.625 43h253.828v78h-253.828z" class="basic label-container"/><rect class="label" transform="translate(1853.625 58)"/></g><g id="flowchart-RunTests2-7" class="node default"><path d="M2152.454 43h213.297v78h-213.297z" class="basic label-container"/><rect class="label" transform="translate(2182.453 58)"/></g></g></g></g></g></svg>
</div>

### DockerNet Upgrade Commands

The Makefile provides targets for each phase of DockerNet upgrade testing:

```
# 1. Build the old binary
make UPGRADE_OLD_VERSION=v{N-1} upgrade-build-old-binary

# 2. Start network with old version and upgrade configuration
make UPGRADE_OLD_VERSION=v{N-1} UPGRADE_NAME=v{N} start-docker

# 3a. Submit upgrade immediately (height 150)
make UPGRADE_NAME=v{N} submit-upgrade-immediately

# OR

# 3b. Run integration tests, then submit upgrade (height 500)
make UPGRADE_OLD_VERSION=v{N-1} UPGRADE_NAME=v{N} upgrade-integration-tests-part-1

# 4. Wait for upgrade to execute

# 5. Run post-upgrade integration tests
make UPGRADE_NAME=v{N} finish-upgrade-integration-tests
```

**Sources:** [Makefile142-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L142-L156) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

### Cosmovisor Configuration

When `UPGRADE_NAME` is specified during `start-docker`, the startup script creates a Cosmovisor directory structure:

```
~/.stride/
└── cosmovisor/
    ├── genesis/
    │   └── bin/
    │       └── strided (old version)
    └── upgrades/
        └── v{N}/
            └── bin/
                └── strided (new version)
```

Cosmovisor monitors for upgrade heights and automatically swaps binaries when the upgrade occurs.

**Sources:** [dockernet/upgrades/README.md19-23](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L19-L23)

### Upgrade Proposal Submission

The `submit_upgrade.sh` script submits a software upgrade proposal:

```
#!/bin/bash
UPGRADE_HEIGHT="${UPGRADE_HEIGHT:-150}"
PROPOSAL_ID=1

# Submit proposal
$STRIDE_MAIN_CMD tx gov submit-legacy-proposal software-upgrade $UPGRADE_NAME \
    --title $UPGRADE_NAME --description "description" --no-validate \
    --upgrade-height $UPGRADE_HEIGHT --from val1 -y

# Deposit minimum amount
$STRIDE_MAIN_CMD tx gov deposit $PROPOSAL_ID 10000001ustrd --from val1 -y

# Vote from all validators
$STRIDE_MAIN_CMD tx gov vote $PROPOSAL_ID yes --from val1 -y
$STRIDE_MAIN_CMD tx gov vote $PROPOSAL_ID yes --from val2 -y
$STRIDE_MAIN_CMD tx gov vote $PROPOSAL_ID yes --from val3 -y
```

**Sources:** [dockernet/upgrades/submit\_upgrade.sh1-55](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/submit_upgrade.sh#L1-L55)

## Integration Testing Workflow

### Pre and Post-Upgrade Test Execution

Integration tests validate that upgrade handlers don't break existing functionality:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-fnx7qaf1x95" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-fnx7qaf1x95 .edge-thickness-normal{stroke-width:1px}#mermaid-fnx7qaf1x95 .edge-pattern-solid{stroke-dasharray:0}#mermaid-fnx7qaf1x95 .marker{fill:#999;stroke:#999}#mermaid-fnx7qaf1x95 .marker.cross{stroke:#999}#mermaid-fnx7qaf1x95 .label,#mermaid-fnx7qaf1x95 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-fnx7qaf1x95 svg{font-size:16px}#mermaid-fnx7qaf1x95 .label{color:#333}#mermaid-fnx7qaf1x95 .node circle,#mermaid-fnx7qaf1x95 .node path,#mermaid-fnx7qaf1x95 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-fnx7qaf1x95 .node .label{text-align:center}#mermaid-fnx7qaf1x95 .flowchart-link{stroke:#999;fill:none}#mermaid-fnx7qaf1x95 .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-fnx7qaf1x95 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-fnx7qaf1x95_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fnx7qaf1x95_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fnx7qaf1x95_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fnx7qaf1x95_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fnx7qaf1x95_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-fnx7qaf1x95_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph2" d="M581.453 8h239.281v532H581.453z" class="cluster" data-look="classic"/><path id="subGraph1" d="M297.281 8h234.172v522H297.281z" class="cluster" data-look="classic"/><path id="subGraph0" d="M8 66h239.281v436H8z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_T1_Upgrade_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="M208.938 128h63.343c8.334 0 16.667 0 34.718 17.313 18.051 17.314 45.82 51.94 59.705 69.253l13.884 17.314" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T1_Upgrade_0" data-points="W3sieCI6MjA4LjkzNzUsInkiOjEyOH0seyJ4IjoyNDcuMjgxMjUsInkiOjEyOH0seyJ4IjoyNzIuMjgxMjUsInkiOjEyOH0seyJ4IjoyOTcuMjgxMjUsInkiOjEyOH0seyJ4IjozODMuMDkwODA2OTM0OTMxNSwieSI6MjM1fV0="/><path id="L_T2_Upgrade_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="M222.281 232h50c8.334 0 16.667 0 24.373 1.27 7.706 1.269 14.784 3.808 18.323 5.078l3.539 1.269" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T2_Upgrade_0" data-points="W3sieCI6MjIyLjI4MTI1LCJ5IjoyMzJ9LHsieCI6MjQ3LjI4MTI1LCJ5IjoyMzJ9LHsieCI6MjcyLjI4MTI1LCJ5IjoyMzJ9LHsieCI6Mjk3LjI4MTI1LCJ5IjoyMzJ9LHsieCI6MzIyLjI4MTI1LCJ5IjoyNDAuOTY3NzcyMDY5MTI2NTd9XQ=="/><path id="L_T3_Upgrade_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="M190.188 336h82.093c8.334 0 16.667 0 27.484-3.521s24.116-10.564 30.766-14.086l6.65-3.521" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T3_Upgrade_0" data-points="W3sieCI6MTkwLjE4NzUsInkiOjMzNn0seyJ4IjoyNDcuMjgxMjUsInkiOjMzNn0seyJ4IjoyNzIuMjgxMjUsInkiOjMzNn0seyJ4IjoyOTcuMjgxMjUsInkiOjMzNn0seyJ4IjozNDAuNzE2MzU1ODQ2Nzc0MiwieSI6MzEzfV0="/><path id="L_T4_Upgrade_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="M206.234 440h66.047c8.334 0 16.667 0 35.379-20.622s47.803-61.866 62.348-82.487l14.546-20.622" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_T4_Upgrade_0" data-points="W3sieCI6MjA2LjIzNDM3NSwieSI6NDQwfSx7IngiOjI0Ny4yODEyNSwieSI6NDQwfSx7IngiOjI3Mi4yODEyNSwieSI6NDQwfSx7IngiOjI5Ny4yODEyNSwieSI6NDQwfSx7IngiOjM4Ni44NTkwNDU1NTcyMjg5LCJ5IjozMTN9XQ=="/><path id="L_Upgrade_T5_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="m438.15 235 15.551-25.5c15.55-25.5 46.651-76.5 66.368-102S548.12 82 556.453 82h46.539" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Upgrade_T5_0" data-points="W3sieCI6NDM4LjE1MDI2ODU1NDY4NzUsInkiOjIzNX0seyJ4Ijo1MzEuNDUzMTI1LCJ5Ijo4Mn0seyJ4Ijo1NTYuNDUzMTI1LCJ5Ijo4Mn0seyJ4Ijo1ODEuNDUzMTI1LCJ5Ijo4Mn0seyJ4Ijo2MDYuOTkyMTg3NSwieSI6ODJ9XQ=="/><path id="L_Upgrade_T6_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="m485.716 235 7.623-4.167c7.623-4.166 22.869-12.5 34.658-16.666S548.12 210 556.453 210h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Upgrade_T6_0" data-points="W3sieCI6NDg1LjcxNjQzMDY2NDA2MjUsInkiOjIzNX0seyJ4Ijo1MzEuNDUzMTI1LCJ5IjoyMTB9LHsieCI6NTU2LjQ1MzEyNSwieSI6MjEwfSx7IngiOjU4MS40NTMxMjUsInkiOjIxMH0seyJ4Ijo2MDYuNDUzMTI1LCJ5IjoyMTB9XQ=="/><path id="L_Upgrade_T7_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="m485.716 313 7.623 4.167c7.623 4.166 22.869 12.5 34.658 16.666S548.12 338 556.453 338h46.539" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Upgrade_T7_0" data-points="W3sieCI6NDg1LjcxNjQzMDY2NDA2MjUsInkiOjMxM30seyJ4Ijo1MzEuNDUzMTI1LCJ5IjozMzh9LHsieCI6NTU2LjQ1MzEyNSwieSI6MzM4fSx7IngiOjU4MS40NTMxMjUsInkiOjMzOH0seyJ4Ijo2MDYuOTkyMTg3NSwieSI6MzM4fV0="/><path id="L_Upgrade_T8_0" marker-end="url(#mermaid-fnx7qaf1x95_flowchart-v2-pointEnd)" d="m438.15 313 15.551 25.5c15.55 25.5 46.651 76.5 66.368 102S548.12 466 556.453 466h60.735" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Upgrade_T8_0" data-points="W3sieCI6NDM4LjE1MDI2ODU1NDY4NzUsInkiOjMxM30seyJ4Ijo1MzEuNDUzMTI1LCJ5Ijo0NjZ9LHsieCI6NTU2LjQ1MzEyNSwieSI6NDY2fSx7IngiOjU4MS40NTMxMjUsInkiOjQ2Nn0seyJ4Ijo2MjEuMTg3NSwieSI6NDY2fV0="/></g><g class="nodes"><g id="flowchart-T1-0" class="node default"><path d="M46.344 101h162.594v54H46.344z" class="basic label-container"/><rect class="label" transform="translate(76.344 116)"/></g><g id="flowchart-T2-1" class="node default"><path d="M33 205h189.28v54H33z" class="basic label-container"/><rect class="label" transform="translate(63 220)"/></g><g id="flowchart-T3-2" class="node default"><path d="M65.094 309h125.094v54H65.094z" class="basic label-container"/><rect class="label" transform="translate(95.094 324)"/></g><g id="flowchart-T4-3" class="node default"><path d="M49.047 413h157.188v54H49.047z" class="basic label-container"/><rect class="label" transform="translate(79.047 428)"/></g><g id="flowchart-Upgrade-4" class="node default"><path d="M322.281 235h184.172v78H322.281z" class="basic label-container"/><rect class="label" transform="translate(352.281 250)"/></g><g id="flowchart-T5-5" class="node default"><path d="M606.992 43h188.203v78H606.992z" class="basic label-container"/><rect class="label" transform="translate(636.992 58)"/></g><g id="flowchart-T6-6" class="node default"><path d="M606.453 171h189.28v78h-189.28z" class="basic label-container"/><rect class="label" transform="translate(636.453 186)"/></g><g id="flowchart-T7-7" class="node default"><path d="M606.992 299h188.203v78H606.992z" class="basic label-container"/><rect class="label" transform="translate(636.992 314)"/></g><g id="flowchart-T8-8" class="node default"><path d="M621.188 427H781v78H621.188z" class="basic label-container"/><rect class="label" transform="translate(651.188 442)"/></g></g></g></svg>
</div>

### Integration Test Structure

Integration tests are written in BATS (Bash Automated Testing System) and TypeScript. The DockerNet upgrade workflow uses them to validate functionality:

```
# Run Part 1 - Tests before upgrade
make UPGRADE_OLD_VERSION=v{N-1} UPGRADE_NAME=v{N} start-docker-all
make start-upgrade-integration-tests

# This runs selected integration tests like:
# - IBC transfers
# - Liquid staking basic flow
# - Validator operations
# Then submits upgrade proposal at height 500

# Wait for upgrade height (monitor logs)

# Run Part 2 - Tests after upgrade
make finish-upgrade-integration-tests

# This runs the same tests again to verify:
# - Existing features still work
# - New upgrade features work correctly
```

**Sources:** [Makefile151-156](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L151-L156) [dockernet/upgrades/README.md33-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L33-L57)

## Upgrade Testing Best Practices

### Pre-Testing Checklist

Before beginning upgrade testing:

| Task | Description | Why |
| --- | --- | --- |
| **Review upgrade handler** | Understand all state changes | Helps anticipate state diffs |
| **Check migration functions** | Review module migrations | Identifies consensus version changes |
| **Document expected changes** | List intentional state modifications | Facilitates validation |
| **Verify old binary builds** | Ensure old version compiles | Required for Cosmovisor setup |
| **Test with recent state** | Use fresh state export | Catches recent edge cases |

### Testing Sequence

The recommended testing sequence ensures thorough validation:

1. **Unit tests**: Run upgrade handler unit tests
2. **LocalStride test**: Test with mainnet state export
3. **State comparison**: Validate state diffs
4. **DockerNet test**: Test with multi-chain environment
5. **Integration tests**: Verify feature functionality
6. **Final validation**: Review all test results

### Common Issues and Solutions

| Issue | Symptom | Solution |
| --- | --- | --- |
| **Genesis mismatch** | Node fails to start after testnetify | Verify validator power calculations in testnetify.py |
| **Out of memory** | Docker crash during state export | Increase Docker memory allocation to 15GB+ |
| **Peer connection fails** | Nodes don't sync | Run `make localnet-state-export-peer` after first start |
| **Unexpected state diffs** | Comparison shows unintended changes | Review migration functions and upgrade handler |
| **Cosmovisor not upgrading** | Node doesn't restart at upgrade height | Check upgrade name matches exactly |

### State Comparison Tips

When validating state differences:

1. **Start broad**: Look for modules with unexpected changes
2. **Drill down**: Examine specific records that changed
3. **Check timestamps**: Many diffs are due to epoch progression
4. **Validate math**: Ensure balance changes are correct
5. **Document decisions**: Add comments for each expected diff

Example validation from v25 upgrade:

```
// Confirm redemption rate bounds were updated correctly
func (s *UpgradeTestSuite) SetupTestUpdateRedemptionRateBounds() func() {
    testCases := []UpdateRedemptionRateBounds{
        {
            ChainId:                        "chain-0",
            CurrentRedemptionRate:          sdkmath.LegacyMustNewDecFromStr("1.0"),
            ExpectedMinOuterRedemptionRate: sdkmath.LegacyMustNewDecFromStr("0.95"),
            ExpectedMaxOuterRedemptionRate: sdkmath.LegacyMustNewDecFromStr("1.10"),
        },
        // ... more test cases
    }
    
    return func() {
        for _, tc := range testCases {
            hostZone, found := s.App.StakeibcKeeper.GetHostZone(s.Ctx, tc.ChainId)
            s.Require().True(found)
            s.Require().Equal(tc.ExpectedMinOuterRedemptionRate, hostZone.MinRedemptionRate)
            s.Require().Equal(tc.ExpectedMaxOuterRedemptionRate, hostZone.MaxRedemptionRate)
        }
    }
}
```

**Sources:** [app/upgrades/v25/upgrades\_test.go141-185](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L141-L185) [app/upgrades/v24/upgrades\_test.go269-313](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L269-L313)

### Resource Requirements

Testing environments have different resource requirements:

| Environment | RAM | Disk | CPU | Network |
| --- | --- | --- | --- | --- |
| **LocalStride (clean)** | 2GB | 10GB | 2 cores | Optional |
| **LocalStride (state-export)** | 15GB+ | 50GB | 4 cores | Optional |
| **DockerNet** | 8GB | 30GB | 4 cores | Optional |
| **Mainnet state export node** | 32GB | 200GB | 8 cores | Required |

The mainnet state export is the most resource-intensive operation and should be performed on a dedicated machine like `biggie-smalls`.

**Sources:** [testutil/localstride/README.md77-81](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L77-L81)
