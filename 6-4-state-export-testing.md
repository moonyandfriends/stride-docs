# State-Export Testing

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

State-export testing is a methodology for testing blockchain upgrades using real mainnet state data. This document covers the infrastructure, processes, and workflows for exporting mainnet state, transforming it into a local testnet, executing upgrades, and validating results. This approach ensures that upgrade handlers work correctly with actual production data before deployment.

For information about testing upgrades in DockerNet's multi-chain environment, see [DockerNet Integration Tests](/6-3-dockernet-integration-tests). For general testing infrastructure, see [Testing Infrastructure](/6-2-testing-infrastructure). For the upgrade system architecture, see [Upgrade System](/7-1-upgrade-system).

---

## Overview

State-export testing creates a local testnet that mirrors mainnet state at a specific block height. The process involves:

1. **State Export**: Taking a snapshot of mainnet blockchain state using `strided export`
2. **State Transformation**: Converting mainnet genesis into a testnet-compatible format using `testnetify.py`
3. **Local Execution**: Running validators with the transformed state
4. **Upgrade Testing**: Submitting and executing upgrade proposals
5. **State Validation**: Comparing state before and after upgrades to detect unintended changes

This methodology provides high-fidelity testing that cannot be achieved with synthetic test data, catching edge cases related to accumulated state, deprecated fields, and migration logic.

**Sources**: [testutil/localstride/README.md75-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L175) [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254)

---

## State-Export Testing Workflow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-ac6p7r3b81s" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-ac6p7r3b81s .edge-thickness-normal{stroke-width:1px}#mermaid-ac6p7r3b81s .edge-pattern-solid{stroke-dasharray:0}#mermaid-ac6p7r3b81s .marker{fill:#999;stroke:#999}#mermaid-ac6p7r3b81s .marker.cross{stroke:#999}#mermaid-ac6p7r3b81s .label,#mermaid-ac6p7r3b81s svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-ac6p7r3b81s svg{font-size:16px}#mermaid-ac6p7r3b81s .label{color:#333}#mermaid-ac6p7r3b81s .node circle,#mermaid-ac6p7r3b81s .node path,#mermaid-ac6p7r3b81s .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-ac6p7r3b81s .node .label{text-align:center}#mermaid-ac6p7r3b81s .flowchart-link{stroke:#999;fill:none}#mermaid-ac6p7r3b81s .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-ac6p7r3b81s :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-ac6p7r3b81s_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ac6p7r3b81s_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ac6p7r3b81s_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ac6p7r3b81s_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ac6p7r3b81s_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-ac6p7r3b81s_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph4" d="M8 2432h590.887v280H8z" class="cluster" data-look="classic"/><path id="subGraph3" d="M127.887 1486h330v896h-330z" class="cluster" data-look="classic"/><path id="subGraph2" d="M29.973 924H556.36v512H29.973z" class="cluster" data-look="classic"/><path id="subGraph1" d="M142.871 442h300.031v432H142.871z" class="cluster" data-look="classic"/><path id="subGraph0" d="M127.887 8h330v384h-330z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_MainnetNode_ExportCmd_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 111v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MainnetNode_ExportCmd_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxMTF9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoxMzZ9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoxNjF9XQ=="/><path id="L_ExportCmd_StateExport_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 239v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ExportCmd_StateExport_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoyMzl9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoyNjR9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoyODl9XQ=="/><path id="L_StateExport_TestnetifyScript_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 367v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StateExport_TestnetifyScript_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjozNjd9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjozOTJ9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo0MTd9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo0NDJ9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo0Njd9XQ=="/><path id="L_TestnetifyScript_ConfigUpdates_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 521v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_TestnetifyScript_ConfigUpdates_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5Ijo1MjF9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo1NDZ9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo1NzF9XQ=="/><path id="L_ConfigUpdates_TestnetGenesis_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 721v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ConfigUpdates_TestnetGenesis_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5Ijo3MjF9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo3NDZ9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo3NzF9XQ=="/><path id="L_TestnetGenesis_DockerBuild_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 849v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_TestnetGenesis_DockerBuild_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5Ijo4NDl9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo4NzR9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo4OTl9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo5MjR9LHsieCI6MjkyLjg4NjcxODc1LCJ5Ijo5NDl9XQ=="/><path id="L_DockerBuild_StartNodes_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1027v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DockerBuild_StartNodes_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxMDI3fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTA1Mn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjEwNzd9XQ=="/><path id="L_StartNodes_Stride1_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="m221.511 1155-7.625 4.167c-7.626 4.166-22.877 12.5-30.503 20.166-7.625 7.667-7.625 14.667-7.625 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StartNodes_Stride1_0" data-points="W3sieCI6MjIxLjUxMTI5MTUwMzkwNjI1LCJ5IjoxMTU1fSx7IngiOjE3NS43NTc4MTI1LCJ5IjoxMTgwfSx7IngiOjE3NS43NTc4MTI1LCJ5IjoxMjA1fV0="/><path id="L_StartNodes_Stride2_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="m364.262 1155 7.626 4.167c7.625 4.166 22.876 12.5 30.502 20.166s7.626 14.667 7.626 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StartNodes_Stride2_0" data-points="W3sieCI6MzY0LjI2MjE0NTk5NjA5Mzc1LCJ5IjoxMTU1fSx7IngiOjQxMC4wMTU2MjUsInkiOjExODB9LHsieCI6NDEwLjAxNTYyNSwieSI6MTIwNX1d"/><path id="L_Stride1_PeerNodes_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M175.758 1283v4.167c0 4.166 0 12.5 7.04 20.513 7.041 8.014 21.122 15.708 28.163 19.555l7.04 3.847" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Stride1_PeerNodes_0" data-points="W3sieCI6MTc1Ljc1NzgxMjUsInkiOjEyODN9LHsieCI6MTc1Ljc1NzgxMjUsInkiOjEzMDh9LHsieCI6MjIxLjUxMTI5MTUwMzkwNjI1LCJ5IjoxMzMzfV0="/><path id="L_Stride2_PeerNodes_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M410.016 1283v4.167c0 4.166 0 12.5-7.041 20.513-7.04 8.014-21.122 15.708-28.162 19.555l-7.041 3.847" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Stride2_PeerNodes_0" data-points="W3sieCI6NDEwLjAxNTYyNSwieSI6MTI4M30seyJ4Ijo0MTAuMDE1NjI1LCJ5IjoxMzA4fSx7IngiOjM2NC4yNjIxNDU5OTYwOTM3NSwieSI6MTMzM31d"/><path id="L_PeerNodes_BeforeExport_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1411v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_PeerNodes_BeforeExport_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxNDExfSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTQzNn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjE0NjF9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoxNDg2fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTUxMX1d"/><path id="L_BeforeExport_SubmitUpgrade_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1589v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeExport_SubmitUpgrade_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxNTg5fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTYxNH0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjE2Mzl9XQ=="/><path id="L_SubmitUpgrade_UpgradeHeight_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1717v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SubmitUpgrade_UpgradeHeight_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxNzE3fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTc0Mn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjE3Njd9XQ=="/><path id="L_UpgradeHeight_NodeCrash_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1821v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpgradeHeight_NodeCrash_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxODIxfSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTg0Nn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjE4NzF9XQ=="/><path id="L_NodeCrash_RebuildBinary_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 1949v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_NodeCrash_RebuildBinary_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoxOTQ5fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MTk3NH0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjE5OTl9XQ=="/><path id="L_RebuildBinary_RestartNodes_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 2101v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RebuildBinary_RestartNodes_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoyMTAxfSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MjEyNn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjIxNTF9XQ=="/><path id="L_RestartNodes_AfterExport_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 2229v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RestartNodes_AfterExport_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoyMjI5fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MjI1NH0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjIyNzl9XQ=="/><path id="L_AfterExport_CompareScript_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="M292.887 2357v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AfterExport_CompareScript_0" data-points="W3sieCI6MjkyLjg4NjcxODc1LCJ5IjoyMzU3fSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MjM4Mn0seyJ4IjoyOTIuODg2NzE4NzUsInkiOjI0MDd9LHsieCI6MjkyLjg4NjcxODc1LCJ5IjoyNDMyfSx7IngiOjI5Mi44ODY3MTg3NSwieSI6MjQ1N31d"/><path id="L_CompareScript_ExpectedDiffs_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="m223.369 2511-10.728 4.167c-10.729 4.166-32.185 12.5-42.913 20.166S159 2550 159 2553.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CompareScript_ExpectedDiffs_0" data-points="W3sieCI6MjIzLjM2ODYxNDc4MzY1Mzg0LCJ5IjoyNTExfSx7IngiOjE1OSwieSI6MjUzNn0seyJ4IjoxNTksInkiOjI1NjF9XQ=="/><path id="L_CompareScript_UnexpectedDiffs_0" marker-end="url(#mermaid-ac6p7r3b81s_flowchart-v2-pointEnd)" d="m362.405 2511 10.728 4.167c10.728 4.166 32.184 12.5 42.912 22.166s10.728 20.667 10.728 26.167v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CompareScript_UnexpectedDiffs_0" data-points="W3sieCI6MzYyLjQwNDgyMjcxNjM0NjIsInkiOjI1MTF9LHsieCI6NDI2Ljc3MzQzNzUsInkiOjI1MzZ9LHsieCI6NDI2Ljc3MzQzNzUsInkiOjI1NzN9XQ=="/></g><g class="nodes"><g id="flowchart-MainnetNode-0" class="node default"><path d="M212.168 33h161.438v78H212.168z" class="basic label-container"/><rect class="label" transform="translate(242.168 48)"/></g><g id="flowchart-ExportCmd-1" class="node default"><path d="M162.887 161h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 176)"/></g><g id="flowchart-StateExport-2" class="node default"><path d="M170.403 289h244.969v78h-244.97z" class="basic label-container"/><rect class="label" transform="translate(200.402 304)"/></g><g id="flowchart-TestnetifyScript-3" class="node default"><path d="M218.223 467H367.55v54H218.223z" class="basic label-container"/><rect class="label" transform="translate(248.223 482)"/></g><g id="flowchart-ConfigUpdates-4" class="node default"><path d="M177.87 571h230.032v150H177.87z" class="basic label-container"/><rect class="label" transform="translate(207.871 586)"/></g><g id="flowchart-TestnetGenesis-5" class="node default"><path d="M186.489 771h212.797v78H186.489z" class="basic label-container"/><rect class="label" transform="translate(216.488 786)"/></g><g id="flowchart-DockerBuild-6" class="node default"><path d="M162.887 949h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 964)"/></g><g id="flowchart-StartNodes-7" class="node default"><path d="M162.887 1077h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 1092)"/></g><g id="flowchart-Stride1-8" class="node default"><path d="M84.188 1205h183.14v78H84.189z" class="basic label-container"/><rect class="label" transform="translate(114.188 1220)"/></g><g id="flowchart-Stride2-9" class="node default"><path d="M317.328 1205h185.375v78H317.328z" class="basic label-container"/><rect class="label" transform="translate(347.328 1220)"/></g><g id="flowchart-PeerNodes-10" class="node default"><path d="M162.887 1333h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 1348)"/></g><g id="flowchart-BeforeExport-11" class="node default"><path d="M162.887 1511h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 1526)"/></g><g id="flowchart-SubmitUpgrade-12" class="node default"><path d="M162.887 1639h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 1654)"/></g><g id="flowchart-UpgradeHeight-13" class="node default"><path d="M175.012 1767h235.75v54h-235.75z" class="basic label-container"/><rect class="label" transform="translate(205.012 1782)"/></g><g id="flowchart-NodeCrash-14" class="node default"><path d="M162.887 1871h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 1886)"/></g><g id="flowchart-RebuildBinary-15" class="node default"><path d="M162.887 1999h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 2014)"/></g><g id="flowchart-RestartNodes-16" class="node default"><path d="M162.887 2151h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 2166)"/></g><g id="flowchart-AfterExport-17" class="node default"><path d="M162.887 2279h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(192.887 2294)"/></g><g id="flowchart-CompareScript-18" class="node default"><path d="M148.66 2457h288.453v54H148.66z" class="basic label-container"/><rect class="label" transform="translate(178.66 2472)"/></g><g id="flowchart-ExpectedDiffs-19" class="node default"><path d="M71.227 2561h175.547v126H71.227z" class="basic label-container"/><rect class="label" transform="translate(101.227 2576)"/></g><g id="flowchart-UnexpectedDiffs-20" class="node default"><path d="M296.773 2573h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(326.773 2588)"/></g></g></g></svg>
</div>

**Sources**: [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85)

---

## File Structure and Components

### Directory Layout

```
testutil/localstride/state-export/
├── docker-compose.yml              # Container orchestration
├── scripts/
│   ├── start.sh                   # Node initialization and startup
│   ├── testnetify.py              # State transformation logic
│   ├── submit_upgrade.sh          # Upgrade proposal submission
│   ├── update_peers.sh            # Node peering configuration
│   └── compare_before_after_state.py  # State diff validation
└── state_export.json              # Input: mainnet state export
```

### Key Components

| Component | File | Purpose |
| --- | --- | --- |
| Docker Compose | [docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docker-compose.yml#L1-L39) | Defines two stride validators (stride1, stride2) with persistent volumes |
| Start Script | [start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/start.sh#L1-L85) | Initializes node, runs testnetify, configures settings, starts validator |
| Testnetify | [testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testnetify.py#L1-L387) | Transforms mainnet state to testnet format with validator/account replacement |
| Upgrade Script | [submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/submit_upgrade.sh#L1-L69) | Submits software upgrade proposal and votes |
| Peer Script | [update\_peers.sh1-28](https://github.com/moonyandfriends/stride/blob/fec6f9e4/update_peers.sh#L1-L28) | Configures persistent peers between stride1 and stride2 |
| Comparison Script | [compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/compare_before_after_state.py#L1-L108) | Recursively diffs state exports to identify changes |

**Sources**: [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39) [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387)

---

## The Testnetify Transformation Process

### Core Transformation Logic

The `testnetify.py` script performs critical state transformations to make mainnet state runnable as a testnet:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-mtllfaye1lg" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-mtllfaye1lg .edge-thickness-normal{stroke-width:1px}#mermaid-mtllfaye1lg .edge-pattern-solid{stroke-dasharray:0}#mermaid-mtllfaye1lg .marker{fill:#999;stroke:#999}#mermaid-mtllfaye1lg .marker.cross{stroke:#999}#mermaid-mtllfaye1lg .label,#mermaid-mtllfaye1lg svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-mtllfaye1lg svg{font-size:16px}#mermaid-mtllfaye1lg .label{color:#333}#mermaid-mtllfaye1lg .node circle,#mermaid-mtllfaye1lg .node path,#mermaid-mtllfaye1lg .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-mtllfaye1lg .node .label{text-align:center}#mermaid-mtllfaye1lg .flowchart-link{stroke:#999;fill:none}#mermaid-mtllfaye1lg .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-mtllfaye1lg :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-mtllfaye1lg_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mtllfaye1lg_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mtllfaye1lg_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mtllfaye1lg_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-mtllfaye1lg_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-mtllfaye1lg_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="Output" d="M286.375 2884h257.797v232H286.375z" class="cluster" data-look="classic"/><path id="subGraph5" d="M249.609 2450h331.328v384H249.609z" class="cluster" data-look="classic"/><path id="subGraph4" d="M225.758 1648h379.031v752H225.758z" class="cluster" data-look="classic"/><path id="subGraph3" d="M245.094 1142h340.359v456H245.094z" class="cluster" data-look="classic"/><path id="subGraph2" d="M97.328 516H748.34v576H97.328z" class="cluster" data-look="classic"/><path id="subGraph1" d="M8 290h861.375v176H8z" class="cluster" data-look="classic"/><path id="subGraph0" d="M97.328 8H748.34v232H97.328z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_InputGenesis_LoadJSON_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M426.98 111v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_InputGenesis_LoadJSON_0" data-points="W3sieCI6NDI2Ljk4MDQ2ODc1LCJ5IjoxMTF9LHsieCI6NDI2Ljk4MDQ2ODc1LCJ5IjoxMzZ9LHsieCI6NDI2Ljk4MDQ2ODc1LCJ5IjoxNjF9XQ=="/><path id="L_LoadJSON_ChainID_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="m358.582 200.822-34.833 6.53c-34.832 6.529-104.498 19.589-139.33 30.285s-34.833 19.03-34.833 27.363v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LoadJSON_ChainID_0" data-points="W3sieCI6MzU4LjU4MjAzMTI1LCJ5IjoyMDAuODIxODc3Njg0MzY3NjV9LHsieCI6MTQ5LjU4NTkzNzUsInkiOjI0MH0seyJ4IjoxNDkuNTg1OTM3NSwieSI6MjY1fSx7IngiOjE0OS41ODU5Mzc1LCJ5IjoyOTB9LHsieCI6MTQ5LjU4NTkzNzUsInkiOjMzOX1d"/><path id="L_LoadJSON_GovParams_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="m420.902 215-.938 4.167c-.938 4.166-2.814 12.5-3.752 20.833-.939 8.333-.939 16.667-.939 25v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LoadJSON_GovParams_0" data-points="W3sieCI6NDIwLjkwMTgxNzkwODY1Mzg3LCJ5IjoyMTV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI0MH0seyJ4Ijo0MTUuMjczNDM3NSwieSI6MjY1fSx7IngiOjQxNS4yNzM0Mzc1LCJ5IjoyOTB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjMzOX1d"/><path id="L_LoadJSON_EpochParams_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="m495.379 200.822 34.833 6.53c34.832 6.529 104.498 19.589 139.33 30.285s34.833 19.03 34.833 27.363v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LoadJSON_EpochParams_0" data-points="W3sieCI6NDk1LjM3ODkwNjI1LCJ5IjoyMDAuODIxODc3Njg0MzY3NjV9LHsieCI6NzA0LjM3NSwieSI6MjQwfSx7IngiOjcwNC4zNzUsInkiOjI2NX0seyJ4Ijo3MDQuMzc1LCJ5IjoyOTB9LHsieCI6NzA0LjM3NSwieSI6MzE1fV0="/><path id="L_ChainID_OldValidator_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M149.586 417v74c0 8.333 0 16.667 21.991 29.11 21.99 12.444 65.972 28.998 87.962 37.274l21.991 8.277" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ChainID_OldValidator_0" data-points="W3sieCI6MTQ5LjU4NTkzNzUsInkiOjQxN30seyJ4IjoxNDkuNTg1OTM3NSwieSI6NDY2fSx7IngiOjE0OS41ODU5Mzc1LCJ5Ijo0OTF9LHsieCI6MTQ5LjU4NTkzNzUsInkiOjUxNn0seyJ4IjoyODUuMjczNDM3NSwieSI6NTY3LjA3MDMzNjM5MTQzNzN9XQ=="/><path id="L_GovParams_OldValidator_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 417v120" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GovParams_OldValidator_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjQxN30seyJ4Ijo0MTUuMjczNDM3NSwieSI6NDY2fSx7IngiOjQxNS4yNzM0Mzc1LCJ5Ijo0OTF9LHsieCI6NDE1LjI3MzQzNzUsInkiOjUxNn0seyJ4Ijo0MTUuMjczNDM3NSwieSI6NTQxfV0="/><path id="L_EpochParams_OldValidator_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M704.375 441v50c0 8.333 0 16.667-25.887 29.788s-77.661 31.029-103.547 39.983l-25.887 8.955" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EpochParams_OldValidator_0" data-points="W3sieCI6NzA0LjM3NSwieSI6NDQxfSx7IngiOjcwNC4zNzUsInkiOjQ2Nn0seyJ4Ijo3MDQuMzc1LCJ5Ijo0OTF9LHsieCI6NzA0LjM3NSwieSI6NTE2fSx7IngiOjU0NS4yNzM0Mzc1LCJ5Ijo1NzEuMDMzMTAzNjM0NjQ0fV0="/><path id="L_OldValidator_ValidatorReplace_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 691v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OldValidator_ValidatorReplace_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjY5MX0seyJ4Ijo0MTUuMjczNDM3NSwieSI6NzE2fSx7IngiOjQxNS4yNzM0Mzc1LCJ5Ijo3NDF9XQ=="/><path id="L_ValidatorReplace_NewValidator_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 891v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidatorReplace_NewValidator_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjg5MX0seyJ4Ijo0MTUuMjczNDM3NSwieSI6OTE2fSx7IngiOjQxNS4yNzM0Mzc1LCJ5Ijo5NDF9XQ=="/><path id="L_NewValidator_OldAccount_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 1067v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_NewValidator_OldAccount_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjEwNjd9LHsieCI6NDE1LjI3MzQzNzUsInkiOjEwOTJ9LHsieCI6NDE1LjI3MzQzNzUsInkiOjExMTd9LHsieCI6NDE1LjI3MzQzNzUsInkiOjExNDJ9LHsieCI6NDE1LjI3MzQzNzUsInkiOjExNjd9XQ=="/><path id="L_OldAccount_AccountReplace_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 1245v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OldAccount_AccountReplace_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjEyNDV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjEyNzB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjEyOTV9XQ=="/><path id="L_AccountReplace_NewAccount_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 1445v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AccountReplace_NewAccount_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjE0NDV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE0NzB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE0OTV9XQ=="/><path id="L_NewAccount_CalcBonded_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 1573v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_NewAccount_CalcBonded_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjE1NzN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE1OTh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE2MjN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE2NDh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE2NzN9XQ=="/><path id="L_CalcBonded_CalcUnbonded_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 1823v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CalcBonded_CalcUnbonded_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjE4MjN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE4NDh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjE4NzN9XQ=="/><path id="L_CalcUnbonded_UpdatePools_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2023v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CalcUnbonded_UpdatePools_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjIwMjN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjIwNDh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjIwNzN9XQ=="/><path id="L_UpdatePools_UpdateSupply_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2199v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdatePools_UpdateSupply_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjIxOTl9LHsieCI6NDE1LjI3MzQzNzUsInkiOjIyMjR9LHsieCI6NDE1LjI3MzQzNzUsInkiOjIyNDl9XQ=="/><path id="L_UpdateSupply_InitValSet_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2375v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateSupply_InitValSet_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjIzNzV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI0MDB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI0MjV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI0NTB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI0NzV9XQ=="/><path id="L_InitValSet_ProviderFee_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2553v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_InitValSet_ProviderFee_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjI1NTN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI1Nzh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI2MDN9XQ=="/><path id="L_ProviderFee_EnableConsumer_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2705v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ProviderFee_EnableConsumer_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjI3MDV9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI3MzB9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI3NTV9XQ=="/><path id="L_EnableConsumer_WriteJSON_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2809v96" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EnableConsumer_WriteJSON_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjI4MDl9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI4MzR9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI4NTl9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI4ODR9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI5MDl9XQ=="/><path id="L_WriteJSON_OutputGenesis_0" marker-end="url(#mermaid-mtllfaye1lg_flowchart-v2-pointEnd)" d="M415.273 2963v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_WriteJSON_OutputGenesis_0" data-points="W3sieCI6NDE1LjI3MzQzNzUsInkiOjI5NjN9LHsieCI6NDE1LjI3MzQzNzUsInkiOjI5ODh9LHsieCI6NDE1LjI3MzQzNzUsInkiOjMwMTN9XQ=="/></g><g class="nodes"><g id="flowchart-InputGenesis-0" class="node default"><path d="M330.95 33h192.062v78H330.95z" class="basic label-container"/><rect class="label" transform="translate(360.95 48)"/></g><g id="flowchart-LoadJSON-1" class="node default"><path d="M358.582 161H495.38v54H358.582z" class="basic label-container"/><rect class="label" transform="translate(388.582 176)"/></g><g id="flowchart-ChainID-2" class="node default"><path d="M43 339h213.172v78H43z" class="basic label-container"/><rect class="label" transform="translate(73 354)"/></g><g id="flowchart-GovParams-3" class="node default"><path d="M306.171 339h218.203v78H306.171z" class="basic label-container"/><rect class="label" transform="translate(336.172 354)"/></g><g id="flowchart-EpochParams-4" class="node default"><path d="M574.375 315h260v126h-260z" class="basic label-container"/><rect class="label" transform="translate(604.375 330)"/></g><g id="flowchart-OldValidator-5" class="node default"><path d="M285.273 541h260v150h-260z" class="basic label-container"/><rect class="label" transform="translate(315.273 556)"/></g><g id="flowchart-ValidatorReplace-6" class="node default"><path d="M308.382 741h213.781v150h-213.78z" class="basic label-container"/><rect class="label" transform="translate(338.383 756)"/></g><g id="flowchart-NewValidator-7" class="node default"><path d="M298.023 941h234.5v126h-234.5z" class="basic label-container"/><rect class="label" transform="translate(328.023 956)"/></g><g id="flowchart-OldAccount-8" class="node default"><path d="M280.093 1167h270.36v78h-270.36z" class="basic label-container"/><rect class="label" transform="translate(310.094 1182)"/></g><g id="flowchart-AccountReplace-9" class="node default"><path d="M284.812 1295h260.922v150H284.812z" class="basic label-container"/><rect class="label" transform="translate(314.813 1310)"/></g><g id="flowchart-NewAccount-10" class="node default"><path d="M300.79 1495h228.968v78H300.79z" class="basic label-container"/><rect class="label" transform="translate(330.79 1510)"/></g><g id="flowchart-CalcBonded-11" class="node default"><path d="M285.273 1673h260v150h-260z" class="basic label-container"/><rect class="label" transform="translate(315.273 1688)"/></g><g id="flowchart-CalcUnbonded-12" class="node default"><path d="M285.273 1873h260v150h-260z" class="basic label-container"/><rect class="label" transform="translate(315.273 1888)"/></g><g id="flowchart-UpdatePools-13" class="node default"><path d="M260.757 2073h309.031v126h-309.03z" class="basic label-container"/><rect class="label" transform="translate(290.758 2088)"/></g><g id="flowchart-UpdateSupply-14" class="node default"><path d="M270.953 2249h288.641v126h-288.64z" class="basic label-container"/><rect class="label" transform="translate(300.953 2264)"/></g><g id="flowchart-InitValSet-15" class="node default"><path d="M290.171 2475h250.203v78H290.171z" class="basic label-container"/><rect class="label" transform="translate(320.172 2490)"/></g><g id="flowchart-ProviderFee-16" class="node default"><path d="M284.61 2603h261.327v102H284.61z" class="basic label-container"/><rect class="label" transform="translate(314.61 2618)"/></g><g id="flowchart-EnableConsumer-17" class="node default"><path d="M323.21 2755h184.125v54H323.21z" class="basic label-container"/><rect class="label" transform="translate(353.21 2770)"/></g><g id="flowchart-OutputGenesis-18" class="node default"><path d="M321.375 3013h187.797v78H321.375z" class="basic label-container"/><rect class="label" transform="translate(351.375 3028)"/></g><g id="flowchart-WriteJSON-19" class="node default"><path d="M337.648 2909h155.25v54h-155.25z" class="basic label-container"/><rect class="label" transform="translate(367.648 2924)"/></g></g></g></svg>
</div>

### Key Transformations

The testnetify script implements the following transformations:

**1. Validator Replacement**

The script replaces the mainnet validator "Mendel" with a local test validator, updating all references throughout the state:

- Hex address replacement in all state modules
- Consensus address and pubkey updates in `consensus.validators` and `app_state.staking.validators`
- Voting power increase by `POWER_INCREASE = 1000000000` to ensure majority control
- Delegator shares and tokens increase by `TOKEN_INCREASE = 1000000000000000`

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py56-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L56-L71) [testutil/localstride/state-export/scripts/testnetify.py213-276](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L213-L276)

**2. Account Replacement**

Replaces the associated mainnet account with the test validator account:

- Address and pubkey replacement throughout all modules
- Balance increase by `TOKEN_INCREASE` to ensure sufficient funds for testing
- Delegation shares update to match increased validator tokens

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py73-77](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L73-L77) [testutil/localstride/state-export/scripts/testnetify.py281-289](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L281-L289)

**3. Token Pool Balancing**

Recalculates bonded and not-bonded token pools to maintain supply invariants:

- Sums all bonded validator tokens for `bonded_tokens_pool` balance
- Sums unbonding/unbonded validators plus unbonding delegations for `not_bonded_tokens_pool`
- Adjusts total supply to account for test account increase plus pool adjustments

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py291-357](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L291-L357)

**4. Governance Parameters**

Reduces voting period for faster testing:

- `voting_period`: Default (typically 3-14 days) → `180s` (3 minutes)

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py154-160](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L154-L160)

**5. Epoch Duration Configuration**

Maintains mainnet-like epoch durations:

- `day` epoch: `86400s` (24 hours)
- `stride_epoch`: `21600s` (6 hours)
- Resets `current_epoch_start_time` to current timestamp

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py163-174](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L163-L174) [testutil/localstride/state-export/scripts/testnetify.py29-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L29-L33)

**6. ICS Consumer Configuration**

Sets up Interchain Security consumer chain parameters:

- Copies consensus validators to `app_state.ccvconsumer.provider.initial_val_set`
- Sets `provider_fee_pool_addr_str` to test account
- Enables consumer chain with `enabled: true`

**Sources**: [testutil/localstride/state-export/scripts/testnetify.py358-376](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L358-L376)

---

## Make Targets and Commands

The Makefile provides convenient targets for state-export testing:

| Make Target | Script/Action | Purpose |
| --- | --- | --- |
| `localnet-state-export-init` | Calls `localnet-state-export-clean` and `localnet-state-export-build` | One-command initialization |
| `localnet-state-export-build` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) build` | Builds stride docker image with current code |
| `localnet-state-export-start` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) up` | Starts nodes in foreground (first run initializes) |
| `localnet-state-export-startd` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) up -d` | Starts nodes in detached mode |
| `localnet-state-export-peer` | `bash $(LOCALSTRIDE_HOME)/state-export/scripts/update_peers.sh` | Configures persistent peers between nodes |
| `localnet-state-export-perms` | `sudo chmod -R 777 $(HOME)/.stride1/` | Fixes file permissions for host access |
| `localnet-state-export-upgrade` | `bash $(LOCALSTRIDE_HOME)/state-export/scripts/submit_upgrade.sh` | Submits upgrade proposal (requires `upgrade_name=vX`) |
| `localnet-state-export-stop` | `docker compose -f $(STATE_EXPORT_COMPOSE_FILE) down` | Stops containers, preserves state |
| `localnet-state-export-clean` | `localnet-clean` | Removes `~/.stride1/` and `~/.stride2/` directories |

### Usage Patterns

```
# Initial setup
make localnet-state-export-init

# Start nodes (runs testnetify on first start)
make localnet-state-export-start

# In another terminal, peer nodes together
make localnet-state-export-stop
make localnet-state-export-peer

# Restart with peering configured
make localnet-state-export-startd

# Fix permissions for state export
make localnet-state-export-perms
strided export --home ~/.stride1 > state_export_before.json

# Submit upgrade
make localnet-state-export-upgrade upgrade_name=v29

# After upgrade executes, rebuild with new code
git checkout main
make localnet-state-export-build
make localnet-state-export-start
```

**Sources**: [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) [testutil/localstride/README.md262-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L262-L320)

---

## Docker Compose Configuration

The state-export environment runs two stride validator nodes:

```
services:
  stride1:
    image: stridezone:localstride
    volumes:
      - start.sh → /home/stride/start.sh
      - testnetify.py → /home/stride/testnetify.py
      - state_export.json → /home/stride/state_export.json
      - ~/.stride1/ → /home/stride/.stride/
    ports:
      - 26657:26657  # RPC
      - 26656:26656  # P2P
      - 1317:1317    # REST API
      - 9090:9090    # gRPC
      - 9091:9091    # gRPC Web

  stride2:
    image: stridezone:localstride
    volumes:
      - (same as stride1)
      - ~/.stride2/ → /home/stride/.stride/
    ports:
      - 26658:26656  # P2P (different host port)
```

Both containers:

- Share the same image built from repository root
- Mount startup script, testnetify script, and state export
- Have persistent volumes mapped to host directories
- Run `sudo /bin/bash /home/stride/start.sh` on startup

**Sources**: [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

---

## Node Initialization Process

### Start Script Logic

The `start.sh` script determines whether to initialize or start the node:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-d59sa0hkps" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-d59sa0hkps .edge-thickness-normal{stroke-width:1px}#mermaid-d59sa0hkps .edge-pattern-solid{stroke-dasharray:0}#mermaid-d59sa0hkps .marker{fill:#999;stroke:#999}#mermaid-d59sa0hkps .marker.cross{stroke:#999}#mermaid-d59sa0hkps .label,#mermaid-d59sa0hkps svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-d59sa0hkps svg{font-size:16px}#mermaid-d59sa0hkps .label{color:#333}#mermaid-d59sa0hkps .node circle,#mermaid-d59sa0hkps .node path,#mermaid-d59sa0hkps .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-d59sa0hkps .node .label{text-align:center}#mermaid-d59sa0hkps .flowchart-link{stroke:#999;fill:none}#mermaid-d59sa0hkps .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-d59sa0hkps :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-d59sa0hkps_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-d59sa0hkps_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-d59sa0hkps_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-d59sa0hkps_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-d59sa0hkps_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-d59sa0hkps_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph1" d="M8 358.172h330v304H8z" class="cluster" data-look="classic"/><path id="subGraph0" d="M358 358.172h330v1289H358z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_StartScript_CheckConfig_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M348 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_StartScript_CheckConfig_0" data-points="W3sieCI6MzQ4LCJ5Ijo2Mn0seyJ4IjozNDgsInkiOjg3fSx7IngiOjM0OCwieSI6MTEyfV0="/><path id="L_CheckConfig_InstallPrereqs_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="m398.539 233.633 20.744 14.59c20.743 14.589 62.23 43.769 82.974 64.526C523 333.505 523 345.839 523 355.505v23.667" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckConfig_InstallPrereqs_0" data-points="W3sieCI6Mzk4LjUzOTI0NzgwNTAwNTksInkiOjIzMy42MzI2MjcxOTQ5OTQxMX0seyJ4Ijo1MjMsInkiOjMyMS4xNzE4NzV9LHsieCI6NTIzLCJ5IjozNTguMTcxODc1fSx7IngiOjUyMywieSI6MzgzLjE3MTg3NX1d"/><path id="L_CheckConfig_EditConfigOnly_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="m297.461 233.633-20.744 14.59c-20.743 14.589-62.23 43.769-82.974 64.526C173 333.505 173 345.839 173 357.505v33.667" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckConfig_EditConfigOnly_0" data-points="W3sieCI6Mjk3LjQ2MDc1MjE5NDk5NDEsInkiOjIzMy42MzI2MjcxOTQ5OTQxMX0seyJ4IjoxNzMsInkiOjMyMS4xNzE4NzV9LHsieCI6MTczLCJ5IjozNTguMTcxODc1fSx7IngiOjE3MywieSI6Mzk1LjE3MTg3NX1d"/><path id="L_InstallPrereqs_InitChain_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 461.172v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_InstallPrereqs_InitChain_0" data-points="W3sieCI6NTIzLCJ5Ijo0NjEuMTcxODc1fSx7IngiOjUyMywieSI6NDg2LjE3MTg3NX0seyJ4Ijo1MjMsInkiOjUzNS4xNzE4NzV9XQ=="/><path id="L_InitChain_AddKey_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 613.172v95" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_InitChain_AddKey_0" data-points="W3sieCI6NTIzLCJ5Ijo2MTMuMTcxODc1fSx7IngiOjUyMywieSI6NjYyLjE3MTg3NX0seyJ4Ijo1MjMsInkiOjY4Ny4xNzE4NzV9LHsieCI6NTIzLCJ5Ijo3MTIuMTcxODc1fV0="/><path id="L_AddKey_GetPubkeys_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 790.172v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddKey_GetPubkeys_0" data-points="W3sieCI6NTIzLCJ5Ijo3OTAuMTcxODc1fSx7IngiOjUyMywieSI6ODE1LjE3MTg3NX0seyJ4Ijo1MjMsInkiOjg0MC4xNzE4NzV9XQ=="/><path id="L_GetPubkeys_RunTestnetify_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 966.172v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetPubkeys_RunTestnetify_0" data-points="W3sieCI6NTIzLCJ5Ijo5NjYuMTcxODc1fSx7IngiOjUyMywieSI6OTkxLjE3MTg3NX0seyJ4Ijo1MjMsInkiOjEwMTYuMTcxODc1fV0="/><path id="L_RunTestnetify_EditConfig_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 1166.172v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunTestnetify_EditConfig_0" data-points="W3sieCI6NTIzLCJ5IjoxMTY2LjE3MTg3NX0seyJ4Ijo1MjMsInkiOjExOTEuMTcxODc1fSx7IngiOjUyMywieSI6MTIxNi4xNzE4NzV9XQ=="/><path id="L_EditConfig_SaveNodeId_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 1366.172v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EditConfig_SaveNodeId_0" data-points="W3sieCI6NTIzLCJ5IjoxMzY2LjE3MTg3NX0seyJ4Ijo1MjMsInkiOjEzOTEuMTcxODc1fSx7IngiOjUyMywieSI6MTQxNi4xNzE4NzV9XQ=="/><path id="L_SaveNodeId_PrintInstructions_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M523 1518.172v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SaveNodeId_PrintInstructions_0" data-points="W3sieCI6NTIzLCJ5IjoxNTE4LjE3MTg3NX0seyJ4Ijo1MjMsInkiOjE1NDMuMTcxODc1fSx7IngiOjUyMywieSI6MTU2OC4xNzE4NzV9XQ=="/><path id="L_EditConfigOnly_StartNode_0" marker-end="url(#mermaid-d59sa0hkps_flowchart-v2-pointEnd)" d="M173 449.172v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EditConfigOnly_StartNode_0" data-points="W3sieCI6MTczLCJ5Ijo0NDkuMTcxODc1fSx7IngiOjE3MywieSI6NDg2LjE3MTg3NX0seyJ4IjoxNzMsInkiOjUxMS4xNzE4NzV9XQ=="/></g><g class="nodes"><g id="flowchart-StartScript-0" class="node default"><path d="M290.477 8h115.047v54H290.477z" class="basic label-container"/><rect class="label" transform="translate(320.477 23)"/></g><g id="flowchart-CheckConfig-1" class="node default"><path d="m86.086 0 86.086-86.086-86.086-86.086L0-86.086z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(262.414 284.172)"/><rect class="label" transform="translate(300.914 174.086)"/></g><g id="flowchart-InstallPrereqs-2" class="node default"><path d="M401.266 383.172h243.469v78H401.266z" class="basic label-container"/><rect class="label" transform="translate(431.266 398.172)"/></g><g id="flowchart-InitChain-3" class="node default"><path d="M413.719 535.172h218.563v78H413.719z" class="basic label-container"/><rect class="label" transform="translate(443.719 550.172)"/></g><g id="flowchart-AddKey-4" class="node default"><path d="M393 712.172h260v78H393z" class="basic label-container"/><rect class="label" transform="translate(423 727.172)"/></g><g id="flowchart-GetPubkeys-5" class="node default"><path d="M393 840.172h260v126H393z" class="basic label-container"/><rect class="label" transform="translate(423 855.172)"/></g><g id="flowchart-RunTestnetify-6" class="node default"><path d="M416.242 1016.172h213.516v150H416.242z" class="basic label-container"/><rect class="label" transform="translate(446.242 1031.172)"/></g><g id="flowchart-EditConfig-7" class="node default"><path d="M393.844 1216.172h258.313v150H393.844z" class="basic label-container"/><rect class="label" transform="translate(423.844 1231.172)"/></g><g id="flowchart-SaveNodeId-8" class="node default"><path d="M393 1416.172h260v102H393z" class="basic label-container"/><rect class="label" transform="translate(423 1431.172)"/></g><g id="flowchart-PrintInstructions-9" class="node default"><path d="M401.859 1568.172H644.14v54H401.859z" class="basic label-container"/><rect class="label" transform="translate(431.86 1583.172)"/></g><g id="flowchart-EditConfigOnly-10" class="node default"><path d="M96.5 395.172h153v54h-153z" class="basic label-container"/><rect class="label" transform="translate(126.5 410.172)"/></g><g id="flowchart-StartNode-11" class="node default"><path d="M43 511.172h260v126H43z" class="basic label-container"/><rect class="label" transform="translate(73 526.172)"/></g></g></g></svg>
</div>

### Key Variables

The script uses a hardcoded mnemonic for the test validator:

```
MNEMONIC="deer gaze swear marine one perfect hero twice turkey symbol mushroom hub 
          escape accident prevent rifle horse arena secret endless panel equal rely payment"
CHAIN_ID="localstride"
MONIKER="val"
```

This ensures deterministic addresses across runs:

- Validator operator: `stridevaloper1wal8dgs7whmykpdaz0chan2f54ynythkp6upwa`
- Account address: `stride1wal8dgs7whmykpdaz0chan2f54ynythkz0cazc`

**Sources**: [testutil/localstride/state-export/scripts/start.sh1-85](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L1-L85) [testutil/localstride/state-export/scripts/start.sh8-10](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/start.sh#L8-L10)

---

## Testing Upgrades with State Exports

### Upgrade Testing Workflow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-r9o6j3348bm" aria-roledescription="sequence" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><rect width="166" height="65" x="1000" y="1755" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="1083" y="1787.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1083" dy="0">Governance Module</tspan></text><rect width="150" height="65" x="800" y="1755" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="875" y="1787.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="875" dy="0">Blockchain State</tspan></text><rect width="150" height="65" x="488" y="1755" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="563" y="1787.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="563" dy="0">stride1 Container</tspan></text><rect width="150" height="65" y="1755" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="75" y="1787.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="75" dy="0">Developer</tspan></text><path id="actor3" stroke="#999" stroke-width=".5" d="M1083 65v1690" class="actor-line 200"/><g id="root-3"><rect width="166" height="65" x="1000" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="1083" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1083" dy="0">Governance Module</tspan></text></g><path id="actor2" stroke="#999" stroke-width=".5" d="M875 65v1690" class="actor-line 200"/><g id="root-2"><rect width="150" height="65" x="800" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="875" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="875" dy="0">Blockchain State</tspan></text></g><path id="actor1" stroke="#999" stroke-width=".5" d="M563 65v1690" class="actor-line 200"/><g id="root-1"><rect width="150" height="65" x="488" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="563" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="563" dy="0">stride1 Container</tspan></text></g><path id="actor0" stroke="#999" stroke-width=".5" d="M75 65v1690" class="actor-line 200"/><g id="root-0"><rect width="150" height="65" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="75" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="75" dy="0">Developer</tspan></text></g><style><![CDATA[@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-r9o6j3348bm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px}#mermaid-r9o6j3348bm .actor{stroke:#ccc;fill:#fff}#mermaid-r9o6j3348bm text.actor>tspan{fill:#333;stroke:none}#mermaid-r9o6j3348bm .actor-line{stroke:#ccc}#mermaid-r9o6j3348bm .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#999}#mermaid-r9o6j3348bm .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#999}#mermaid-r9o6j3348bm .labelText>tspan,#mermaid-r9o6j3348bm .messageText{fill:#333;stroke:none}#mermaid-r9o6j3348bm :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif}]]></style><defs><symbol id="computer"><path d="M1 1v6.5h10V1zm9 5.5H2V2h8zm-5.114 3 .233-.5h1.762l.234.5zM12 11H0l1-3h1.052l-.665 2h9.225l-.648-2H11zM9.5 6h-7V2.5h7z"/></symbol></defs><defs><symbol id="database" fill-rule="evenodd" clip-rule="evenodd"><path d="m6.129 0 .128.003.128.002.126.004.126.005.124.006.124.008.123.008.12.009.121.01.12.012.118.012.116.013.116.014.114.016.113.016.111.017.11.018.109.019.106.02.106.02.104.021.102.023.101.023.099.024.097.025.095.026L9.18.4l.091.027.09.028.088.029.086.029.084.03.081.03.08.032.078.032.075.033.037.017.036.016.036.017.035.017.034.018.034.017.034.018.033.017.032.018.032.018.031.018.03.018.03.019.029.018.029.019.027.018.028.02.026.019.026.019.026.019.025.02.024.019.023.02.023.02.022.02.021.02.021.02.02.02.02.02.018.021.018.02.017.021.016.021.016.021.015.021.015.021.013.021.013.021.012.022.012.021.01.022.01.022.01.022.008.021.007.022.007.022.006.022.006.023.004.022.004.022.003.023.002.022v.023L11 1.75v8.523l-.001.022-.002.023-.003.022-.004.023-.004.022-.006.022-.006.022-.006.022-.008.022-.009.022-.009.022-.01.021-.01.022-.012.021-.012.022-.013.021-.013.021-.015.021-.015.021-.016.021-.016.021-.017.02-.018.021-.019.02-.019.021-.02.02-.02.02-.022.02-.022.02-.023.02-.023.02-.024.02-.025.019-.026.02-.026.019-.026.019-.028.019-.027.019-.029.018-.029.019-.03.018-.03.018-.031.018-.032.018-.032.018-.033.018-.034.017-.034.018-.034.017-.035.017-.036.017-.036.017-.037.016-.075.033-.078.032-.08.032-.081.03-.084.03-.086.03-.088.028-.09.028-.091.027-.094.027-.095.025-.097.025-.099.024-.1.023-.103.023-.104.021-.106.02-.107.02-.108.02-.11.018-.111.017-.113.016-.114.015-.116.014-.116.014-.118.012-.12.011-.12.01-.121.01-.123.008-.124.007-.124.006-.126.005-.126.004-.128.003-.128.002h-.258l-.128-.002-.127-.003-.127-.004-.125-.005-.125-.006-.123-.007-.123-.008-.121-.01-.121-.01-.119-.011-.118-.012-.117-.014-.115-.014-.114-.015-.113-.016-.112-.017-.11-.018-.108-.02-.107-.02-.106-.02-.104-.021-.102-.023-.1-.023-.1-.024-.097-.025-.095-.025-.094-.027-.092-.027-.089-.028-.088-.028-.086-.03-.084-.03-.082-.03-.079-.032-.078-.032-.075-.033-.037-.016-.036-.017-.036-.017-.035-.017-.035-.017-.034-.018-.033-.017-.033-.018-.032-.018-.032-.018-.03-.018-.031-.018-.03-.018-.029-.019-.029-.018-.028-.02-.027-.018-.027-.02-.026-.018-.025-.02-.025-.02-.024-.019-.023-.02-.023-.02-.022-.02-.021-.02-.021-.02-.02-.02-.02-.02-.018-.021-.018-.02-.017-.021-.016-.021-.016-.021-.015-.021-.015-.021-.013-.021-.013-.021-.012-.022-.012-.021-.01-.022-.01-.021-.01-.022-.008-.022-.007-.022-.007-.022-.006-.022-.005-.022-.005-.022-.003-.023-.003-.022-.002-.023L1 10.273V1.728l.002-.023.002-.022.003-.023.003-.022.005-.022.005-.023.006-.022.007-.022.007-.022.009-.021.009-.022.01-.022.01-.021.012-.022.012-.022.013-.021.013-.021.015-.021.015-.021.016-.021.016-.021.017-.02.018-.021.018-.02.02-.021.02-.02.02-.02.022-.02.022-.02.023-.02.023-.02.024-.02.025-.019.025-.02.026-.019.027-.019.027-.019.028-.019.029-.018.029-.019.03-.018.03-.018.031-.018.032-.018.032-.018.033-.018.033-.017.034-.017.035-.018.035-.017.036-.017.036-.016.037-.017.075-.033.078-.032.08-.031.081-.031.084-.03.086-.03.088-.028.09-.028L2.82.4l.094-.026.095-.026.098-.025.098-.024.101-.023.102-.023.104-.021.106-.02.107-.02.108-.02.11-.017.112-.017.113-.016.114-.016.115-.014.117-.013.118-.012.119-.012.12-.01.122-.01.123-.007.123-.008.125-.006.125-.005.127-.004.127-.002L5.871 0H6zM1.5 10.25v.015l.002.011.002.011.003.01.003.012.003.01.005.012.004.011.006.011.006.012.006.011.008.012.008.012.008.011.01.012.009.012.01.012.011.013.012.012.012.013.026.024.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.025.053.026.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.023.078.024.08.022.081.023.084.021.085.022.088.02.089.021.092.02.093.019.095.018.097.018.099.017.1.017.103.015.104.015.106.015.108.013.11.013.11.012.114.01.115.01.116.01.118.007.12.008.122.006.123.005.124.004.127.002.128.002L6 11.5h.13l.129-.003.127-.002.125-.004.123-.006.122-.006.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.013.108-.013.106-.014.105-.016.103-.015.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.025.046-.027.044-.026.041-.025.04-.026.037-.026.035-.026.032-.025.03-.026.028-.025.026-.025.011-.012.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V8.187l-.038.027-.04.027-.042.027-.042.026-.044.026-.045.026-.046.026-.048.025-.048.025-.05.024-.051.025-.053.024-.053.023-.054.024-.056.023-.057.022-.057.023-.06.022-.06.021-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.019-.07.017-.07.018-.072.017-.072.016-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 9.028l-.08.012-.081.011-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.003-.091.003-.091.002-.092.001-.092.001h-.185l-.092-.001-.092-.001-.091-.002-.091-.003-.091-.003-.09-.004-.089-.004-.089-.005-.088-.005-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.011L4 9.028l-.08-.013-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.016-.071-.017-.071-.018-.07-.017-.068-.019-.068-.018-.067-.02-.066-.018-.065-.02-.064-.02-.063-.021-.062-.021-.061-.021-.06-.022-.059-.021-.058-.023-.056-.022-.056-.023-.055-.024-.053-.023-.052-.024-.051-.025-.05-.024-.049-.025-.047-.025-.047-.026-.045-.026-.043-.026-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.827v.016l.002.01.002.011.003.011.003.011.003.011.005.011.004.011.006.012.006.011.006.012.008.012.008.011.008.012.01.012.009.012.01.012.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.026.055.025.057.026.059.026.062.025.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.022.085.021.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.011.115.01.116.009.118.008.12.007.122.006.123.005.124.004.127.003.128.001.129.001h.13l.129-.002.127-.003.125-.004.123-.005.122-.006.12-.008.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.025.063-.026.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.025.035-.026.032-.026.03-.025.028-.025.026-.025.011-.012.012-.012.01-.013.01-.012.01-.012.009-.012.008-.012.008-.011.007-.012.006-.012.006-.01.005-.012.005-.012.004-.01.003-.012.003-.01.002-.011.002-.011v-.01l.001-.011v-2.07l-.038.027-.04.027-.042.027-.042.026-.044.027-.045.025-.046.026-.048.025-.048.025-.05.025-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.018-.068.019-.069.018-.07.018-.07.017-.072.017-.072.016-.073.017-.074.015-.075.015-.076.015-.076.014-.077.014-.078.014-.08.013L8 6.194l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.008-.085.008-.087.008-.086.007-.088.006-.087.006-.089.006-.089.004-.09.005-.089.003-.09.004-.091.002-.091.002-.092.002-.092.001h-.185l-.092-.001-.092-.002-.091-.002-.091-.002-.091-.004-.09-.003-.089-.005-.089-.004-.088-.006-.088-.006L4.92 6.3l-.087-.007-.086-.008-.085-.008-.085-.008-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 6.194l-.08-.012-.078-.013-.078-.014-.077-.014-.077-.014-.075-.015-.075-.015-.074-.015-.073-.017-.073-.016-.071-.017-.071-.017-.07-.018-.068-.018-.068-.019-.067-.019-.066-.019-.065-.02-.064-.02-.063-.02-.062-.021-.061-.022-.06-.021-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.023-.052-.025-.051-.024-.05-.025-.049-.025-.047-.025-.047-.026-.045-.025-.043-.027-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.833v.016l.002.01.002.011.003.011.003.01.003.012.005.011.004.011.006.012.006.011.006.012.008.011.008.012.008.012.01.011.009.012.01.013.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.025.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.021.085.022.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.01.115.01.116.01.118.008.12.007.122.006.123.005.124.004.127.003.128.001L6 5.84h.13l.129-.002.127-.003.125-.004.123-.005.122-.007.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.026.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.025.032-.025.03-.026.028-.025.026-.025.011-.012.012-.013.01-.012.01-.012.01-.011.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V2.514l-.038.027-.04.027-.042.026-.042.027-.044.026-.045.026-.046.025-.048.026-.048.025-.05.024-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.018-.07.018-.07.017-.072.017-.072.017-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 3.354l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.002-.091.004-.091.002-.092.001h-.092L6 3.5h-.092l-.092-.001-.092-.001-.091-.003-.091-.002-.091-.003-.09-.004-.089-.004-.089-.006-.088-.004-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 3.354l-.08-.012-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.017-.071-.017-.071-.017-.07-.018-.068-.018-.068-.018-.067-.02-.066-.019-.065-.02-.064-.02-.063-.02L2.505 3l-.061-.021-.06-.022-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.024-.052-.024-.051-.024-.05-.025-.049-.024-.047-.026-.047-.025-.045-.026-.043-.026-.043-.027-.041-.026-.04-.027-.039-.027zM5.87.5l-.128.002-.127.003-.125.004-.124.005-.122.006-.12.007-.119.008-.116.01-.116.01-.113.011-.112.011-.11.013-.108.014-.106.014-.105.015-.102.016-.102.017-.099.017-.097.018-.095.019-.094.019-.091.02-.09.02L3.262.8l-.086.022-.084.021-.082.023-.08.023-.077.023-.076.024-.074.024-.072.024-.069.024-.068.025-.066.025-.063.026-.061.025-.059.026-.057.026-.055.026-.053.026-.05.026-.049.026-.046.026-.044.026-.041.026-.04.026-.037.025-.035.026-.032.026-.03.025-.028.025-.026.025-.011.012-.012.012-.01.012-.01.013-.01.012-.009.012-.008.011-.008.012-.007.012-.006.011-.006.012-.005.012-.005.01-.004.011-.003.012-.003.01-.002.011-.002.011v.01L1.5 1.75v.01l.001.011.002.01.002.011.003.011.003.011.004.011.005.011.005.012.006.011.006.012.007.011.008.012.008.012.01.012.009.012.01.012.01.012.012.012.011.013.026.025.028.025.03.025.032.025.035.026.037.026.04.026.041.026.044.026.046.026.048.026.051.026.053.026.055.026.057.026.059.025.061.026.063.025.066.025.068.025.07.025.071.024.074.024.076.024.077.023.08.023.082.022.084.022.086.021.087.021.09.021.091.02.094.019.095.019.097.018.1.017.1.016.103.016.105.016.106.014.108.013.11.013.112.012.113.011.116.01.116.01.119.007.12.007.122.006.124.006.125.004.127.002L5.87 3h.26l.129-.003.126-.002.125-.004.124-.006.122-.006.12-.007.119-.008.116-.009.116-.01.113-.011.112-.012.11-.013.108-.013.106-.014.105-.016.103-.016.1-.016.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.022.086-.021.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.026.059-.025.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.026.032-.025.03-.025.028-.025.026-.025.011-.013.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.011.006-.012.006-.011.005-.012.005-.01.004-.012.003-.011.003-.01.002-.012.002-.01v-.01l.001-.011v-.01l-.001-.011-.002-.01-.002-.012-.003-.01-.003-.011-.004-.011-.005-.011-.005-.012-.006-.011-.006-.012-.007-.011-.008-.013-.008-.011-.01-.012-.009-.012-.01-.013-.01-.012-.012-.012-.011-.012-.026-.025-.028-.025-.03-.025-.032-.025-.035-.026-.037-.026-.04-.026-.041-.026-.044-.026-.046-.026-.048-.026-.051-.026-.053-.026-.055-.026-.057-.026-.059-.026-.061-.025-.063-.026-.066-.025-.068-.025-.07-.024-.07-.024-.075-.024-.076-.024L9.07.889 8.99.866 8.907.843 8.824.822 8.738.8 8.651.78 8.56.758 8.47.739 8.376.72 8.281.701 8.182.683 8.086.666 7.983.649 7.882.633 7.776.618 7.67.604 7.562.59l-.11-.013L7.34.566 7.227.555l-.116-.01-.116-.01-.119-.008-.12-.007-.122-.006L6.51.51 6.385.505 6.259.502 6.13.5z"/></symbol></defs><defs><symbol id="clock"><path d="M6 1c2.757 0 5 2.243 5 5s-2.243 5-5 5-5-2.243-5-5 2.243-5 5-5m0-1a6 6 0 1 0 0 12A6 6 0 0 0 6 0m2.924 6.23c.101.018.101.166 0 .185-.953.181-3.022.556-3.273.556a.65.65 0 0 1-.65-.65c0-.256.384-2.724.562-3.723.017-.096.156-.09.172.007l.492 3.119z"/></symbol></defs><defs><marker id="arrowhead" orient="auto-start-reverse"><path d="m-1 0 11 5-10 5z" style="fill:#999;stroke:#999"/></marker></defs><defs><marker id="crosshead" orient="auto"><path stroke-width="1pt" d="m1 2 5 5m0-5L1 7" style="fill:#999;stroke:#999;stroke-dasharray:0,0"/></marker></defs><defs><marker id="filled-head" orient="auto"><path d="m18 7-9 6 5-6-5-6Z"/></marker></defs><defs><marker id="sequencenumber" orient="auto" style="fill:#999"><circle cx="15" cy="15" r="6"/></marker></defs><path d="M479 595h615m0 0v262m-615 0h615M479 595v262" style="stroke-width:2px;stroke-dasharray:2,2;stroke:#ddd;fill:#ddd"/><path d="M479 595h50v13l-8.4 7H479z" style="stroke:#ddd;fill:#fff"/><text x="504" y="608" alignment-baseline="middle" class="labelText" dominant-baseline="middle" style="fill:#333;stroke:none;font-size:16px;font-weight:400" text-anchor="middle">loop</text><text x="811.5" y="613" class="loopText" style="fill:#333;stroke:none;font-size:16px;font-weight:400" text-anchor="middle"><tspan x="811.5" style="fill:#333;stroke:none">[Check proposal status]</tspan></text><text x="318" y="80" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">strided export &gt; state_export_before.json</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 117h483" class="messageLine0" style="fill:none"/><text x="718" y="132" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Export full state at current height</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 169h307" class="messageLine0" style="fill:none"/><text x="477" y="184" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">state_export_before.json</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M874 221H79" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="318" y="236" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">make localnet-state-export-upgrade upgrade_name=v29</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 273h483" class="messageLine0" style="fill:none"/><text x="822" y="288" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Submit software upgrade proposal</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 325h515" class="messageLine0" style="fill:none"/><text x="825" y="340" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Proposal ID: 1</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1082 377H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="822" y="392" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Deposit 20000000001ustrd</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 429h515" class="messageLine0" style="fill:none"/><text x="825" y="444" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Proposal active</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1082 481H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="822" y="496" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Vote yes from validator</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 533h515" class="messageLine0" style="fill:none"/><text x="825" y="548" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Vote recorded</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1082 585H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="822" y="646" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Query proposal status</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 683h515" class="messageLine0" style="fill:none"/><text x="825" y="698" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">PROPOSAL_STATUS_VOTING_PERIOD</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1082 735H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="564" y="750" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Sleep 5s</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 787c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="825" y="872" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">PROPOSAL_STATUS_PASSED</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1082 909H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="718" y="924" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Continue producing blocks</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 961h307" class="messageLine0" style="fill:none"/><text x="876" y="976" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Block height reaches upgrade height</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M876 1013c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="721" y="1058" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Upgrade plan triggered</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M874 1095H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="564" y="1110" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Binary halts execution</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 1147c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="76" y="1192" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">git checkout main</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 1229c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="76" y="1274" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">make localnet-state-export-build</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 1311c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="318" y="1356" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">make localnet-state-export-start</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 1393h483" class="messageLine0" style="fill:none"/><text x="718" y="1408" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Upgrade handler executes</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 1445h307" class="messageLine0" style="fill:none"/><text x="721" y="1460" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Upgrade complete</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M874 1497H567" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="318" y="1512" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">strided export &gt; state_export_after.json</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 1549h483" class="messageLine0" style="fill:none"/><text x="718" y="1564" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Export full state at new height</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M564 1601h307" class="messageLine0" style="fill:none"/><text x="477" y="1616" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">state_export_after.json</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M874 1653H79" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="76" y="1668" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Run compare_before_after_state.py</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 1705c60-10 60 30 0 20" class="messageLine0" style="fill:none"/></svg>
</div>

### Upgrade Submission Script

The `submit_upgrade.sh` script automates proposal submission:

1. **Determine Current Height**: `current_height=$($STRIDE_MAIN_CMD status | jq -r '.SyncInfo.latest_block_height')`
2. **Calculate Upgrade Height**: `upgrade_height=$((current + 75))` (75 blocks from current)
3. **Submit Proposal**:
   

```
strided tx gov submit-legacy-proposal software-upgrade $upgrade_name \
    --upgrade-height $upgrade_height --from val -y
```

4. **Query Proposal ID**: Parse from `strided q gov proposals`
5. **Deposit**: `strided tx gov deposit $proposal_id 20000000001ustrd --from val -y`
6. **Vote**: `strided tx gov vote $proposal_id yes --from val -y`
7. **Poll Status**: Loop until status changes from `PROPOSAL_STATUS_VOTING_PERIOD` to `PROPOSAL_STATUS_PASSED`

**Sources**: [testutil/localstride/state-export/scripts/submit\_upgrade.sh1-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/submit_upgrade.sh#L1-L69)

### Upgrade Handler Testing Pattern

Upgrade tests follow a consistent pattern demonstrated in upgrade handler test files:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-ptkzn0n1fhg" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-ptkzn0n1fhg .edge-thickness-normal{stroke-width:1px}#mermaid-ptkzn0n1fhg .edge-pattern-solid{stroke-dasharray:0}#mermaid-ptkzn0n1fhg .marker{fill:#999;stroke:#999}#mermaid-ptkzn0n1fhg .marker.cross{stroke:#999}#mermaid-ptkzn0n1fhg .label,#mermaid-ptkzn0n1fhg svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-ptkzn0n1fhg svg{font-size:16px}#mermaid-ptkzn0n1fhg .label{color:#333}#mermaid-ptkzn0n1fhg .node circle,#mermaid-ptkzn0n1fhg .node path,#mermaid-ptkzn0n1fhg .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-ptkzn0n1fhg .node .label{text-align:center}#mermaid-ptkzn0n1fhg .flowchart-link{stroke:#999;fill:none}#mermaid-ptkzn0n1fhg :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-ptkzn0n1fhg_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="nodes"><g class="root"><g class="clusters"><path id="subGraph0" d="M8 8h480.047v684H8z" class="cluster" data-look="classic" style="fill:#f8f8f8;stroke:#ddd;stroke-width:1px"/></g><g class="edgePaths"><path id="L_SetupTest_SetupState_0" marker-end="url(#mermaid-ptkzn0n1fhg_flowchart-v2-pointEnd)" d="M248.023 123.5v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetupTest_SetupState_0" data-points="W3sieCI6MjQ4LjAyMzQzNzUsInkiOjEyMy41fSx7IngiOjI0OC4wMjM0Mzc1LCJ5IjoxNjF9LHsieCI6MjQ4LjAyMzQzNzUsInkiOjE5OC41fV0="/><path id="L_SetupState_RunUpgrade_0" marker-end="url(#mermaid-ptkzn0n1fhg_flowchart-v2-pointEnd)" d="M248.023 324.5v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetupState_RunUpgrade_0" data-points="W3sieCI6MjQ4LjAyMzQzNzUsInkiOjMyNC41fSx7IngiOjI0OC4wMjM0Mzc1LCJ5IjozNjJ9LHsieCI6MjQ4LjAyMzQzNzUsInkiOjM5OS41fV0="/><path id="L_RunUpgrade_Validate_0" marker-end="url(#mermaid-ptkzn0n1fhg_flowchart-v2-pointEnd)" d="M248.023 453.5v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RunUpgrade_Validate_0" data-points="W3sieCI6MjQ4LjAyMzQzNzUsInkiOjQ1My41fSx7IngiOjI0OC4wMjM0Mzc1LCJ5Ijo0OTF9LHsieCI6MjQ4LjAyMzQzNzUsInkiOjUyOC41fV0="/></g><g class="nodes"><g id="flowchart-SetupTest-0" class="node default"><path d="M133.351 45.5h229.344v78H133.351z" class="basic label-container"/><rect class="label" transform="translate(163.352 60.5)"/></g><g id="flowchart-SetupState-1" class="node default"><path d="M126.695 198.5h242.656v126H126.695z" class="basic label-container"/><rect class="label" transform="translate(156.695 213.5)"/></g><g id="flowchart-RunUpgrade-2" class="node default"><path d="M43 399.5h410.047v54H43z" class="basic label-container"/><rect class="label" transform="translate(73 414.5)"/></g><g id="flowchart-Validate-3" class="node default"><path d="M126.242 528.5h243.563v126H126.242z" class="basic label-container"/><rect class="label" transform="translate(156.242 543.5)"/></g></g></g></g></g></svg>
</div>

Each setup function:

1. Creates initial state (host zones, records, balances)
2. Returns a callback function that validates expected changes
3. Stores callback for execution after upgrade

**Sources**: [app/upgrades/v25/upgrades\_test.go47-64](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L47-L64) [app/upgrades/v24/upgrades\_test.go34-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades_test.go#L34-L91)

---

## State Comparison and Validation

### Comparison Script Architecture

The `compare_before_after_state.py` script recursively compares two state export JSON files:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-4akfdmsktim" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-4akfdmsktim .edge-thickness-normal{stroke-width:1px}#mermaid-4akfdmsktim .edge-pattern-solid{stroke-dasharray:0}#mermaid-4akfdmsktim .marker{fill:#999;stroke:#999}#mermaid-4akfdmsktim .marker.cross{stroke:#999}#mermaid-4akfdmsktim .label,#mermaid-4akfdmsktim svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-4akfdmsktim svg{font-size:16px}#mermaid-4akfdmsktim .label{color:#333}#mermaid-4akfdmsktim .node circle,#mermaid-4akfdmsktim .node path,#mermaid-4akfdmsktim .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-4akfdmsktim .node .label{text-align:center}#mermaid-4akfdmsktim .flowchart-link{stroke:#999;fill:none}#mermaid-4akfdmsktim .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-4akfdmsktim :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-4akfdmsktim_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4akfdmsktim_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4akfdmsktim_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4akfdmsktim_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-4akfdmsktim_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-4akfdmsktim_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="Output" d="M95.809 1025.359h627.484v152H95.809z" class="cluster" data-look="classic"/><path id="subGraph2" d="M8 162h809.531v813.359H8z" class="cluster" data-look="classic"/><path id="Input" d="M121.703 8h588.609v104H121.703z" class="cluster" data-look="classic"/><path id="subGraph1" d="M52.332 523h707.297v299.359H52.332z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_BeforeState_LoadFiles_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M277.398 87v50c0 8.333 0 16.667 10.751 24.771s32.252 15.979 43.003 19.916l10.75 3.937" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeState_LoadFiles_0" data-points="W3sieCI6Mjc3LjM5ODQzNzUsInkiOjg3fSx7IngiOjI3Ny4zOTg0Mzc1LCJ5IjoxMTJ9LHsieCI6Mjc3LjM5ODQzNzUsInkiOjEzN30seyJ4IjoyNzcuMzk4NDM3NSwieSI6MTYyfSx7IngiOjM0NS42NTgyNzgyNDUxOTIzLCJ5IjoxODd9XQ=="/><path id="L_AfterState_LoadFiles_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M561.703 87v50c0 8.333 0 16.667-10.778 24.771-10.778 8.105-32.334 15.981-43.112 19.918l-10.778 3.938" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AfterState_LoadFiles_0" data-points="W3sieCI6NTYxLjcwMzEyNSwieSI6ODd9LHsieCI6NTYxLjcwMzEyNSwieSI6MTEyfSx7IngiOjU2MS43MDMxMjUsInkiOjEzN30seyJ4Ijo1NjEuNzAzMTI1LCJ5IjoxNjJ9LHsieCI6NDkzLjI3ODAxOTgzMTczMDgsInkiOjE4N31d"/><path id="L_LoadFiles_CompareAppState_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M419.379 241v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LoadFiles_CompareAppState_0" data-points="W3sieCI6NDE5LjM3ODkwNjI1LCJ5IjoyNDF9LHsieCI6NDE5LjM3ODkwNjI1LCJ5IjoyNjZ9LHsieCI6NDE5LjM3ODkwNjI1LCJ5IjoyOTF9XQ=="/><path id="L_CompareAppState_RecursiveCompare_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M419.379 369v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CompareAppState_RecursiveCompare_0" data-points="W3sieCI6NDE5LjM3ODkwNjI1LCJ5IjozNjl9LHsieCI6NDE5LjM3ODkwNjI1LCJ5IjozOTR9LHsieCI6NDE5LjM3ODkwNjI1LCJ5Ijo0MTl9XQ=="/><path id="L_RecursiveCompare_CheckType_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M419.379 473v71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_RecursiveCompare_CheckType_0" data-points="W3sieCI6NDE5LjM3ODkwNjI1LCJ5Ijo0NzN9LHsieCI6NDE5LjM3ODkwNjI1LCJ5Ijo0OTh9LHsieCI6NDE5LjM3ODkwNjI1LCJ5Ijo1MjN9LHsieCI6NDE5LjM3ODkwNjI1LCJ5Ijo1NDh9XQ=="/><path id="L_CheckType_DictCompare_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="m382.273 608.254-33.184 10.351c-33.184 10.351-99.553 31.053-132.737 44.903-33.184 13.851-33.184 20.851-33.184 24.351v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckType_DictCompare_0" data-points="W3sieCI6MzgyLjI3MzMxNTc4MDUxNzMsInkiOjYwOC4yNTM3ODQ1MzA1MTc0fSx7IngiOjE4My4xNjc5Njg3NSwieSI6NjcwLjM1OTM3NX0seyJ4IjoxODMuMTY3OTY4NzUsInkiOjY5NS4zNTkzNzV9XQ=="/><path id="L_CheckType_ListCompare_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M419.379 645.359v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckType_ListCompare_0" data-points="W3sieCI6NDE5LjM3ODkwNjI1LCJ5Ijo2NDUuMzU5Mzc1fSx7IngiOjQxOS4zNzg5MDYyNSwieSI6NjcwLjM1OTM3NX0seyJ4Ijo0MTkuMzc4OTA2MjUsInkiOjY5NS4zNTkzNzV9XQ=="/><path id="L_CheckType_PrimitiveCompare_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M455.961 608.777 487 619.041c31.038 10.263 93.115 30.791 124.153 46.555s31.038 26.763 31.038 32.263v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckType_PrimitiveCompare_0" data-points="W3sieCI6NDU1Ljk2MTQ2NTAwOTk4LCJ5Ijo2MDguNzc2ODE2MjQwMDJ9LHsieCI6NjQyLjE5MTQwNjI1LCJ5Ijo2NzAuMzU5Mzc1fSx7IngiOjY0Mi4xOTE0MDYyNSwieSI6NzA3LjM1OTM3NX1d"/><path id="L_DictCompare_ClassifyDiffs_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M183.168 797.359v25c0 8.334 0 16.667 19.821 26.052s59.462 19.822 79.283 25.041l19.821 5.219" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DictCompare_ClassifyDiffs_0" data-points="W3sieCI6MTgzLjE2Nzk2ODc1LCJ5Ijo3OTcuMzU5Mzc1fSx7IngiOjE4My4xNjc5Njg3NSwieSI6ODIyLjM1OTM3NX0seyJ4IjoxODMuMTY3OTY4NzUsInkiOjg0Ny4zNTkzNzV9LHsieCI6MzA1Ljk2MDkzNzUsInkiOjg3OS42ODg5OTYyMzc2ODY2fV0="/><path id="L_ListCompare_ClassifyDiffs_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M419.379 797.359v25c0 8.334 0 16.667.376 24.338s1.129 14.678 1.505 18.181l.376 3.504" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ListCompare_ClassifyDiffs_0" data-points="W3sieCI6NDE5LjM3ODkwNjI1LCJ5Ijo3OTcuMzU5Mzc1fSx7IngiOjQxOS4zNzg5MDYyNSwieSI6ODIyLjM1OTM3NX0seyJ4Ijo0MTkuMzc4OTA2MjUsInkiOjg0Ny4zNTkzNzV9LHsieCI6NDIyLjA2MjkyNzI0NjA5Mzc1LCJ5Ijo4NzIuMzU5Mzc1fV0="/><path id="L_PrimitiveCompare_ClassifyDiffs_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="M642.191 785.359v35c0 10.334 0 18.667-15.302 27.369-15.303 8.702-45.909 17.773-61.212 22.308l-15.303 4.536" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_PrimitiveCompare_ClassifyDiffs_0" data-points="W3sieCI6NjQyLjE5MTQwNjI1LCJ5Ijo3ODUuMzU5Mzc1fSx7IngiOjY0Mi4xOTE0MDYyNSwieSI6ODIyLjM1OTM3NX0seyJ4Ijo2NDIuMTkxNDA2MjUsInkiOjg0Ny4zNTkzNzV9LHsieCI6NTQ2LjUzOTA2MjUsInkiOjg3NS43MDg1MDAzNzc2MTYxfV0="/><path id="L_ClassifyDiffs_UnexpectedDiffs_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="m325.434 950.359-10.771 4.167c-10.771 4.167-32.313 12.5-43.083 20.833-10.771 8.334-10.771 16.667-10.771 25v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ClassifyDiffs_UnexpectedDiffs_0" data-points="W3sieCI6MzI1LjQzNDE0MzA2NjQwNjI1LCJ5Ijo5NTAuMzU5Mzc1fSx7IngiOjI2MC44MDg1OTM3NSwieSI6OTc1LjM1OTM3NX0seyJ4IjoyNjAuODA4NTkzNzUsInkiOjEwMDAuMzU5Mzc1fSx7IngiOjI2MC44MDg1OTM3NSwieSI6MTAyNS4zNTkzNzV9LHsieCI6MjYwLjgwODU5Mzc1LCJ5IjoxMDUwLjM1OTM3NX1d"/><path id="L_ClassifyDiffs_ExpectedDiffs_0" marker-end="url(#mermaid-4akfdmsktim_flowchart-v2-pointEnd)" d="m510.527 950.359 9.004 4.167c9.004 4.167 27.012 12.5 36.016 20.833 9.004 8.334 9.004 16.667 9.004 25v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ClassifyDiffs_ExpectedDiffs_0" data-points="W3sieCI6NTEwLjUyNzAzODU3NDIxODc1LCJ5Ijo5NTAuMzU5Mzc1fSx7IngiOjU2NC41NTA3ODEyNSwieSI6OTc1LjM1OTM3NX0seyJ4Ijo1NjQuNTUwNzgxMjUsInkiOjEwMDAuMzU5Mzc1fSx7IngiOjU2NC41NTA3ODEyNSwieSI6MTAyNS4zNTkzNzV9LHsieCI6NTY0LjU1MDc4MTI1LCJ5IjoxMDYyLjM1OTM3NX1d"/></g><g class="nodes"><g id="flowchart-BeforeState-0" class="node default"><path d="M156.703 33h241.391v54h-241.39z" class="basic label-container"/><rect class="label" transform="translate(186.703 48)"/></g><g id="flowchart-AfterState-1" class="node default"><path d="M448.094 33h227.22v54h-227.22z" class="basic label-container"/><rect class="label" transform="translate(478.094 48)"/></g><g id="flowchart-LoadFiles-2" class="node default"><path d="M315.293 187h208.172v54H315.293z" class="basic label-container"/><rect class="label" transform="translate(345.293 202)"/></g><g id="flowchart-CompareAppState-3" class="node default"><path d="M286.512 291h265.734v78H286.512z" class="basic label-container"/><rect class="label" transform="translate(316.512 306)"/></g><g id="flowchart-RecursiveCompare-4" class="node default"><path d="M231.426 419h375.906v54H231.426z" class="basic label-container"/><rect class="label" transform="translate(261.426 434)"/></g><g id="flowchart-CheckType-5" class="node default"><path d="m48.68 0 48.68-48.68-48.68-48.68L0-48.68z" class="label-container" style="fill:#fff;stroke:#ddd;stroke-width:1px" transform="translate(371.2 645.36)"/><rect class="label" transform="translate(397.7 584.68)"/></g><g id="flowchart-DictCompare-6" class="node default"><path d="M87.332 695.36h191.672v102H87.332z" class="basic label-container"/><rect class="label" transform="translate(117.332 710.36)"/></g><g id="flowchart-ListCompare-7" class="node default"><path d="M329.004 695.36h180.75v102h-180.75z" class="basic label-container"/><rect class="label" transform="translate(359.004 710.36)"/></g><g id="flowchart-PrimitiveCompare-8" class="node default"><path d="M559.753 707.36h164.875v78H559.753z" class="basic label-container"/><rect class="label" transform="translate(589.754 722.36)"/></g><g id="flowchart-ClassifyDiffs-9" class="node default"><path d="M305.961 872.36h240.578v78H305.961z" class="basic label-container"/><rect class="label" transform="translate(335.96 887.36)"/></g><g id="flowchart-UnexpectedDiffs-10" class="node default"><path d="M130.809 1050.36h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(160.809 1065.36)"/></g><g id="flowchart-ExpectedDiffs-11" class="node default"><path d="M440.809 1062.36h247.484v78H440.809z" class="basic label-container"/><rect class="label" transform="translate(470.809 1077.36)"/></g></g></g></svg>
</div>

### Expected Differences

The script defines a whitelist of expected state changes:

```
EXPECTED_DIFFS = [
    '/interchainquery/queries',        # ICQ state may change
    '/auth/accounts',                  # Account sequences increment
    '/bank/balances',                  # Balances change from txs
    '/bank/supply',                    # Supply adjusts
    '/epochs/epochs',                  # Epoch numbers increment
    '/staking/last_total_power',       # Validator power changes
    '/staking/delegations',            # Delegation states update
    '/staking/validators',             # Validator info changes
    '/staking/last_validator_powers',  # Power snapshots update
    '/staking/unbonding_delegations',  # Unbonding state changes
    '/gov/proposals',                  # New proposals added
    '/gov/voting_params/voting_period',# Gov param changes
    '/gov/starting_proposal_id',       # Proposal counter increments
    '/interchainaccounts/controller_genesis_state/ports',  # ICA changes
    '/slashing/missed_blocks',         # Slashing state updates
    '/slashing/signing_infos',         # Signing info updates
    '/distribution/delegator_starting_infos',  # Distribution state
    '/distribution/previous_proposer', # Proposer changes
]
```

Any path not in this list that differs between exports requires manual investigation.

**Sources**: [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py14-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L14-L33) [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py36-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L36-L50)

### Running State Comparison

```
# Export state before upgrade
make localnet-state-export-perms
strided export --home ~/.stride1 > testutil/localstride/state-export/state_export_before.json

# ... perform upgrade ...

# Export state after upgrade
make localnet-state-export-perms
strided export --home ~/.stride1 > testutil/localstride/state-export/state_export_after.json

# Update paths in comparison script
vim testutil/localstride/state-export/scripts/compare_before_after_state.py
# Set BEFORE_PATH and AFTER_PATH

# Run comparison
python3 testutil/localstride/state-export/scripts/compare_before_after_state.py
```

**Sources**: [testutil/localstride/README.md263-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L263-L320)

---

## Internal Workflow for Stride Labs

The following workflow is specific to the Stride Labs team with access to internal GCP infrastructure:

### Infrastructure Requirements

- **Biggie Smalls Node**: GCP instance with high memory (15GB+ required) for state export
- **SSH Access**: User `stride` on the biggie-smalls instance
- **Mainnet Sync**: Node must be fully synced to mainnet head

### Complete Testing Procedure

**Phase 1: State Export on GCP**

```
# 1. Start biggie-smalls instance in GCP
# 2. SSH into instance
ssh stride@biggie-smalls

# 3. Build mainnet binary
cd stride
git fetch --all
git checkout v28  # Current mainnet version
make install

# 4. Setup node with snapshot download
cd ..
bash setup_node.sh

# 5. Sync to network head
strided start

# Wait for sync (check: strided status | jq .SyncInfo.catching_up)

# 6. Stop node and export state
# Ctrl+C to stop
strided export > state_export.json
```

**Phase 2: Local Setup**

```
# 7. Copy state export to local machine
scp stride@biggie-smalls:~/state_export.json \
    stride/testutil/localstride/state-export/

# 8. Initialize and start local nodes
cd stride
make localnet-state-export-init
make localnet-state-export-start

# Wait for initialization to complete

# 9. Peer nodes together
make localnet-state-export-stop
make localnet-state-export-peer
make localnet-state-export-start

# Wait for blocks to start producing
```

**Phase 3: Upgrade Testing**

```
# 10. Export state before upgrade (near epoch boundary check!)
make localnet-state-export-perms
strided export --home ~/.stride1 > \
    testutil/localstride/state-export/state_export_before.json

# 11. Start in detached mode
make localnet-state-export-stop
make localnet-state-export-startd

# 12. Monitor current block
docker logs state-export-stride1-1 --tail 100

# 13. Submit and vote on upgrade
make localnet-state-export-perms
make localnet-state-export-upgrade upgrade_name=v29

# 14. Monitor for upgrade height
docker logs state-export-stride1-1 -f --tail 100

# Wait for "ERR UPGRADE 'v29' NEEDED" and crash

# 15. Stop containers
make localnet-state-export-stop

# 16. Checkout new code and rebuild
git checkout main
make localnet-state-export-build

# 17. Restart with new binary
make localnet-state-export-start

# Wait for upgrade handler to execute and blocks to resume

# 18. Export state after upgrade
make localnet-state-export-perms
strided export --home ~/.stride1 > \
    testutil/localstride/state-export/state_export_after.json
```

**Phase 4: State Validation**

```
# 19. Update comparison script paths
vim testutil/localstride/state-export/scripts/compare_before_after_state.py
# Set BEFORE_PATH and AFTER_PATH

# 20. Run comparison
python3 testutil/localstride/state-export/scripts/compare_before_after_state.py

# 21. Investigate unexpected differences
# - Use Jupyter notebook for detailed inspection
# - Validate each diff has plausible explanation
# - Document findings
```

### Critical Timing Considerations

⚠️ **Avoid Epoch Boundaries**: Do not take the "before" state export near an epoch boundary. Epoch-driven operations (delegation, rewards claiming, unbonding) cause numerous expected state changes that complicate diff analysis.

Epoch timings on state-export testnet (from testnetify.py):

- Day epoch: 86400s (24 hours)
- Stride epoch: 21600s (6 hours)

Check current epoch status before export:

```
strided q epochs epoch-infos
```

**Sources**: [testutil/localstride/README.md176-320](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L176-L320) [testutil/localstride/state-export/scripts/testnetify.py29-33](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L29-L33)

---

## Troubleshooting

### Common Issues

| Issue | Cause | Solution |
| --- | --- | --- |
| Node won't start after testnetify | Genesis validation failure | Check testnetify output for errors; verify validator pubkey format |
| Blocks not producing | Nodes not peered | Run `make localnet-state-export-peer` and restart |
| Out of memory error | State export too large for Docker | Increase Docker memory allocation to 15GB+ in Docker Desktop |
| Permission denied on state export | File owned by container user | Run `make localnet-state-export-perms` before export |
| Upgrade height passed without upgrade | Wrong binary running | Verify cosmovisor not active; node should halt naturally |
| State diff shows IBC channel differences | IBC state evolved during test | Expected; channels acknowledge packets over time |

### Debug Commands

```
# Check node sync status
docker exec state-export-stride1-1 strided status | jq .SyncInfo

# View real-time logs
docker logs state-export-stride1-1 -f --tail 100

# Check genesis validation
docker exec state-export-stride1-1 strided validate-genesis

# Query current epoch
docker exec state-export-stride1-1 strided q epochs epoch-infos

# Check validator signing
docker exec state-export-stride1-1 strided q slashing signing-infos

# Inspect node peer info
docker exec state-export-stride1-1 strided tendermint show-node-id
```

**Sources**: [testutil/localstride/README.md170-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L170-L175) [testutil/localstride/state-export/docker-compose.yml1-39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/docker-compose.yml#L1-L39)

---

## Relationship to Other Testing Systems

State-export testing complements other testing methodologies:

### Comparison Matrix

| Aspect | State-Export Testing | DockerNet Testing | Unit/Integration Tests |
| --- | --- | --- | --- |
| **State Data** | Real mainnet state | Synthetic test data | Minimal mock data |
| **Upgrade Testing** | Full upgrade handlers | Can test upgrades | Tests individual migrations |
| **Execution Speed** | Slow (minutes to initialize) | Medium (seconds to start) | Fast (milliseconds) |
| **Cross-chain** | Single chain | Multi-chain environment | Single module |
| **Use Case** | Pre-deployment upgrade validation | IBC/ICA workflows | Logic verification |
| **Determinism** | High (same state each run) | High (fresh genesis) | High (controlled inputs) |

### When to Use Each

- **State-Export**: Testing upgrades before mainnet deployment; validating migrations work with real accumulated state
- **DockerNet**: Testing IBC transfers, liquid staking flows, ICA callbacks across multiple chains (see [DockerNet Integration Tests](/6-3-dockernet-integration-tests))
- **Unit Tests**: Testing individual functions, edge cases, error handling in isolation

**Sources**: [testutil/localstride/README.md75-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/README.md#L75-L175) [dockernet/upgrades/README.md1-57](https://github.com/moonyandfriends/stride/blob/fec6f9e4/dockernet/upgrades/README.md#L1-L57)

---

## Related Files and Commands

### Key File Paths

| Path | Purpose |
| --- | --- |
| [testutil/localstride/state-export/](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/) | State-export testing infrastructure |
| [testutil/localstride/state-export/scripts/testnetify.py1-387](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/testnetify.py#L1-L387) | State transformation script |
| [testutil/localstride/state-export/scripts/compare\_before\_after\_state.py1-108](https://github.com/moonyandfriends/stride/blob/fec6f9e4/testutil/localstride/state-export/scripts/compare_before_after_state.py#L1-L108) | State diff validation |
| [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) | Example upgrade handler (v25) |
| [app/upgrades/v25/upgrades\_test.go1-231](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades_test.go#L1-L231) | Example upgrade tests |
| [Makefile231-254](https://github.com/moonyandfriends/stride/blob/fec6f9e4/Makefile#L231-L254) | Make targets for state-export operations |

### Upgrade Handler Examples

Recent upgrades demonstrating different migration patterns:

- **v25**: Staketia migration, validator addition, community pool transfer, redemption rate bounds updates ([app/upgrades/v25/upgrades.go49-89](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L49-L89))
- **v24**: Host zone migration, deposit record migration, epoch unbonding record migration ([app/upgrades/v24/upgrades.go30-51](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L30-L51))
- **v5**: Store migrations for multiple modules, query cleanup ([app/upgrades/v5/upgrades.go44-111](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v5/upgrades.go#L44-L111))

**Sources**: [CHANGELOG.md45-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/CHANGELOG.md#L45-L183) [app/upgrades/v25/upgrades.go1-183](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v25/upgrades.go#L1-L183) [app/upgrades/v24/upgrades.go1-157](https://github.com/moonyandfriends/stride/blob/fec6f9e4/app/upgrades/v24/upgrades.go#L1-L157)
