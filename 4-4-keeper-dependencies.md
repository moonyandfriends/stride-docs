# Keeper Dependencies

Relevant source files

- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/params.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go)
- [x/stakeibc/types/params.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.pb.go)

## Purpose and Scope

This document provides detailed technical documentation of the keeper dependencies within the `stakeibc` module. It explains the role of each keeper, how they are initialized, and how they interact to enable liquid staking functionality across multiple chains.

For information about how the stakeibc module fits into the overall application architecture, see [Application Structure](/4-1-application-structure). For details about specific stakeibc operations, see [StakeIBC Module](/5-stakeibc-module).

---

## Overview

The `stakeibc` keeper serves as the orchestration layer for Stride's liquid staking operations. It integrates eleven different keeper dependencies to coordinate complex cross-chain workflows including account management, token operations, ICA transactions, ICQ state queries, record persistence, and safety enforcement.

The keeper follows the standard Cosmos SDK keeper pattern, where each keeper provides a well-defined interface to a specific module's functionality. The stakeibc keeper composes these interfaces to implement sophisticated multi-chain liquid staking logic.

---

## Keeper Structure

### Main Keeper Definition

The stakeibc keeper is defined in [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48):

```
type Keeper struct {
    cdc                   codec.Codec
    storeKey              storetypes.StoreKey
    memKey                storetypes.StoreKey
    paramstore            paramtypes.Subspace
    authority             string
    ICAControllerKeeper   icacontrollerkeeper.Keeper
    IBCKeeper             ibckeeper.Keeper
    bankKeeper            bankkeeper.Keeper
    AccountKeeper         types.AccountKeeper
    InterchainQueryKeeper icqkeeper.Keeper
    RecordsKeeper         recordsmodulekeeper.Keeper
    StakingKeeper         stakingkeeper.Keeper
    ICACallbacksKeeper    icacallbackskeeper.Keeper
    hooks                 types.StakeIBCHooks
    RatelimitKeeper       types.RatelimitKeeper
    ICAOracleKeeper       types.ICAOracleKeeper
    ConsumerKeeper        types.ConsumerKeeper
}
```

This structure contains all keeper dependencies required for liquid staking operations, plus auxiliary fields for encoding, storage, and parameters.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Keeper Dependencies Diagram

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-42s19s6xl2t" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-42s19s6xl2t .edge-thickness-normal{stroke-width:1px}#mermaid-42s19s6xl2t .edge-pattern-solid{stroke-dasharray:0}#mermaid-42s19s6xl2t .marker{fill:#999;stroke:#999}#mermaid-42s19s6xl2t .marker.cross{stroke:#999}#mermaid-42s19s6xl2t .label,#mermaid-42s19s6xl2t svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-42s19s6xl2t svg{font-size:16px}#mermaid-42s19s6xl2t .label{color:#333}#mermaid-42s19s6xl2t .node circle,#mermaid-42s19s6xl2t .node path,#mermaid-42s19s6xl2t .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-42s19s6xl2t .node .label{text-align:center}#mermaid-42s19s6xl2t .flowchart-link{stroke:#999;fill:none}#mermaid-42s19s6xl2t .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-42s19s6xl2t :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-42s19s6xl2t_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-42s19s6xl2t_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-42s19s6xl2t_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-42s19s6xl2t_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-42s19s6xl2t_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-42s19s6xl2t_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph5" d="M8 186h294.125v152H8z" class="cluster" data-look="classic"/><path id="subGraph4" d="M322.125 186h1076.563v152H322.125z" class="cluster" data-look="classic"/><path id="subGraph3" d="M1418.688 186h887.5v152h-887.5z" class="cluster" data-look="classic"/><path id="subGraph2" d="M2326.188 186h1098.766v152H2326.188z" class="cluster" data-look="classic"/><path id="subGraph1" d="M3444.953 186h1570v152h-1570z" class="cluster" data-look="classic"/><path id="subGraph0" d="M115.063 8h4754.891v128H115.063z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_Keeper_Codec_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 77.869 172.455 9.689c172.456 9.688 517.368 29.065 689.823 42.92 172.456 13.855 172.456 22.189 172.456 30.522v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_Codec_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzcuODY5NDEzNDUwOTIyMDR9LHsieCI6MzYwOS45NTMxMjUsInkiOjEzNn0seyJ4IjozNjA5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjM2MDkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6MzYwOS45NTMxMjUsInkiOjIxMX1d"/><path id="L_Keeper_StoreKey_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 76.614 224.122 9.898c224.123 9.897 672.367 29.693 896.49 43.757 224.122 14.064 224.122 22.398 224.122 30.731v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_StoreKey_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzYuNjEzODkwMTAxODMzNDN9LHsieCI6MzkxOS45NTMxMjUsInkiOjEzNn0seyJ4IjozOTE5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjM5MTkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6MzkxOS45NTMxMjUsInkiOjIxMX1d"/><path id="L_Keeper_MemKey_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 75.801 275.789 10.033c275.789 10.033 827.367 30.1 1103.156 44.299 275.789 14.2 275.789 22.534 275.789 30.867v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_MemKey_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzUuODAwODUxNzY2ODE2NjJ9LHsieCI6NDIyOS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0MjI5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQyMjkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDIyOS45NTMxMjUsInkiOjIxMX1d"/><path id="L_Keeper_ParamStore_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 75.231 327.455 10.129c327.456 10.128 982.368 30.384 1309.823 44.679 327.456 14.294 327.456 22.628 327.456 30.961v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ParamStore_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzUuMjMxNDI1MDIyMzcwMzl9LHsieCI6NDUzOS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0NTM5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQ1MzkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDUzOS45NTMxMjUsInkiOjIxMX1d"/><path id="L_Keeper_Authority_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 74.81 379.122 10.199c379.123 10.198 1137.367 30.594 1516.49 44.959 379.122 14.365 379.122 22.699 379.122 31.032v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_Authority_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzQuODEwMzg1NTMzNTQ0MTV9LHsieCI6NDg0OS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0ODQ5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQ4NDkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDg0OS45NTMxMjUsInkiOjIxMX1d"/><path id="L_Keeper_AccountKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="M2470.742 111v108" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_AccountKeeper_0" data-points="W3sieCI6MjQ3MC43NDIxODc1LCJ5IjoxMTF9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxMzZ9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxNjF9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxODZ9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_BankKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 95.092 30.846 6.818c30.846 6.818 92.539 20.454 123.386 31.439s30.846 19.318 30.846 27.651v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_BankKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6OTUuMDkyMzU2MjU4MjYyOTV9LHsieCI6Mjc2MC4yOTY4NzUsInkiOjEzNn0seyJ4IjoyNzYwLjI5Njg3NSwieSI6MTYxfSx7IngiOjI3NjAuMjk2ODc1LCJ5IjoxODZ9LHsieCI6Mjc2MC4yOTY4NzUsInkiOjIxMX1d"/><path id="L_Keeper_StakingKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 83.63 78.407 8.729c78.408 8.728 235.223 26.184 313.631 39.079s78.407 21.229 78.407 29.562v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_StakingKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6ODMuNjMwMjc1ODUyNjk3Mzh9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxMzZ9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxNjF9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxODZ9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_IBCKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2575.219 80.107 120.045 9.316c120.046 9.315 360.137 27.946 480.183 41.428s120.045 21.816 120.045 30.149v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_IBCKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6ODAuMTA3MzA1MjQ0MDEzMzN9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxMzZ9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxNjF9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxODZ9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_ICAController_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 79.433-132.525 9.427c-132.525 9.428-397.574 28.284-530.099 41.879S1571.117 152.667 1571.117 161v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ICAController_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc5LjQzMjU0MTMzNjY2ODA1fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTM2fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTYxfSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTg2fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MjIzfV0="/><path id="L_Keeper_ICQKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 82.808-85.694 8.866c-85.694 8.865-257.082 26.595-342.776 39.627s-85.694 21.366-85.694 29.699v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ICQKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjgyLjgwODM3NTIxNzg0MTU0fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTM2fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTYxfSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTg2fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MjIzfV0="/><path id="L_Keeper_ICACallbacks_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 92.428-37.141 7.262c-37.141 7.262-111.422 21.786-148.562 33.215-37.141 11.428-37.141 19.762-37.141 28.095v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ICACallbacks_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjkyLjQyODAwMjAwNDkxNjgyfSx7IngiOjIxNDMuNDIxODc1LCJ5IjoxMzZ9LHsieCI6MjE0My40MjE4NzUsInkiOjE2MX0seyJ4IjoyMTQzLjQyMTg3NSwieSI6MTg2fSx7IngiOjIxNDMuNDIxODc1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_RecordsKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 75.371-313.19 10.105c-313.191 10.105-939.571 30.314-1252.761 44.586S487.125 152.667 487.125 161v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_RecordsKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc1LjM3MDg2MjEwMDg4MTA0fSx7IngiOjQ4Ny4xMjUsInkiOjEzNn0seyJ4Ijo0ODcuMTI1LCJ5IjoxNjF9LHsieCI6NDg3LjEyNSwieSI6MTg2fSx7IngiOjQ4Ny4xMjUsInkiOjIxMX1d"/><path id="L_Keeper_RatelimitKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 75.945-265.069 10.009c-265.069 10.009-795.207 30.028-1060.276 44.204C775.852 144.333 775.852 152.667 775.852 161v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_RatelimitKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc1Ljk0NTA5MjMyNzEyMjg4fSx7IngiOjc3NS44NTE1NjI1LCJ5IjoxMzZ9LHsieCI6Nzc1Ljg1MTU2MjUsInkiOjE2MX0seyJ4Ijo3NzUuODUxNTYyNSwieSI6MTg2fSx7IngiOjc3NS44NTE1NjI1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_ICAOracleKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 76.629-223.317 9.895C1919.633 96.42 1473 116.21 1249.684 130.272S1026.367 152.667 1026.367 161v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ICAOracleKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc2LjYyOTMzNzk0ODkzOTg1fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTM2fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTYxfSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTg2fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MjIzfV0="/><path id="L_Keeper_ConsumerKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 77.55-183.391 9.741c-183.391 9.742-550.172 29.226-733.562 43.134-183.391 13.908-183.391 22.242-183.391 30.575v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_ConsumerKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc3LjU0OTc5MDIzMDY0OTAyfSx7IngiOjEyNjUuOTIxODc1LCJ5IjoxMzZ9LHsieCI6MTI2NS45MjE4NzUsInkiOjE2MX0seyJ4IjoxMjY1LjkyMTg3NSwieSI6MTg2fSx7IngiOjEyNjUuOTIxODc1LCJ5IjoyMjN9XQ=="/><path id="L_Keeper_Hooks_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" d="m2366.266 74.887-368.534 10.186C1629.198 95.258 892.13 115.629 523.596 129.981S155.063 152.667 155.063 161v58" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Keeper_Hooks_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc0Ljg4NzQ4OTE2MTg2MTl9LHsieCI6MTU1LjA2MjUsInkiOjEzNn0seyJ4IjoxNTUuMDYyNSwieSI6MTYxfSx7IngiOjE1NS4wNjI1LCJ5IjoxODZ9LHsieCI6MTU1LjA2MjUsInkiOjIyM31d"/></g><g class="nodes"><g id="flowchart-Keeper-0" class="node default"><path d="M2366.265 33h208.953v78h-208.953z" class="basic label-container"/><rect class="label" transform="translate(2396.266 48)"/></g><g id="flowchart-Codec-1" class="node default"><path d="M3479.953 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(3509.953 226)"/></g><g id="flowchart-StoreKey-2" class="node default"><path d="M3789.953 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(3819.953 226)"/></g><g id="flowchart-MemKey-3" class="node default"><path d="M4099.953 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(4129.953 226)"/></g><g id="flowchart-ParamStore-4" class="node default"><path d="M4409.953 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(4439.953 226)"/></g><g id="flowchart-Authority-5" class="node default"><path d="M4719.953 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(4749.953 226)"/></g><g id="flowchart-AccountKeeper-6" class="node default"><path d="M2361.187 223h219.11v78h-219.11z" class="basic label-container"/><rect class="label" transform="translate(2391.188 238)"/></g><g id="flowchart-BankKeeper-7" class="node default"><path d="M2630.297 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(2660.297 226)"/></g><g id="flowchart-StakingKeeper-8" class="node default"><path d="M2940.297 223h210.734v78h-210.734z" class="basic label-container"/><rect class="label" transform="translate(2970.297 238)"/></g><g id="flowchart-IBCKeeper-9" class="node default"><path d="M3201.031 223h188.922v78h-188.922z" class="basic label-container"/><rect class="label" transform="translate(3231.031 238)"/></g><g id="flowchart-ICAController-10" class="node default"><path d="M1453.687 223h234.86v78h-234.86z" class="basic label-container"/><rect class="label" transform="translate(1483.688 238)"/></g><g id="flowchart-ICQKeeper-11" class="node default"><path d="M1738.547 223h227.109v78h-227.11z" class="basic label-container"/><rect class="label" transform="translate(1768.547 238)"/></g><g id="flowchart-ICACallbacks-12" class="node default"><path d="M2015.656 223h255.53v78h-255.53z" class="basic label-container"/><rect class="label" transform="translate(2045.656 238)"/></g><g id="flowchart-RecordsKeeper-13" class="node default"><path d="M357.125 211h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(387.125 226)"/></g><g id="flowchart-RatelimitKeeper-14" class="node default"><path d="M667.125 223h217.453v78H667.125z" class="basic label-container"/><rect class="label" transform="translate(697.125 238)"/></g><g id="flowchart-ICAOracleKeeper-15" class="node default"><path d="M934.578 223h183.578v78H934.578z" class="basic label-container"/><rect class="label" transform="translate(964.578 238)"/></g><g id="flowchart-ConsumerKeeper-16" class="node default"><path d="M1168.156 223h195.53v78h-195.53z" class="basic label-container"/><rect class="label" transform="translate(1198.156 238)"/></g><g id="flowchart-Hooks-17" class="node default"><path d="M43 223h224.125v78H43z" class="basic label-container"/><rect class="label" transform="translate(73 238)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Core Infrastructure Components

### Codec (cdc)

**Type:** `codec.Codec`

The codec handles protobuf serialization and deserialization of data structures. It is used extensively for:

- Marshaling host zones for storage: [x/stakeibc/keeper/host\_zone.go26](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L26-L26)
- Unmarshaling host zones from storage: [x/stakeibc/keeper/host\_zone.go37](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L37-L37)
- Encoding/decoding all protobuf messages

### Store Keys

**storeKey:** `storetypes.StoreKey` - Provides access to the persistent KV store for the stakeibc module. Used to store host zones, validators, trade routes, and other persistent state.

**memKey:** `storetypes.StoreKey` - Provides access to in-memory storage for transient data that doesn't need to persist across block boundaries.

### Parameter Store (paramstore)

**Type:** `paramtypes.Subspace`

Manages module parameters that control operational behavior. Parameters include:

- `DepositInterval`: Frequency of deposit processing (default: 1 epoch)
- `DelegateInterval`: Frequency of delegation operations (default: 1 epoch)
- `ReinvestInterval`: Frequency of reward reinvestment (default: 1 epoch)
- `RedemptionRateInterval`: Frequency of redemption rate updates (default: 1 epoch)
- `StrideCommission`: Commission percentage (default: 10%)
- `BufferSize`: ICA timeout buffer (default: 1/5 of epoch)
- `DefaultMinRedemptionRateThreshold`: Minimum redemption rate bound (default: 90%)
- `DefaultMaxRedemptionRateThreshold`: Maximum redemption rate bound (default: 150%)
- `ValidatorWeightCap`: Maximum validator weight percentage (default: 10%)

See [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50) for complete parameter definitions.

### Authority

**Type:** `string`

The authority address (typically the governance module) that is authorized to execute privileged operations like updating parameters or halting host zones.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48) [x/stakeibc/types/params.go11-50](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/params.go#L11-L50)

---

## Core Cosmos SDK Keeper Dependencies

### AccountKeeper

**Type:** `types.AccountKeeper` (interface)

**Purpose:** Manages accounts on the Stride chain.

**Key Operations:**

- Create module accounts for host zone deposits: [x/stakeibc/keeper/host\_zone.go139-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L139-L141)
- Remove module accounts during host zone cleanup: [x/stakeibc/keeper/host\_zone.go139-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L139-L141)
- Retrieve all accounts for token burning: [x/stakeibc/keeper/host\_zone.go120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L120-L120)
- Get module account addresses for reward collection

**Example Usage:**

```
// Creating a host zone deposit address
depositAddress := types.NewHostZoneDepositAddress(chainId)
account := k.AccountKeeper.GetAccount(ctx, depositAddress)
```

### BankKeeper

**Type:** `bankkeeper.Keeper`

**Purpose:** Manages token transfers, minting, and burning operations on Stride.

**Key Operations:**

- Transfer tokens between accounts
- Mint stTokens during liquid staking
- Burn stTokens during redemption: [x/stakeibc/keeper/host\_zone.go126-128](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L126-L128)
- Query token balances
- Get token supply information

**Example Usage:**

```
// Burning stTokens during host zone unregistration
stTokenBalance := k.bankKeeper.GetBalance(ctx, account.GetAddress(), stTokenDenom)
stTokensToBurn := sdk.NewCoins(stTokenBalance)
k.bankKeeper.BurnCoins(ctx, types.ModuleName, stTokensToBurn)
```

### StakingKeeper

**Type:** `stakingkeeper.Keeper`

**Purpose:** Provides access to Stride's own validator set and staking information.

**Key Operations:**

- Query Stride validator information
- Access staking parameters
- Used primarily for Stride's internal staking, not host chain staking

**Note:** This keeper is for Stride's own chain. Host chain staking is managed via ICA transactions.

### IBCKeeper

**Type:** `ibckeeper.Keeper`

**Purpose:** Core IBC protocol functionality.

**Key Operations:**

- Manage IBC channels and connections
- Handle IBC packet lifecycle
- Verify IBC light client states
- Process IBC acknowledgments and timeouts

**Usage Context:** While stakeibc uses IBCKeeper indirectly through other keepers (ICA, ICQ), it provides the foundational cross-chain communication layer.

**Sources:** [x/stakeibc/keeper/host\_zone.go120-141](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L120-L141)

---

## ICA and ICQ Keeper Dependencies

### ICAControllerKeeper

**Type:** `icacontrollerkeeper.Keeper`

**Purpose:** Controls interchain accounts on remote host chains.

**Key Operations:**

- Register new ICA accounts on host chains
- Submit ICA transactions (delegate, undelegate, withdraw rewards)
- Query ICA account addresses
- Handle ICA channel setup

**Integration:** Central to all host chain operations. Stakeibc uses ICA to control multiple account types per host zone:

- Delegation ICA
- Withdrawal (Fee) ICA
- Redemption ICA
- Community Pool Deposit ICA
- Community Pool Return ICA

**Example Flow:**

1. Stakeibc builds ICA transaction message (e.g., MsgDelegate)
2. Submits via `ICAControllerKeeper.SendTx()`
3. IBC relayer delivers packet to host chain
4. Host chain ICA Host module executes transaction
5. Acknowledgment returns to Stride
6. ICACallbacksKeeper routes to appropriate callback handler

### InterchainQueryKeeper

**Type:** `icqkeeper.Keeper`

**Purpose:** Submit and process interchain queries (ICQ) to read state from host chains.

**Key Operations:**

- Submit queries for validator data (delegation amounts, exchange rates)
- Submit queries for account balances
- Process query responses with merkle proofs
- Verify responses against IBC light client consensus state

**Usage Pattern:**

- Stakeibc submits queries via `InterchainQueryKeeper.MakeRequest()`
- Off-chain ICQ relayer reads state from host chain
- ICQ relayer submits response with merkle proof
- InterchainQueryKeeper verifies proof against light client
- Callback handler processes verified data

**Key Queries:**

- Validator delegations
- Validator exchange rates (shares to tokens)
- ICA account balances
- Withdrawal address settings

### ICACallbacksKeeper

**Type:** `icacallbackskeeper.Keeper`

**Purpose:** Register and execute callback handlers for ICA transaction acknowledgments.

**Key Operations:**

- Register callback handlers for specific ICA transactions
- Route acknowledgments to appropriate callbacks
- Execute callback logic on success or failure
- Clean up callback state after execution

**Registered Callbacks:**

- `DelegateCallback`: After delegation completes
- `UndelegateCallback`: After undelegation initiates
- `RedemptionCallback`: After user redemption unbonding
- `ReinvestCallback`: After reward reinvestment
- `RebalanceCallback`: After validator rebalancing
- `ClaimCallback`: After reward claiming
- `DetokenizeCallback`: After LSM token detokenization

For details on the callback system, see [ICA Callback System](/5-6-ica-callback-system).

**Sources:** [x/stakeibc/keeper/keeper.go35-42](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L35-L42)

---

## Custom Stride Keeper Dependencies

### RecordsKeeper

**Type:** `recordsmodulekeeper.Keeper`

**Purpose:** Manages liquid staking record lifecycle and persistence.

**Key Record Types:**

- **DepositRecord**: Tracks user deposits awaiting delegation
- **EpochUnbondingRecord**: Batches unbondings per day epoch
- **UserRedemptionRecord**: Tracks individual user redemptions
- **LSMTokenDeposit**: Tracks LSM tokenized share deposits

**Key Operations:**

- Create/read/update/delete records
- Transfer IBC tokens (via embedded TransferKeeper)
- Set total escrow amounts: [x/stakeibc/keeper/host\_zone.go132](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L132-L132)
- Query records by host zone or status

**Example Usage:**

```
// Removing deposit records during host zone cleanup
for _, depositRecord := range k.RecordsKeeper.GetAllDepositRecord(ctx) {
    if depositRecord.HostZoneId == chainId {
        k.RecordsKeeper.RemoveDepositRecord(ctx, depositRecord.Id)
    }
}
```

### RatelimitKeeper

**Type:** `types.RatelimitKeeper` (interface)

**Purpose:** Enforces rate limits on IBC transfers to prevent exploits.

**Key Operations:**

- Add/remove whitelisted address pairs: [x/stakeibc/keeper/host\_zone.go171-175](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L171-L175)
- Add/remove blacklisted denoms: [x/stakeibc/keeper/host\_zone.go178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L178-L178)
- Check transfer amounts against configured thresholds
- Track transfer quotas and time windows

**Whitelisted Pairs:**

- Deposit address → Delegation ICA
- Fee ICA → Reward Collector
- Community Pool pairs (various flows)

These whitelist entries bypass rate limits for critical protocol operations.

### ICAOracleKeeper

**Type:** `types.ICAOracleKeeper` (interface)

**Purpose:** Provides price feed data for trade route operations.

**Key Operations:**

- Query oracle prices for token pairs
- Submit oracle updates via ICA
- Manage oracle validator set

**Usage:** Primarily used in trade route operations to convert reward tokens back to native tokens via DEX swaps at fair market rates.

### ConsumerKeeper

**Type:** `types.ConsumerKeeper` (interface)

**Purpose:** Interface to Interchain Security (ICS) consumer chain functionality.

**Key Operations:**

- Query consumer chain parameters
- Manage validator set coordination
- Handle cross-chain validation rewards

**Context:** Used when Stride operates as a consumer chain secured by a provider chain (e.g., Cosmos Hub).

**Sources:** [x/stakeibc/keeper/host\_zone.go132-178](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L132-L178) [x/stakeibc/keeper/keeper.go43-46](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L43-L46)

---

## Keeper Initialization

The stakeibc keeper is constructed in the application's initialization sequence via the `NewKeeper` function:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-fpflxwxb3zm" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-fpflxwxb3zm .edge-thickness-normal{stroke-width:1px}#mermaid-fpflxwxb3zm .edge-pattern-solid{stroke-dasharray:0}#mermaid-fpflxwxb3zm .marker{fill:#999;stroke:#999}#mermaid-fpflxwxb3zm .marker.cross{stroke:#999}#mermaid-fpflxwxb3zm .label,#mermaid-fpflxwxb3zm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-fpflxwxb3zm svg{font-size:16px}#mermaid-fpflxwxb3zm .label{color:#333}#mermaid-fpflxwxb3zm .node circle,#mermaid-fpflxwxb3zm .node path,#mermaid-fpflxwxb3zm .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-fpflxwxb3zm .node .label{text-align:center}#mermaid-fpflxwxb3zm .flowchart-link{stroke:#999;fill:none}#mermaid-fpflxwxb3zm :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-fpflxwxb3zm_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fpflxwxb3zm_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fpflxwxb3zm_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fpflxwxb3zm_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fpflxwxb3zm_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-fpflxwxb3zm_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_App_NewKeeper_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="M143.766 57h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_App_NewKeeper_0" data-points="W3sieCI6MTQzLjc2NTYyNSwieSI6NTd9LHsieCI6MTY4Ljc2NTYyNSwieSI6NTd9LHsieCI6MTkzLjc2NTYyNSwieSI6NTd9XQ=="/><path id="L_NewKeeper_ParamCheck_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="M402.281 57h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_NewKeeper_ParamCheck_0" data-points="W3sieCI6NDAyLjI4MTI1LCJ5Ijo1N30seyJ4Ijo0MjcuMjgxMjUsInkiOjU3fSx7IngiOjQ1Mi4yODEyNSwieSI6NTd9XQ=="/><path id="L_ParamCheck_SetTable_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="m645.862 84 5.962 1.667c5.962 1.666 17.885 5 29.072 6.666S702.534 94 707.759 94h5.225" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ParamCheck_SetTable_0" data-points="W3sieCI6NjQ1Ljg2MjExOTkzMjQzMjQsInkiOjg0fSx7IngiOjY4MS42MzI4MTI1LCJ5Ijo5NH0seyJ4Ijo3MTYuOTg0Mzc1LCJ5Ijo5NH1d"/><path id="L_ParamCheck_Construct_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="m645.862 30 5.962-1.667c5.962-1.666 17.885-5 45.557-6.666C725.052 20 768.471 20 810.165 20s81.663 0 106.358 1.468c24.695 1.469 34.116 4.405 38.826 5.873l4.711 1.469" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ParamCheck_Construct_0" data-points="W3sieCI6NjQ1Ljg2MjExOTkzMjQzMjQsInkiOjMwfSx7IngiOjY4MS42MzI4MTI1LCJ5IjoyMH0seyJ4Ijo4MTEuODkwNjI1LCJ5IjoyMH0seyJ4Ijo5MzEuNzk2ODc1LCJ5IjoyMH0seyJ4Ijo5NjMuODc4ODAwNjc1Njc1NiwieSI6MzB9XQ=="/><path id="L_SetTable_Construct_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="M906.797 94h4.167c4.166 0 12.5 0 21.377-1.468 8.877-1.469 18.298-4.405 23.008-5.873l4.711-1.469" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SetTable_Construct_0" data-points="W3sieCI6OTA2Ljc5Njg3NSwieSI6OTR9LHsieCI6OTMxLjc5Njg3NSwieSI6OTR9LHsieCI6OTYzLjg3ODgwMDY3NTY3NTYsInkiOjg0fV0="/><path id="L_Construct_Return_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" d="M1144.203 57h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Construct_Return_0" data-points="W3sieCI6MTE0NC4yMDMxMjUsInkiOjU3fSx7IngiOjExNjkuMjAzMTI1LCJ5Ijo1N30seyJ4IjoxMTk0LjIwMzEyNSwieSI6NTd9XQ=="/></g><g class="nodes"><g id="flowchart-App-0" class="node default"><path d="M8 30h135.766v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 45)"/></g><g id="flowchart-NewKeeper-1" class="node default"><path d="M193.765 30h208.516v54H193.765z" class="basic label-container"/><rect class="label" transform="translate(223.766 45)"/></g><g id="flowchart-ParamCheck-2" class="node default"><path d="M452.281 30h194v54h-194z" class="basic label-container"/><rect class="label" transform="translate(482.281 45)"/></g><g id="flowchart-SetTable-3" class="node default"><path d="M716.985 67h189.813v54H716.985z" class="basic label-container"/><rect class="label" transform="translate(746.984 82)"/></g><g id="flowchart-Construct-4" class="node default"><path d="M956.797 30h187.406v54H956.797z" class="basic label-container"/><rect class="label" transform="translate(986.797 45)"/></g><g id="flowchart-Return-5" class="node default"><path d="M1194.203 30h163.734v54h-163.734z" class="basic label-container"/><rect class="label" transform="translate(1224.203 45)"/></g></g></g></svg>
</div>

### NewKeeper Function

Defined in [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91):

**Parameters:**

1. `cdc codec.Codec` - Codec for serialization
2. `storeKey storetypes.StoreKey` - Main store key
3. `memKey storetypes.StoreKey` - Memory store key
4. `ps paramtypes.Subspace` - Parameter subspace
5. `authority string` - Governance authority
6. `accountKeeper types.AccountKeeper` - Account keeper
7. `bankKeeper bankkeeper.Keeper` - Bank keeper
8. `icacontrollerkeeper icacontrollerkeeper.Keeper` - ICA controller
9. `ibcKeeper ibckeeper.Keeper` - IBC keeper
10. `interchainQueryKeeper icqkeeper.Keeper` - ICQ keeper
11. `RecordsKeeper recordsmodulekeeper.Keeper` - Records keeper
12. `StakingKeeper stakingkeeper.Keeper` - Staking keeper
13. `ICACallbacksKeeper icacallbackskeeper.Keeper` - ICA callbacks
14. `RatelimitKeeper types.RatelimitKeeper` - Ratelimit keeper
15. `icaOracleKeeper types.ICAOracleKeeper` - Oracle keeper
16. `ConsumerKeeper types.ConsumerKeeper` - Consumer keeper

**Initialization Steps:**

1. Check if parameter key table is set: [x/stakeibc/keeper/keeper.go69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L69-L69)
2. If not set, initialize with default table: [x/stakeibc/keeper/keeper.go70](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L70-L70)
3. Construct and return keeper with all dependencies: [x/stakeibc/keeper/keeper.go73-90](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L73-L90)

**Sources:** [x/stakeibc/keeper/keeper.go50-91](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L50-L91)

---

## Keeper Interaction Patterns

### Host Zone Operations Flow

The following diagram illustrates how multiple keepers interact during common host zone operations:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-jlweibd2t6s" aria-roledescription="sequence" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><rect width="180" height="65" x="1324" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="1414" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1414" dy="0">&quot;ICAControllerKeeper&quot;</tspan></text><rect width="150" height="65" x="1124" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="1199" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1199" dy="0">&quot;RatelimitKeeper&quot;</tspan></text><rect width="150" height="65" x="924" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="999" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="999" dy="0">&quot;RecordsKeeper&quot;</tspan></text><rect width="150" height="65" x="724" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="799" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="799" dy="0">&quot;AccountKeeper&quot;</tspan></text><rect width="150" height="65" x="524" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="599" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="599" dy="0">&quot;BankKeeper&quot;</tspan></text><rect width="150" height="65" x="208" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="283" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="283" dy="0">&quot;stakeibc.Keeper&quot;</tspan></text><rect width="150" height="65" y="1359" fill="#eaeaea" stroke="#666" class="actor actor-bottom" rx="3" ry="3"/><text x="75" y="1391.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="75" dy="0">User</tspan></text><path id="actor6" stroke="#999" stroke-width=".5" d="M1414 65v1294" class="actor-line 200"/><g id="root-6"><rect width="180" height="65" x="1324" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="1414" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1414" dy="0">&quot;ICAControllerKeeper&quot;</tspan></text></g><path id="actor5" stroke="#999" stroke-width=".5" d="M1199 65v1294" class="actor-line 200"/><g id="root-5"><rect width="150" height="65" x="1124" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="1199" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="1199" dy="0">&quot;RatelimitKeeper&quot;</tspan></text></g><path id="actor4" stroke="#999" stroke-width=".5" d="M999 65v1294" class="actor-line 200"/><g id="root-4"><rect width="150" height="65" x="924" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="999" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="999" dy="0">&quot;RecordsKeeper&quot;</tspan></text></g><path id="actor3" stroke="#999" stroke-width=".5" d="M799 65v1294" class="actor-line 200"/><g id="root-3"><rect width="150" height="65" x="724" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="799" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="799" dy="0">&quot;AccountKeeper&quot;</tspan></text></g><path id="actor2" stroke="#999" stroke-width=".5" d="M599 65v1294" class="actor-line 200"/><g id="root-2"><rect width="150" height="65" x="524" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="599" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="599" dy="0">&quot;BankKeeper&quot;</tspan></text></g><path id="actor1" stroke="#999" stroke-width=".5" d="M283 65v1294" class="actor-line 200"/><g id="root-1"><rect width="150" height="65" x="208" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="283" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="283" dy="0">&quot;stakeibc.Keeper&quot;</tspan></text></g><path id="actor0" stroke="#999" stroke-width=".5" d="M75 65v1294" class="actor-line 200"/><g id="root-0"><rect width="150" height="65" fill="#eaeaea" stroke="#666" class="actor actor-top" rx="3" ry="3"/><text x="75" y="32.5" alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor:middle;font-size:16px;font-weight:400"><tspan x="75" dy="0">User</tspan></text></g><style><![CDATA[@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-jlweibd2t6s svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px}#mermaid-jlweibd2t6s .actor{stroke:#ccc;fill:#fff}#mermaid-jlweibd2t6s text.actor>tspan{fill:#333;stroke:none}#mermaid-jlweibd2t6s .actor-line{stroke:#ccc}#mermaid-jlweibd2t6s .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#999}#mermaid-jlweibd2t6s .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#999}#mermaid-jlweibd2t6s .messageText{fill:#333;stroke:none}#mermaid-jlweibd2t6s .note{stroke:#e6d280;fill:#fff5ad}#mermaid-jlweibd2t6s .noteText,#mermaid-jlweibd2t6s .noteText>tspan{fill:#333;stroke:none}#mermaid-jlweibd2t6s :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif}]]></style><defs><symbol id="computer"><path d="M1 1v6.5h10V1zm9 5.5H2V2h8zm-5.114 3 .233-.5h1.762l.234.5zM12 11H0l1-3h1.052l-.665 2h9.225l-.648-2H11zM9.5 6h-7V2.5h7z"/></symbol></defs><defs><symbol id="database" fill-rule="evenodd" clip-rule="evenodd"><path d="m6.129 0 .128.003.128.002.126.004.126.005.124.006.124.008.123.008.12.009.121.01.12.012.118.012.116.013.116.014.114.016.113.016.111.017.11.018.109.019.106.02.106.02.104.021.102.023.101.023.099.024.097.025.095.026L9.18.4l.091.027.09.028.088.029.086.029.084.03.081.03.08.032.078.032.075.033.037.017.036.016.036.017.035.017.034.018.034.017.034.018.033.017.032.018.032.018.031.018.03.018.03.019.029.018.029.019.027.018.028.02.026.019.026.019.026.019.025.02.024.019.023.02.023.02.022.02.021.02.021.02.02.02.02.02.018.021.018.02.017.021.016.021.016.021.015.021.015.021.013.021.013.021.012.022.012.021.01.022.01.022.01.022.008.021.007.022.007.022.006.022.006.023.004.022.004.022.003.023.002.022v.023L11 1.75v8.523l-.001.022-.002.023-.003.022-.004.023-.004.022-.006.022-.006.022-.006.022-.008.022-.009.022-.009.022-.01.021-.01.022-.012.021-.012.022-.013.021-.013.021-.015.021-.015.021-.016.021-.016.021-.017.02-.018.021-.019.02-.019.021-.02.02-.02.02-.022.02-.022.02-.023.02-.023.02-.024.02-.025.019-.026.02-.026.019-.026.019-.028.019-.027.019-.029.018-.029.019-.03.018-.03.018-.031.018-.032.018-.032.018-.033.018-.034.017-.034.018-.034.017-.035.017-.036.017-.036.017-.037.016-.075.033-.078.032-.08.032-.081.03-.084.03-.086.03-.088.028-.09.028-.091.027-.094.027-.095.025-.097.025-.099.024-.1.023-.103.023-.104.021-.106.02-.107.02-.108.02-.11.018-.111.017-.113.016-.114.015-.116.014-.116.014-.118.012-.12.011-.12.01-.121.01-.123.008-.124.007-.124.006-.126.005-.126.004-.128.003-.128.002h-.258l-.128-.002-.127-.003-.127-.004-.125-.005-.125-.006-.123-.007-.123-.008-.121-.01-.121-.01-.119-.011-.118-.012-.117-.014-.115-.014-.114-.015-.113-.016-.112-.017-.11-.018-.108-.02-.107-.02-.106-.02-.104-.021-.102-.023-.1-.023-.1-.024-.097-.025-.095-.025-.094-.027-.092-.027-.089-.028-.088-.028-.086-.03-.084-.03-.082-.03-.079-.032-.078-.032-.075-.033-.037-.016-.036-.017-.036-.017-.035-.017-.035-.017-.034-.018-.033-.017-.033-.018-.032-.018-.032-.018-.03-.018-.031-.018-.03-.018-.029-.019-.029-.018-.028-.02-.027-.018-.027-.02-.026-.018-.025-.02-.025-.02-.024-.019-.023-.02-.023-.02-.022-.02-.021-.02-.021-.02-.02-.02-.02-.02-.018-.021-.018-.02-.017-.021-.016-.021-.016-.021-.015-.021-.015-.021-.013-.021-.013-.021-.012-.022-.012-.021-.01-.022-.01-.021-.01-.022-.008-.022-.007-.022-.007-.022-.006-.022-.005-.022-.005-.022-.003-.023-.003-.022-.002-.023L1 10.273V1.728l.002-.023.002-.022.003-.023.003-.022.005-.022.005-.023.006-.022.007-.022.007-.022.009-.021.009-.022.01-.022.01-.021.012-.022.012-.022.013-.021.013-.021.015-.021.015-.021.016-.021.016-.021.017-.02.018-.021.018-.02.02-.021.02-.02.02-.02.022-.02.022-.02.023-.02.023-.02.024-.02.025-.019.025-.02.026-.019.027-.019.027-.019.028-.019.029-.018.029-.019.03-.018.03-.018.031-.018.032-.018.032-.018.033-.018.033-.017.034-.017.035-.018.035-.017.036-.017.036-.016.037-.017.075-.033.078-.032.08-.031.081-.031.084-.03.086-.03.088-.028.09-.028L2.82.4l.094-.026.095-.026.098-.025.098-.024.101-.023.102-.023.104-.021.106-.02.107-.02.108-.02.11-.017.112-.017.113-.016.114-.016.115-.014.117-.013.118-.012.119-.012.12-.01.122-.01.123-.007.123-.008.125-.006.125-.005.127-.004.127-.002L5.871 0H6zM1.5 10.25v.015l.002.011.002.011.003.01.003.012.003.01.005.012.004.011.006.011.006.012.006.011.008.012.008.012.008.011.01.012.009.012.01.012.011.013.012.012.012.013.026.024.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.025.053.026.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.023.078.024.08.022.081.023.084.021.085.022.088.02.089.021.092.02.093.019.095.018.097.018.099.017.1.017.103.015.104.015.106.015.108.013.11.013.11.012.114.01.115.01.116.01.118.007.12.008.122.006.123.005.124.004.127.002.128.002L6 11.5h.13l.129-.003.127-.002.125-.004.123-.006.122-.006.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.013.108-.013.106-.014.105-.016.103-.015.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.025.046-.027.044-.026.041-.025.04-.026.037-.026.035-.026.032-.025.03-.026.028-.025.026-.025.011-.012.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V8.187l-.038.027-.04.027-.042.027-.042.026-.044.026-.045.026-.046.026-.048.025-.048.025-.05.024-.051.025-.053.024-.053.023-.054.024-.056.023-.057.022-.057.023-.06.022-.06.021-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.019-.07.017-.07.018-.072.017-.072.016-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 9.028l-.08.012-.081.011-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.003-.091.003-.091.002-.092.001-.092.001h-.185l-.092-.001-.092-.001-.091-.002-.091-.003-.091-.003-.09-.004-.089-.004-.089-.005-.088-.005-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.011L4 9.028l-.08-.013-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.016-.071-.017-.071-.018-.07-.017-.068-.019-.068-.018-.067-.02-.066-.018-.065-.02-.064-.02-.063-.021-.062-.021-.061-.021-.06-.022-.059-.021-.058-.023-.056-.022-.056-.023-.055-.024-.053-.023-.052-.024-.051-.025-.05-.024-.049-.025-.047-.025-.047-.026-.045-.026-.043-.026-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.827v.016l.002.01.002.011.003.011.003.011.003.011.005.011.004.011.006.012.006.011.006.012.008.012.008.011.008.012.01.012.009.012.01.012.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.026.055.025.057.026.059.026.062.025.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.022.085.021.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.011.115.01.116.009.118.008.12.007.122.006.123.005.124.004.127.003.128.001.129.001h.13l.129-.002.127-.003.125-.004.123-.005.122-.006.12-.008.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.025.063-.026.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.025.035-.026.032-.026.03-.025.028-.025.026-.025.011-.012.012-.012.01-.013.01-.012.01-.012.009-.012.008-.012.008-.011.007-.012.006-.012.006-.01.005-.012.005-.012.004-.01.003-.012.003-.01.002-.011.002-.011v-.01l.001-.011v-2.07l-.038.027-.04.027-.042.027-.042.026-.044.027-.045.025-.046.026-.048.025-.048.025-.05.025-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.018-.068.019-.069.018-.07.018-.07.017-.072.017-.072.016-.073.017-.074.015-.075.015-.076.015-.076.014-.077.014-.078.014-.08.013L8 6.194l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.008-.085.008-.087.008-.086.007-.088.006-.087.006-.089.006-.089.004-.09.005-.089.003-.09.004-.091.002-.091.002-.092.002-.092.001h-.185l-.092-.001-.092-.002-.091-.002-.091-.002-.091-.004-.09-.003-.089-.005-.089-.004-.088-.006-.088-.006L4.92 6.3l-.087-.007-.086-.008-.085-.008-.085-.008-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 6.194l-.08-.012-.078-.013-.078-.014-.077-.014-.077-.014-.075-.015-.075-.015-.074-.015-.073-.017-.073-.016-.071-.017-.071-.017-.07-.018-.068-.018-.068-.019-.067-.019-.066-.019-.065-.02-.064-.02-.063-.02-.062-.021-.061-.022-.06-.021-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.023-.052-.025-.051-.024-.05-.025-.049-.025-.047-.025-.047-.026-.045-.025-.043-.027-.043-.026-.041-.027-.04-.027-.039-.027zm0-2.833v.016l.002.01.002.011.003.011.003.01.003.012.005.011.004.011.006.012.006.011.006.012.008.011.008.012.008.012.01.011.009.012.01.013.011.012.012.012.012.012.026.025.028.025.03.025.033.026.035.025.038.026.04.026.041.026.044.026.046.026.049.026.051.026.053.025.055.026.057.026.059.025.062.026.063.025.066.025.067.025.07.024.072.024.073.024.076.024.078.023.08.022.081.023.084.021.085.022.088.021.089.02.092.02.093.019.095.018.097.018.099.017.1.017.103.016.104.015.106.014.108.013.11.013.11.012.114.01.115.01.116.01.118.008.12.007.122.006.123.005.124.004.127.003.128.001L6 5.84h.13l.129-.002.127-.003.125-.004.123-.005.122-.007.12-.007.119-.008.117-.009.115-.01.113-.01.112-.013.11-.012.108-.014.106-.014.105-.015.103-.016.1-.017.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.021.086-.022.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.024.066-.026.063-.025.061-.025.059-.026.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.025.032-.025.03-.026.028-.025.026-.025.011-.012.012-.013.01-.012.01-.012.01-.011.009-.012.008-.012.008-.012.007-.012.006-.011.006-.012.005-.011.005-.011.004-.011.003-.011.003-.011.002-.011.002-.011v-.01l.001-.011V2.514l-.038.027-.04.027-.042.026-.042.027-.044.026-.045.026-.046.025-.048.026-.048.025-.05.024-.051.024-.053.024-.053.024-.054.023-.056.023-.057.023-.057.022-.06.022-.06.022-.06.021-.062.021-.063.02-.064.02-.065.02-.066.02-.067.019-.068.018-.069.018-.07.018-.07.017-.072.017-.072.017-.073.016-.074.016-.075.015-.076.015-.076.014-.077.014-.078.013-.08.013L8 3.354l-.08.012-.081.012-.082.011-.082.01-.083.01-.084.01-.084.009-.085.009-.085.008-.087.007-.086.007-.088.007-.087.006-.089.005-.089.005-.09.004-.089.004-.09.002-.091.004-.091.002-.092.001h-.092L6 3.5h-.092l-.092-.001-.092-.001-.091-.003-.091-.002-.091-.003-.09-.004-.089-.004-.089-.006-.088-.004-.088-.006-.087-.007-.087-.007-.086-.007-.085-.008-.085-.009-.085-.009-.083-.01-.083-.01-.083-.01-.081-.011-.081-.012L4 3.354l-.08-.012-.078-.013-.078-.013-.077-.014-.077-.014-.075-.015-.075-.015-.074-.016-.073-.016-.073-.017-.071-.017-.071-.017-.07-.018-.068-.018-.068-.018-.067-.02-.066-.019-.065-.02-.064-.02-.063-.02L2.505 3l-.061-.021-.06-.022-.059-.022-.058-.022-.056-.023-.056-.023-.055-.023-.053-.024-.052-.024-.051-.024-.05-.025-.049-.024-.047-.026-.047-.025-.045-.026-.043-.026-.043-.027-.041-.026-.04-.027-.039-.027zM5.87.5l-.128.002-.127.003-.125.004-.124.005-.122.006-.12.007-.119.008-.116.01-.116.01-.113.011-.112.011-.11.013-.108.014-.106.014-.105.015-.102.016-.102.017-.099.017-.097.018-.095.019-.094.019-.091.02-.09.02L3.262.8l-.086.022-.084.021-.082.023-.08.023-.077.023-.076.024-.074.024-.072.024-.069.024-.068.025-.066.025-.063.026-.061.025-.059.026-.057.026-.055.026-.053.026-.05.026-.049.026-.046.026-.044.026-.041.026-.04.026-.037.025-.035.026-.032.026-.03.025-.028.025-.026.025-.011.012-.012.012-.01.012-.01.013-.01.012-.009.012-.008.011-.008.012-.007.012-.006.011-.006.012-.005.012-.005.01-.004.011-.003.012-.003.01-.002.011-.002.011v.01L1.5 1.75v.01l.001.011.002.01.002.011.003.011.003.011.004.011.005.011.005.012.006.011.006.012.007.011.008.012.008.012.01.012.009.012.01.012.01.012.012.012.011.013.026.025.028.025.03.025.032.025.035.026.037.026.04.026.041.026.044.026.046.026.048.026.051.026.053.026.055.026.057.026.059.025.061.026.063.025.066.025.068.025.07.025.071.024.074.024.076.024.077.023.08.023.082.022.084.022.086.021.087.021.09.021.091.02.094.019.095.019.097.018.1.017.1.016.103.016.105.016.106.014.108.013.11.013.112.012.113.011.116.01.116.01.119.007.12.007.122.006.124.006.125.004.127.002L5.87 3h.26l.129-.003.126-.002.125-.004.124-.006.122-.006.12-.007.119-.008.116-.009.116-.01.113-.011.112-.012.11-.013.108-.013.106-.014.105-.016.103-.016.1-.016.1-.017.097-.018.095-.019.094-.019.091-.02.09-.02.087-.022.086-.021.084-.022.082-.022.08-.023.077-.023.076-.024.074-.024.072-.024.069-.025.068-.025.066-.025.063-.025.061-.026.059-.025.057-.026.055-.026.053-.026.05-.026.049-.026.046-.026.044-.026.041-.026.04-.026.037-.026.035-.026.032-.025.03-.025.028-.025.026-.025.011-.013.012-.012.01-.012.01-.012.01-.012.009-.012.008-.012.008-.012.007-.011.006-.012.006-.011.005-.012.005-.01.004-.012.003-.011.003-.01.002-.012.002-.01v-.01l.001-.011v-.01l-.001-.011-.002-.01-.002-.012-.003-.01-.003-.011-.004-.011-.005-.011-.005-.012-.006-.011-.006-.012-.007-.011-.008-.013-.008-.011-.01-.012-.009-.012-.01-.013-.01-.012-.012-.012-.011-.012-.026-.025-.028-.025-.03-.025-.032-.025-.035-.026-.037-.026-.04-.026-.041-.026-.044-.026-.046-.026-.048-.026-.051-.026-.053-.026-.055-.026-.057-.026-.059-.026-.061-.025-.063-.026-.066-.025-.068-.025-.07-.024-.07-.024-.075-.024-.076-.024L9.07.889 8.99.866 8.907.843 8.824.822 8.738.8 8.651.78 8.56.758 8.47.739 8.376.72 8.281.701 8.182.683 8.086.666 7.983.649 7.882.633 7.776.618 7.67.604 7.562.59l-.11-.013L7.34.566 7.227.555l-.116-.01-.116-.01-.119-.008-.12-.007-.122-.006L6.51.51 6.385.505 6.259.502 6.13.5z"/></symbol></defs><defs><symbol id="clock"><path d="M6 1c2.757 0 5 2.243 5 5s-2.243 5-5 5-5-2.243-5-5 2.243-5 5-5m0-1a6 6 0 1 0 0 12A6 6 0 0 0 6 0m2.924 6.23c.101.018.101.166 0 .185-.953.181-3.022.556-3.273.556a.65.65 0 0 1-.65-.65c0-.256.384-2.724.562-3.723.017-.096.156-.09.172.007l.492 3.119z"/></symbol></defs><defs><marker id="arrowhead" orient="auto-start-reverse"><path d="m-1 0 11 5-10 5z" style="fill:#999;stroke:#999"/></marker></defs><defs><marker id="crosshead" orient="auto"><path stroke-width="1pt" d="m1 2 5 5m0-5L1 7" style="fill:#999;stroke:#999;stroke-dasharray:0,0"/></marker></defs><defs><marker id="filled-head" orient="auto"><path d="m18 7-9 6 5-6-5-6Z"/></marker></defs><defs><marker id="sequencenumber" orient="auto" style="fill:#999"><circle cx="15" cy="15" r="6"/></marker></defs><path fill="#edf2ae" stroke="#666" d="M50 75h1389v38H50z" class="note"/><text x="745" y="80" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="745">Liquid Staking Flow</tspan></text><path fill="#edf2ae" stroke="#666" d="M258 651h1181v38H258z" class="note"/><text x="849" y="656" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="849">Epoch-Triggered Delegation</tspan></text><path fill="#edf2ae" stroke="#666" d="M258 989h966v38H258z" class="note"/><text x="741" y="994" alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle"><tspan x="741">Host Zone Cleanup</tspan></text><text x="178" y="128" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">LiquidStake(ATOM)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M76 165h203" class="messageLine0" style="fill:none"/><text x="284" y="180" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">GetHostZone(chainId)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 217c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="540" y="262" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">GetAccount(depositAddress)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 299h511" class="messageLine0" style="fill:none"/><text x="440" y="314" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">SendCoins(user, depositAddress)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 351h311" class="messageLine0" style="fill:none"/><text x="284" y="366" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Calculate stToken amount</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 403c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="440" y="448" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">MintCoins(stATOM)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 485h311" class="messageLine0" style="fill:none"/><text x="440" y="500" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">SendCoins(module, user, stATOM)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 537h311" class="messageLine0" style="fill:none"/><text x="640" y="552" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">CreateDepositRecord(amount)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 589h711" class="messageLine0" style="fill:none"/><text x="181" y="604" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Return stATOM</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M282 641H79" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="640" y="704" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">GetDepositRecords(hostZone)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 741h711" class="messageLine0" style="fill:none"/><text x="284" y="756" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">GetTargetValAmtsForHostZone()</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 793c60-10 60 30 0 20" class="messageLine0" style="fill:none"/><text x="847" y="838" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">SendTx(MsgDelegate)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 875h1126" class="messageLine0" style="fill:none"/><text x="850" y="890" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">Packet sent</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M1413 927H287" class="messageLine1" style="stroke-dasharray:3,3;fill:none"/><text x="640" y="942" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">UpdateDepositRecord(status=DELEGATION_IN_PROGRESS)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 979h711" class="messageLine0" style="fill:none"/><text x="440" y="1042" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">GetBalance(stTokenDenom)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1079h311" class="messageLine0" style="fill:none"/><text x="440" y="1094" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">BurnCoins(stTokens)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1131h311" class="messageLine0" style="fill:none"/><text x="640" y="1146" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">SetTotalEscrowForDenom(0)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1183h711" class="messageLine0" style="fill:none"/><text x="540" y="1198" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">RemoveAccount(depositAddress)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1235h511" class="messageLine0" style="fill:none"/><text x="640" y="1250" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">RemoveDepositRecord(chainId)</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1287h711" class="messageLine0" style="fill:none"/><text x="740" y="1302" alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size:16px;font-weight:400" text-anchor="middle">RemoveWhitelistedAddressPair()</text><path stroke-width="2" marker-end="url(#arrowhead)" d="M284 1339h911" class="messageLine0" style="fill:none"/></svg>
</div>

### Multi-Keeper Operation Example: UnregisterHostZone

The `UnregisterHostZone` function demonstrates complex keeper orchestration [x/stakeibc/keeper/host\_zone.go112-184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L112-L184):

| Step | Keeper Used | Operation | Purpose |
| --- | --- | --- | --- |
| 1 | stakeibc | GetHostZone | Retrieve host zone data |
| 2 | AccountKeeper | GetAllAccounts | List all accounts on chain |
| 3 | BankKeeper | GetBalance | Get stToken balance per account |
| 4 | BankKeeper | SendCoinsFromAccountToModule | Transfer stTokens to module |
| 5 | BankKeeper | BurnCoins | Burn all stTokens |
| 6 | RecordsKeeper | SetTotalEscrowForDenom | Reset escrow to zero |
| 7 | AccountKeeper | RemoveAccount | Delete deposit address |
| 8 | AccountKeeper | RemoveAccount | Delete community pool addresses |
| 9 | RecordsKeeper | GetAllDepositRecord | Query deposit records |
| 10 | RecordsKeeper | RemoveDepositRecord | Delete host zone deposits |
| 11 | RecordsKeeper | GetAllEpochUnbondingRecord | Query unbonding records |
| 12 | RecordsKeeper | SetEpochUnbondingRecord | Remove host zone unbondings |
| 13 | RecordsKeeper | GetAllUserRedemptionRecord | Query redemption records |
| 14 | RecordsKeeper | RemoveUserRedemptionRecord | Delete host zone redemptions |
| 15 | RatelimitKeeper | RemoveWhitelistedAddressPair | Remove whitelist entries (5x) |
| 16 | RatelimitKeeper | RemoveDenomFromBlacklist | Remove blacklisted denom |
| 17 | stakeibc | RemoveHostZone | Delete host zone struct |

**Sources:** [x/stakeibc/keeper/host\_zone.go112-184](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L112-L184)

---

## Parameter Management

### Reading Parameters

The keeper provides a helper method to read module parameters:

```
func (k Keeper) GetParam(ctx sdk.Context, key []byte) uint64
```

Common parameters accessed:

- `types.KeyBufferSize`: ICA timeout buffer calculation [x/stakeibc/keeper/keeper.go120](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L120-L120)
- `types.KeyDefaultMinRedemptionRateThreshold`: Safety bounds [x/stakeibc/keeper/keeper.go138](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L138-L138)
- `types.KeyDefaultMaxRedemptionRateThreshold`: Safety bounds [x/stakeibc/keeper/keeper.go145](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L145-L145)

### Safety Bounds Calculation

The keeper provides methods to calculate redemption rate bounds using parameters and host zone overrides:

**GetOuterSafetyBounds** [x/stakeibc/keeper/keeper.go136-153](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L136-L153):

- Retrieves default bounds from parameters
- Overrides with host-zone-specific bounds if set
- Returns (minBound, maxBound)

**GetInnerSafetyBounds** [x/stakeibc/keeper/keeper.go155-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L155-L167):

- Starts with outer bounds
- Applies tighter inner bounds if configured
- Used for calibration checks

**Sources:** [x/stakeibc/keeper/keeper.go113-167](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L113-L167)

---

## Keeper Interface Table

The following table summarizes all keeper dependencies:

| Keeper | Package | Export Status | Primary Use Cases |
| --- | --- | --- | --- |
| cdc | cosmossdk.io/codec | Private | Protobuf marshaling/unmarshaling |
| storeKey | cosmossdk.io/store/types | Private | Persistent state storage |
| memKey | cosmossdk.io/store/types | Private | Transient state storage |
| paramstore | cosmos-sdk/x/params | Private | Module parameter access |
| authority | string | Private | Governance authority validation |
| ICAControllerKeeper | ibc-go/ica/controller | Public | Submit ICA transactions |
| IBCKeeper | ibc-go/core | Public | IBC protocol operations |
| bankKeeper | cosmos-sdk/x/bank | Private | Token transfers, mint, burn |
| AccountKeeper | cosmos-sdk/x/auth | Public | Account management |
| InterchainQueryKeeper | stride/x/interchainquery | Public | Submit/process ICQ queries |
| RecordsKeeper | stride/x/records | Public | LS record management |
| StakingKeeper | cosmos-sdk/x/staking | Public | Stride validator info |
| ICACallbacksKeeper | stride/x/icacallbacks | Public | ICA callback routing |
| RatelimitKeeper | stride/x/ratelimit | Public | Transfer rate limiting |
| ICAOracleKeeper | stride/x/icaoracle | Public | Price feed data |
| ConsumerKeeper | interchain-security | Public | ICS consumer operations |

**Export Status:** Public keepers are exported (uppercase field name) and can be accessed by other modules. Private keepers are lowercase and internal to the package.

**Sources:** [x/stakeibc/keeper/keeper.go27-48](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/keeper.go#L27-L48)

---

## Error Handling

When keeper operations fail, the stakeibc module uses typed errors for clear debugging. Common error patterns include:

**Host Zone Errors:**

- `ErrHostZoneNotFound`: [x/stakeibc/types/errors.go27](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L27-L27)
- `ErrHaltedHostZone`: [x/stakeibc/types/errors.go49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L49-L49)
- `ErrInvalidHostZone`: [x/stakeibc/types/errors.go11](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L11-L11)

**ICA/ICQ Errors:**

- `ErrICAAccountNotFound`: [x/stakeibc/types/errors.go39](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L39-L39)
- `ErrICATxFailed`: [x/stakeibc/types/errors.go40](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L40-L40)
- `ErrICQFailed`: [x/stakeibc/types/errors.go41](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L41-L41)

**Safety Errors:**

- `ErrRedemptionRateOutsideSafetyBounds`: [x/stakeibc/types/errors.go35](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L35-L35)
- `ErrSlashExceedsSafetyThreshold`: [x/stakeibc/types/errors.go43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L43-L43)
- `ErrCalibrationThresholdExceeded`: [x/stakeibc/types/errors.go59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L59-L59)

For a complete error catalog, see [Error Types](/8-3-error-types).

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)

---

## Summary

The stakeibc keeper serves as the central orchestration point for liquid staking operations, integrating eleven keeper dependencies to enable:

1. **Cross-chain coordination** via ICAControllerKeeper and IBCKeeper
2. **State verification** via InterchainQueryKeeper
3. **Token operations** via BankKeeper and AccountKeeper
4. **Record persistence** via RecordsKeeper
5. **Safety enforcement** via RatelimitKeeper
6. **Asynchronous callbacks** via ICACallbacksKeeper
7. **Oracle price feeds** via ICAOracleKeeper
8. **Configurable behavior** via paramstore

This architecture enables clean separation of concerns while maintaining the flexibility to coordinate complex multi-chain liquid staking workflows. Each keeper encapsulates specific functionality, and the stakeibc keeper composes these capabilities into coherent user-facing operations.
