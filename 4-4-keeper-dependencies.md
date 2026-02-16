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
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-42s19s6xl2t" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-0.328084999015573 0 5023.609294998031 346" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-42s19s6xl2t{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-42s19s6xl2t .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-42s19s6xl2t .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-42s19s6xl2t .error-icon{fill:#dddddd;}#mermaid-42s19s6xl2t .error-text{fill:#222222;stroke:#222222;}#mermaid-42s19s6xl2t .edge-thickness-normal{stroke-width:1px;}#mermaid-42s19s6xl2t .edge-thickness-thick{stroke-width:3.5px;}#mermaid-42s19s6xl2t .edge-pattern-solid{stroke-dasharray:0;}#mermaid-42s19s6xl2t .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-42s19s6xl2t .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-42s19s6xl2t .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-42s19s6xl2t .marker{fill:#999;stroke:#999;}#mermaid-42s19s6xl2t .marker.cross{stroke:#999;}#mermaid-42s19s6xl2t svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-42s19s6xl2t p{margin:0;}#mermaid-42s19s6xl2t .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-42s19s6xl2t .cluster-label text{fill:#444;}#mermaid-42s19s6xl2t .cluster-label span{color:#444;}#mermaid-42s19s6xl2t .cluster-label span p{background-color:transparent;}#mermaid-42s19s6xl2t .label text,#mermaid-42s19s6xl2t span{fill:#333;color:#333;}#mermaid-42s19s6xl2t .node rect,#mermaid-42s19s6xl2t .node circle,#mermaid-42s19s6xl2t .node ellipse,#mermaid-42s19s6xl2t .node polygon,#mermaid-42s19s6xl2t .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-42s19s6xl2t .rough-node .label text,#mermaid-42s19s6xl2t .node .label text,#mermaid-42s19s6xl2t .image-shape .label,#mermaid-42s19s6xl2t .icon-shape .label{text-anchor:middle;}#mermaid-42s19s6xl2t .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-42s19s6xl2t .rough-node .label,#mermaid-42s19s6xl2t .node .label,#mermaid-42s19s6xl2t .image-shape .label,#mermaid-42s19s6xl2t .icon-shape .label{text-align:center;}#mermaid-42s19s6xl2t .node.clickable{cursor:pointer;}#mermaid-42s19s6xl2t .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-42s19s6xl2t .arrowheadPath{fill:#0b0b0b;}#mermaid-42s19s6xl2t .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-42s19s6xl2t .flowchart-link{stroke:#999;fill:none;}#mermaid-42s19s6xl2t .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-42s19s6xl2t .edgeLabel p{background-color:#ffffff;}#mermaid-42s19s6xl2t .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-42s19s6xl2t .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-42s19s6xl2t .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-42s19s6xl2t .cluster text{fill:#444;}#mermaid-42s19s6xl2t .cluster span{color:#444;}#mermaid-42s19s6xl2t div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-42s19s6xl2t .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-42s19s6xl2t rect.text{fill:none;stroke-width:0;}#mermaid-42s19s6xl2t .icon-shape,#mermaid-42s19s6xl2t .image-shape{background-color:#ffffff;text-align:center;}#mermaid-42s19s6xl2t .icon-shape p,#mermaid-42s19s6xl2t .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-42s19s6xl2t .icon-shape rect,#mermaid-42s19s6xl2t .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-42s19s6xl2t .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-42s19s6xl2t .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-42s19s6xl2t :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-42s19s6xl2t_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"><g class="cluster" data-look="classic" id="subGraph5"><rect height="152" style="" width="294.125" x="8" y="186"></rect><g class="cluster-label" transform="translate(76.21875, 186)"><foreignobject height="24" width="157.6875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Extension Mechanism</p></span></div></foreignobject></g></g><g class="cluster" data-look="classic" id="subGraph4"><rect height="152" style="" width="1076.5625" x="322.125" y="186"></rect><g class="cluster-label" transform="translate(776.890625, 186)"><foreignobject height="24" width="167.03125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Custom Stride Keepers</p></span></div></foreignobject></g></g><g class="cluster" data-look="classic" id="subGraph3"><rect height="152" style="" width="887.5" x="1418.6875" y="186"></rect><g class="cluster-label" transform="translate(1782.484375, 186)"><foreignobject height="24" width="159.90625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ICA/ICQ Infrastructure</p></span></div></foreignobject></g></g><g class="cluster" data-look="classic" id="subGraph2"><rect height="152" style="" width="1098.765625" x="2326.1875" y="186"></rect><g class="cluster-label" transform="translate(2777.0546875, 186)"><foreignobject height="24" width="197.03125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Core Cosmos SDK Keepers</p></span></div></foreignobject></g></g><g class="cluster" data-look="classic" id="subGraph1"><rect height="152" style="" width="1570" x="3444.953125" y="186"></rect><g class="cluster-label" transform="translate(4161.15625, 186)"><foreignobject height="24" width="137.59375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Core Infrastructure</p></span></div></foreignobject></g></g><g class="cluster" data-look="classic" id="subGraph0"><rect height="128" style="" width="4754.890625" x="115.0625" y="8"></rect><g class="cluster-label" transform="translate(2431.7421875, 8)"><foreignobject height="24" width="121.53125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>StakeIBC Keeper</p></span></div></foreignobject></g></g></g><g class="edgePaths"><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,77.869L2747.674,87.558C2920.13,97.246,3265.042,116.623,3437.497,130.478C3609.953,144.333,3609.953,152.667,3609.953,161C3609.953,169.333,3609.953,177.667,3609.953,185.333C3609.953,193,3609.953,200,3609.953,203.5L3609.953,207" data-edge="true" data-et="edge" data-id="L_Keeper_Codec_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzcuODY5NDEzNDUwOTIyMDR9LHsieCI6MzYwOS45NTMxMjUsInkiOjEzNn0seyJ4IjozNjA5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjM2MDkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6MzYwOS45NTMxMjUsInkiOjIxMX1d" id="L_Keeper_Codec_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,76.614L2799.341,86.512C3023.464,96.409,3471.708,116.205,3695.831,130.269C3919.953,144.333,3919.953,152.667,3919.953,161C3919.953,169.333,3919.953,177.667,3919.953,185.333C3919.953,193,3919.953,200,3919.953,203.5L3919.953,207" data-edge="true" data-et="edge" data-id="L_Keeper_StoreKey_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzYuNjEzODkwMTAxODMzNDN9LHsieCI6MzkxOS45NTMxMjUsInkiOjEzNn0seyJ4IjozOTE5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjM5MTkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6MzkxOS45NTMxMjUsInkiOjIxMX1d" id="L_Keeper_StoreKey_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,75.801L2851.008,85.834C3126.797,95.867,3678.375,115.934,3954.164,130.133C4229.953,144.333,4229.953,152.667,4229.953,161C4229.953,169.333,4229.953,177.667,4229.953,185.333C4229.953,193,4229.953,200,4229.953,203.5L4229.953,207" data-edge="true" data-et="edge" data-id="L_Keeper_MemKey_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzUuODAwODUxNzY2ODE2NjJ9LHsieCI6NDIyOS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0MjI5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQyMjkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDIyOS45NTMxMjUsInkiOjIxMX1d" id="L_Keeper_MemKey_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,75.231L2902.674,85.36C3230.13,95.488,3885.042,115.744,4212.497,130.039C4539.953,144.333,4539.953,152.667,4539.953,161C4539.953,169.333,4539.953,177.667,4539.953,185.333C4539.953,193,4539.953,200,4539.953,203.5L4539.953,207" data-edge="true" data-et="edge" data-id="L_Keeper_ParamStore_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzUuMjMxNDI1MDIyMzcwMzl9LHsieCI6NDUzOS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0NTM5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQ1MzkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDUzOS45NTMxMjUsInkiOjIxMX1d" id="L_Keeper_ParamStore_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,74.81L2954.341,85.009C3333.464,95.207,4091.708,115.603,4470.831,129.968C4849.953,144.333,4849.953,152.667,4849.953,161C4849.953,169.333,4849.953,177.667,4849.953,185.333C4849.953,193,4849.953,200,4849.953,203.5L4849.953,207" data-edge="true" data-et="edge" data-id="L_Keeper_Authority_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6NzQuODEwMzg1NTMzNTQ0MTV9LHsieCI6NDg0OS45NTMxMjUsInkiOjEzNn0seyJ4Ijo0ODQ5Ljk1MzEyNSwieSI6MTYxfSx7IngiOjQ4NDkuOTUzMTI1LCJ5IjoxODZ9LHsieCI6NDg0OS45NTMxMjUsInkiOjIxMX1d" id="L_Keeper_Authority_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2470.742,111L2470.742,115.167C2470.742,119.333,2470.742,127.667,2470.742,136C2470.742,144.333,2470.742,152.667,2470.742,161C2470.742,169.333,2470.742,177.667,2470.742,187.333C2470.742,197,2470.742,208,2470.742,213.5L2470.742,219" data-edge="true" data-et="edge" data-id="L_Keeper_AccountKeeper_0" data-points="W3sieCI6MjQ3MC43NDIxODc1LCJ5IjoxMTF9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxMzZ9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxNjF9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoxODZ9LHsieCI6MjQ3MC43NDIxODc1LCJ5IjoyMjN9XQ==" id="L_Keeper_AccountKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,95.092L2606.065,101.91C2636.911,108.728,2698.604,122.364,2729.451,133.349C2760.297,144.333,2760.297,152.667,2760.297,161C2760.297,169.333,2760.297,177.667,2760.297,185.333C2760.297,193,2760.297,200,2760.297,203.5L2760.297,207" data-edge="true" data-et="edge" data-id="L_Keeper_BankKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6OTUuMDkyMzU2MjU4MjYyOTV9LHsieCI6Mjc2MC4yOTY4NzUsInkiOjEzNn0seyJ4IjoyNzYwLjI5Njg3NSwieSI6MTYxfSx7IngiOjI3NjAuMjk2ODc1LCJ5IjoxODZ9LHsieCI6Mjc2MC4yOTY4NzUsInkiOjIxMX1d" id="L_Keeper_BankKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,83.63L2653.626,92.359C2732.034,101.087,2888.849,118.543,2967.257,131.438C3045.664,144.333,3045.664,152.667,3045.664,161C3045.664,169.333,3045.664,177.667,3045.664,187.333C3045.664,197,3045.664,208,3045.664,213.5L3045.664,219" data-edge="true" data-et="edge" data-id="L_Keeper_StakingKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6ODMuNjMwMjc1ODUyNjk3Mzh9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxMzZ9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxNjF9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoxODZ9LHsieCI6MzA0NS42NjQwNjI1LCJ5IjoyMjN9XQ==" id="L_Keeper_StakingKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2575.219,80.107L2695.264,89.423C2815.31,98.738,3055.401,117.369,3175.447,130.851C3295.492,144.333,3295.492,152.667,3295.492,161C3295.492,169.333,3295.492,177.667,3295.492,187.333C3295.492,197,3295.492,208,3295.492,213.5L3295.492,219" data-edge="true" data-et="edge" data-id="L_Keeper_IBCKeeper_0" data-points="W3sieCI6MjU3NS4yMTg3NSwieSI6ODAuMTA3MzA1MjQ0MDEzMzN9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxMzZ9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxNjF9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoxODZ9LHsieCI6MzI5NS40OTIxODc1LCJ5IjoyMjN9XQ==" id="L_Keeper_IBCKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,79.433L2233.741,88.86C2101.216,98.288,1836.167,117.144,1703.642,130.739C1571.117,144.333,1571.117,152.667,1571.117,161C1571.117,169.333,1571.117,177.667,1571.117,187.333C1571.117,197,1571.117,208,1571.117,213.5L1571.117,219" data-edge="true" data-et="edge" data-id="L_Keeper_ICAController_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc5LjQzMjU0MTMzNjY2ODA1fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTM2fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTYxfSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MTg2fSx7IngiOjE1NzEuMTE3MTg3NSwieSI6MjIzfV0=" id="L_Keeper_ICAController_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,82.808L2280.572,91.674C2194.878,100.539,2023.49,118.269,1937.796,131.301C1852.102,144.333,1852.102,152.667,1852.102,161C1852.102,169.333,1852.102,177.667,1852.102,187.333C1852.102,197,1852.102,208,1852.102,213.5L1852.102,219" data-edge="true" data-et="edge" data-id="L_Keeper_ICQKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjgyLjgwODM3NTIxNzg0MTU0fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTM2fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTYxfSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MTg2fSx7IngiOjE4NTIuMTAxNTYyNSwieSI6MjIzfV0=" id="L_Keeper_ICQKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,92.428L2329.125,99.69C2291.984,106.952,2217.703,121.476,2180.563,132.905C2143.422,144.333,2143.422,152.667,2143.422,161C2143.422,169.333,2143.422,177.667,2143.422,187.333C2143.422,197,2143.422,208,2143.422,213.5L2143.422,219" data-edge="true" data-et="edge" data-id="L_Keeper_ICACallbacks_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjkyLjQyODAwMjAwNDkxNjgyfSx7IngiOjIxNDMuNDIxODc1LCJ5IjoxMzZ9LHsieCI6MjE0My40MjE4NzUsInkiOjE2MX0seyJ4IjoyMTQzLjQyMTg3NSwieSI6MTg2fSx7IngiOjIxNDMuNDIxODc1LCJ5IjoyMjN9XQ==" id="L_Keeper_ICACallbacks_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,75.371L2053.076,85.476C1739.885,95.581,1113.505,115.79,800.315,130.062C487.125,144.333,487.125,152.667,487.125,161C487.125,169.333,487.125,177.667,487.125,185.333C487.125,193,487.125,200,487.125,203.5L487.125,207" data-edge="true" data-et="edge" data-id="L_Keeper_RecordsKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc1LjM3MDg2MjEwMDg4MTA0fSx7IngiOjQ4Ny4xMjUsInkiOjEzNn0seyJ4Ijo0ODcuMTI1LCJ5IjoxNjF9LHsieCI6NDg3LjEyNSwieSI6MTg2fSx7IngiOjQ4Ny4xMjUsInkiOjIxMX1d" id="L_Keeper_RecordsKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,75.945L2101.197,85.954C1836.128,95.963,1305.99,115.982,1040.921,130.158C775.852,144.333,775.852,152.667,775.852,161C775.852,169.333,775.852,177.667,775.852,187.333C775.852,197,775.852,208,775.852,213.5L775.852,219" data-edge="true" data-et="edge" data-id="L_Keeper_RatelimitKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc1Ljk0NTA5MjMyNzEyMjg4fSx7IngiOjc3NS44NTE1NjI1LCJ5IjoxMzZ9LHsieCI6Nzc1Ljg1MTU2MjUsInkiOjE2MX0seyJ4Ijo3NzUuODUxNTYyNSwieSI6MTg2fSx7IngiOjc3NS44NTE1NjI1LCJ5IjoyMjN9XQ==" id="L_Keeper_RatelimitKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,76.629L2142.949,86.524C1919.633,96.42,1473,116.21,1249.684,130.272C1026.367,144.333,1026.367,152.667,1026.367,161C1026.367,169.333,1026.367,177.667,1026.367,187.333C1026.367,197,1026.367,208,1026.367,213.5L1026.367,219" data-edge="true" data-et="edge" data-id="L_Keeper_ICAOracleKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc2LjYyOTMzNzk0ODkzOTg1fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTM2fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTYxfSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MTg2fSx7IngiOjEwMjYuMzY3MTg3NSwieSI6MjIzfV0=" id="L_Keeper_ICAOracleKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,77.55L2182.875,87.291C1999.484,97.033,1632.703,116.517,1449.313,130.425C1265.922,144.333,1265.922,152.667,1265.922,161C1265.922,169.333,1265.922,177.667,1265.922,187.333C1265.922,197,1265.922,208,1265.922,213.5L1265.922,219" data-edge="true" data-et="edge" data-id="L_Keeper_ConsumerKeeper_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc3LjU0OTc5MDIzMDY0OTAyfSx7IngiOjEyNjUuOTIxODc1LCJ5IjoxMzZ9LHsieCI6MTI2NS45MjE4NzUsInkiOjE2MX0seyJ4IjoxMjY1LjkyMTg3NSwieSI6MTg2fSx7IngiOjEyNjUuOTIxODc1LCJ5IjoyMjN9XQ==" id="L_Keeper_ConsumerKeeper_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2366.266,74.887L1997.732,85.073C1629.198,95.258,892.13,115.629,523.596,129.981C155.063,144.333,155.063,152.667,155.063,161C155.063,169.333,155.063,177.667,155.063,187.333C155.063,197,155.063,208,155.063,213.5L155.063,219" data-edge="true" data-et="edge" data-id="L_Keeper_Hooks_0" data-points="W3sieCI6MjM2Ni4yNjU2MjUsInkiOjc0Ljg4NzQ4OTE2MTg2MTl9LHsieCI6MTU1LjA2MjUsInkiOjEzNn0seyJ4IjoxNTUuMDYyNSwieSI6MTYxfSx7IngiOjE1NS4wNjI1LCJ5IjoxODZ9LHsieCI6MTU1LjA2MjUsInkiOjIyM31d" id="L_Keeper_Hooks_0" marker-end="url(#mermaid-42s19s6xl2t_flowchart-v2-pointEnd)" style=";"></path></g><g class="edgeLabels"><g class="edgeLabel"><g class="label" data-id="L_Keeper_Codec_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_StoreKey_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_MemKey_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ParamStore_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_Authority_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_AccountKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_BankKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_StakingKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_IBCKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ICAController_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ICQKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ICACallbacks_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_RecordsKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_RatelimitKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ICAOracleKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_ConsumerKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Keeper_Hooks_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g></g><g class="nodes"><g class="node default" id="flowchart-Keeper-0" transform="translate(2470.7421875, 72)"><rect class="basic label-container" height="78" style="" width="208.953125" x="-104.4765625" y="-39"></rect><g class="label" style="" transform="translate(-74.4765625, -24)"><rect></rect><foreignobject height="48" width="148.953125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>stakeibc.Keeper<br/>Central Orchestrator</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Codec-1" transform="translate(3609.953125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>cdc: codec.Codec<br/>Protobuf Encoding/Decoding</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-StoreKey-2" transform="translate(3919.953125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>storeKey: storetypes.StoreKey<br/>Persistent State Storage</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-MemKey-3" transform="translate(4229.953125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>memKey: storetypes.StoreKey<br/>In-Memory Cache</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ParamStore-4" transform="translate(4539.953125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>paramstore: paramtypes.Subspace<br/>Module Parameters</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Authority-5" transform="translate(4849.953125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>authority: string<br/>Governance Authority Address</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AccountKeeper-6" transform="translate(2470.7421875, 262)"><rect class="basic label-container" height="78" style="" width="219.109375" x="-109.5546875" y="-39"></rect><g class="label" style="" transform="translate(-79.5546875, -24)"><rect></rect><foreignobject height="48" width="159.109375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>AccountKeeper<br/>Account Management</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-BankKeeper-7" transform="translate(2760.296875, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>bankKeeper<br/>Token Transfers &amp; Balances</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-StakingKeeper-8" transform="translate(3045.6640625, 262)"><rect class="basic label-container" height="78" style="" width="210.734375" x="-105.3671875" y="-39"></rect><g class="label" style="" transform="translate(-75.3671875, -24)"><rect></rect><foreignobject height="48" width="150.734375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>StakingKeeper<br/>Validator Information</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-IBCKeeper-9" transform="translate(3295.4921875, 262)"><rect class="basic label-container" height="78" style="" width="188.921875" x="-94.4609375" y="-39"></rect><g class="label" style="" transform="translate(-64.4609375, -24)"><rect></rect><foreignobject height="48" width="128.921875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>IBCKeeper<br/>IBC Core Protocol</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ICAController-10" transform="translate(1571.1171875, 262)"><rect class="basic label-container" height="78" style="" width="234.859375" x="-117.4296875" y="-39"></rect><g class="label" style="" transform="translate(-87.4296875, -24)"><rect></rect><foreignobject height="48" width="174.859375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ICAControllerKeeper<br/>Initiate ICA Transactions</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ICQKeeper-11" transform="translate(1852.1015625, 262)"><rect class="basic label-container" height="78" style="" width="227.109375" x="-113.5546875" y="-39"></rect><g class="label" style="" transform="translate(-83.5546875, -24)"><rect></rect><foreignobject height="48" width="167.109375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>InterchainQueryKeeper<br/>Submit ICQ Queries</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ICACallbacks-12" transform="translate(2143.421875, 262)"><rect class="basic label-container" height="78" style="" width="255.53125" x="-127.765625" y="-39"></rect><g class="label" style="" transform="translate(-97.765625, -24)"><rect></rect><foreignobject height="48" width="195.53125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ICACallbacksKeeper<br/>Register/Execute Callbacks</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-RecordsKeeper-13" transform="translate(487.125, 262)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>RecordsKeeper<br/>Deposit/Unbonding Records</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-RatelimitKeeper-14" transform="translate(775.8515625, 262)"><rect class="basic label-container" height="78" style="" width="217.453125" x="-108.7265625" y="-39"></rect><g class="label" style="" transform="translate(-78.7265625, -24)"><rect></rect><foreignobject height="48" width="157.453125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>RatelimitKeeper<br/>Transfer Safety Limits</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ICAOracleKeeper-15" transform="translate(1026.3671875, 262)"><rect class="basic label-container" height="78" style="" width="183.578125" x="-91.7890625" y="-39"></rect><g class="label" style="" transform="translate(-61.7890625, -24)"><rect></rect><foreignobject height="48" width="123.578125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ICAOracleKeeper<br/>Price Feeds</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ConsumerKeeper-16" transform="translate(1265.921875, 262)"><rect class="basic label-container" height="78" style="" width="195.53125" x="-97.765625" y="-39"></rect><g class="label" style="" transform="translate(-67.765625, -24)"><rect></rect><foreignobject height="48" width="135.53125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ConsumerKeeper<br/>Interchain Security</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Hooks-17" transform="translate(155.0625, 262)"><rect class="basic label-container" height="78" style="" width="224.125" x="-112.0625" y="-39"></rect><g class="label" style="" transform="translate(-82.0625, -24)"><rect></rect><foreignobject height="48" width="164.125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>hooks: StakeIBCHooks<br/>Epoch Triggers</p></span></div></foreignobject></g></g></g></g></g></svg>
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
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-fpflxwxb3zm" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-0.09014112324041434 0 1366.1177822464808 129" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-fpflxwxb3zm{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-fpflxwxb3zm .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-fpflxwxb3zm .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-fpflxwxb3zm .error-icon{fill:#dddddd;}#mermaid-fpflxwxb3zm .error-text{fill:#222222;stroke:#222222;}#mermaid-fpflxwxb3zm .edge-thickness-normal{stroke-width:1px;}#mermaid-fpflxwxb3zm .edge-thickness-thick{stroke-width:3.5px;}#mermaid-fpflxwxb3zm .edge-pattern-solid{stroke-dasharray:0;}#mermaid-fpflxwxb3zm .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-fpflxwxb3zm .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-fpflxwxb3zm .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-fpflxwxb3zm .marker{fill:#999;stroke:#999;}#mermaid-fpflxwxb3zm .marker.cross{stroke:#999;}#mermaid-fpflxwxb3zm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-fpflxwxb3zm p{margin:0;}#mermaid-fpflxwxb3zm .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-fpflxwxb3zm .cluster-label text{fill:#444;}#mermaid-fpflxwxb3zm .cluster-label span{color:#444;}#mermaid-fpflxwxb3zm .cluster-label span p{background-color:transparent;}#mermaid-fpflxwxb3zm .label text,#mermaid-fpflxwxb3zm span{fill:#333;color:#333;}#mermaid-fpflxwxb3zm .node rect,#mermaid-fpflxwxb3zm .node circle,#mermaid-fpflxwxb3zm .node ellipse,#mermaid-fpflxwxb3zm .node polygon,#mermaid-fpflxwxb3zm .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-fpflxwxb3zm .rough-node .label text,#mermaid-fpflxwxb3zm .node .label text,#mermaid-fpflxwxb3zm .image-shape .label,#mermaid-fpflxwxb3zm .icon-shape .label{text-anchor:middle;}#mermaid-fpflxwxb3zm .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-fpflxwxb3zm .rough-node .label,#mermaid-fpflxwxb3zm .node .label,#mermaid-fpflxwxb3zm .image-shape .label,#mermaid-fpflxwxb3zm .icon-shape .label{text-align:center;}#mermaid-fpflxwxb3zm .node.clickable{cursor:pointer;}#mermaid-fpflxwxb3zm .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-fpflxwxb3zm .arrowheadPath{fill:#0b0b0b;}#mermaid-fpflxwxb3zm .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-fpflxwxb3zm .flowchart-link{stroke:#999;fill:none;}#mermaid-fpflxwxb3zm .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-fpflxwxb3zm .edgeLabel p{background-color:#ffffff;}#mermaid-fpflxwxb3zm .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-fpflxwxb3zm .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-fpflxwxb3zm .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-fpflxwxb3zm .cluster text{fill:#444;}#mermaid-fpflxwxb3zm .cluster span{color:#444;}#mermaid-fpflxwxb3zm div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-fpflxwxb3zm .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-fpflxwxb3zm rect.text{fill:none;stroke-width:0;}#mermaid-fpflxwxb3zm .icon-shape,#mermaid-fpflxwxb3zm .image-shape{background-color:#ffffff;text-align:center;}#mermaid-fpflxwxb3zm .icon-shape p,#mermaid-fpflxwxb3zm .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-fpflxwxb3zm .icon-shape rect,#mermaid-fpflxwxb3zm .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-fpflxwxb3zm .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-fpflxwxb3zm .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-fpflxwxb3zm :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-fpflxwxb3zm_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M143.766,57L147.932,57C152.099,57,160.432,57,168.099,57C175.766,57,182.766,57,186.266,57L189.766,57" data-edge="true" data-et="edge" data-id="L_App_NewKeeper_0" data-points="W3sieCI6MTQzLjc2NTYyNSwieSI6NTd9LHsieCI6MTY4Ljc2NTYyNSwieSI6NTd9LHsieCI6MTkzLjc2NTYyNSwieSI6NTd9XQ==" id="L_App_NewKeeper_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M402.281,57L406.448,57C410.615,57,418.948,57,426.615,57C434.281,57,441.281,57,444.781,57L448.281,57" data-edge="true" data-et="edge" data-id="L_NewKeeper_ParamCheck_0" data-points="W3sieCI6NDAyLjI4MTI1LCJ5Ijo1N30seyJ4Ijo0MjcuMjgxMjUsInkiOjU3fSx7IngiOjQ1Mi4yODEyNSwieSI6NTd9XQ==" id="L_NewKeeper_ParamCheck_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M645.862,84L651.824,85.667C657.786,87.333,669.709,90.667,680.896,92.333C692.083,94,702.534,94,707.759,94L712.984,94" data-edge="true" data-et="edge" data-id="L_ParamCheck_SetTable_0" data-points="W3sieCI6NjQ1Ljg2MjExOTkzMjQzMjQsInkiOjg0fSx7IngiOjY4MS42MzI4MTI1LCJ5Ijo5NH0seyJ4Ijo3MTYuOTg0Mzc1LCJ5Ijo5NH1d" id="L_ParamCheck_SetTable_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M645.862,30L651.824,28.333C657.786,26.667,669.709,23.333,697.381,21.667C725.052,20,768.471,20,810.165,20C851.859,20,891.828,20,916.523,21.468C941.218,22.937,950.639,25.873,955.349,27.341L960.06,28.81" data-edge="true" data-et="edge" data-id="L_ParamCheck_Construct_0" data-points="W3sieCI6NjQ1Ljg2MjExOTkzMjQzMjQsInkiOjMwfSx7IngiOjY4MS42MzI4MTI1LCJ5IjoyMH0seyJ4Ijo4MTEuODkwNjI1LCJ5IjoyMH0seyJ4Ijo5MzEuNzk2ODc1LCJ5IjoyMH0seyJ4Ijo5NjMuODc4ODAwNjc1Njc1NiwieSI6MzB9XQ==" id="L_ParamCheck_Construct_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M906.797,94L910.964,94C915.13,94,923.464,94,932.341,92.532C941.218,91.063,950.639,88.127,955.349,86.659L960.06,85.19" data-edge="true" data-et="edge" data-id="L_SetTable_Construct_0" data-points="W3sieCI6OTA2Ljc5Njg3NSwieSI6OTR9LHsieCI6OTMxLjc5Njg3NSwieSI6OTR9LHsieCI6OTYzLjg3ODgwMDY3NTY3NTYsInkiOjg0fV0=" id="L_SetTable_Construct_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1144.203,57L1148.37,57C1152.536,57,1160.87,57,1168.536,57C1176.203,57,1183.203,57,1186.703,57L1190.203,57" data-edge="true" data-et="edge" data-id="L_Construct_Return_0" data-points="W3sieCI6MTE0NC4yMDMxMjUsInkiOjU3fSx7IngiOjExNjkuMjAzMTI1LCJ5Ijo1N30seyJ4IjoxMTk0LjIwMzEyNSwieSI6NTd9XQ==" id="L_Construct_Return_0" marker-end="url(#mermaid-fpflxwxb3zm_flowchart-v2-pointEnd)" style=";"></path></g><g class="edgeLabels"><g class="edgeLabel"><g class="label" data-id="L_App_NewKeeper_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_NewKeeper_ParamCheck_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(681.6328125, 94)"><g class="label" data-id="L_ParamCheck_SetTable_0" transform="translate(-10.3515625, -12)"><foreignobject height="24" width="20.703125"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>No</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(811.890625, 20)"><g class="label" data-id="L_ParamCheck_Construct_0" transform="translate(-12.8671875, -12)"><foreignobject height="24" width="25.734375"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Yes</p></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_SetTable_Construct_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_Construct_Return_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g></g><g class="nodes"><g class="node default" id="flowchart-App-0" transform="translate(75.8828125, 57)"><rect class="basic label-container" height="54" style="" width="135.765625" x="-67.8828125" y="-27"></rect><g class="label" style="" transform="translate(-37.8828125, -12)"><rect></rect><foreignobject height="24" width="75.765625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>app.New()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-NewKeeper-1" transform="translate(298.0234375, 57)"><rect class="basic label-container" height="54" style="" width="208.515625" x="-104.2578125" y="-27"></rect><g class="label" style="" transform="translate(-74.2578125, -12)"><rect></rect><foreignobject height="24" width="148.515625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>keeper.NewKeeper()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ParamCheck-2" transform="translate(549.28125, 57)"><rect class="basic label-container" height="54" style="" width="194" x="-97" y="-27"></rect><g class="label" style="" transform="translate(-67, -12)"><rect></rect><foreignobject height="24" width="134"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ps.HasKeyTable()?</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-SetTable-3" transform="translate(811.890625, 94)"><rect class="basic label-container" height="54" style="" width="189.8125" x="-94.90625" y="-27"></rect><g class="label" style="" transform="translate(-64.90625, -12)"><rect></rect><foreignobject height="24" width="129.8125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>ps.WithKeyTable()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Construct-4" transform="translate(1050.5, 57)"><rect class="basic label-container" height="54" style="" width="187.40625" x="-93.703125" y="-27"></rect><g class="label" style="" transform="translate(-63.703125, -12)"><rect></rect><foreignobject height="24" width="127.40625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Construct Keeper</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Return-5" transform="translate(1276.0703125, 57)"><rect class="basic label-container" height="54" style="" width="163.734375" x="-81.8671875" y="-27"></rect><g class="label" style="" transform="translate(-51.8671875, -12)"><rect></rect><foreignobject height="24" width="103.734375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Return Keeper</p></span></div></foreignobject></g></g></g></g></g></svg>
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
<svg aria-roledescription="sequence" id="mermaid-jlweibd2t6s" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-73.71428571428578 -10 1651.4285714285716 1445" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="ICA" rx="3" ry="3" stroke="#666" width="180" x="1324" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="1414" y="1391.5"><tspan dy="0" x="1414">"ICAControllerKeeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="Ratelimit" rx="3" ry="3" stroke="#666" width="150" x="1124" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="1199" y="1391.5"><tspan dy="0" x="1199">"RatelimitKeeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="Records" rx="3" ry="3" stroke="#666" width="150" x="924" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="999" y="1391.5"><tspan dy="0" x="999">"RecordsKeeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="Account" rx="3" ry="3" stroke="#666" width="150" x="724" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="799" y="1391.5"><tspan dy="0" x="799">"AccountKeeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="Bank" rx="3" ry="3" stroke="#666" width="150" x="524" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="599" y="1391.5"><tspan dy="0" x="599">"BankKeeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="StakeIBC" rx="3" ry="3" stroke="#666" width="150" x="208" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="283" y="1391.5"><tspan dy="0" x="283">"stakeibc.Keeper"</tspan></text></g><g><rect class="actor actor-bottom" fill="#eaeaea" height="65" name="User" rx="3" ry="3" stroke="#666" width="150" x="0" y="1359"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="75" y="1391.5"><tspan dy="0" x="75">User</tspan></text></g><g><line class="actor-line 200" id="actor6" name="ICA" stroke="#999" stroke-width="0.5px" x1="1414" x2="1414" y1="65" y2="1359"></line><g id="root-6"><rect class="actor actor-top" fill="#eaeaea" height="65" name="ICA" rx="3" ry="3" stroke="#666" width="180" x="1324" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="1414" y="32.5"><tspan dy="0" x="1414">"ICAControllerKeeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor5" name="Ratelimit" stroke="#999" stroke-width="0.5px" x1="1199" x2="1199" y1="65" y2="1359"></line><g id="root-5"><rect class="actor actor-top" fill="#eaeaea" height="65" name="Ratelimit" rx="3" ry="3" stroke="#666" width="150" x="1124" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="1199" y="32.5"><tspan dy="0" x="1199">"RatelimitKeeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor4" name="Records" stroke="#999" stroke-width="0.5px" x1="999" x2="999" y1="65" y2="1359"></line><g id="root-4"><rect class="actor actor-top" fill="#eaeaea" height="65" name="Records" rx="3" ry="3" stroke="#666" width="150" x="924" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="999" y="32.5"><tspan dy="0" x="999">"RecordsKeeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor3" name="Account" stroke="#999" stroke-width="0.5px" x1="799" x2="799" y1="65" y2="1359"></line><g id="root-3"><rect class="actor actor-top" fill="#eaeaea" height="65" name="Account" rx="3" ry="3" stroke="#666" width="150" x="724" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="799" y="32.5"><tspan dy="0" x="799">"AccountKeeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor2" name="Bank" stroke="#999" stroke-width="0.5px" x1="599" x2="599" y1="65" y2="1359"></line><g id="root-2"><rect class="actor actor-top" fill="#eaeaea" height="65" name="Bank" rx="3" ry="3" stroke="#666" width="150" x="524" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="599" y="32.5"><tspan dy="0" x="599">"BankKeeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor1" name="StakeIBC" stroke="#999" stroke-width="0.5px" x1="283" x2="283" y1="65" y2="1359"></line><g id="root-1"><rect class="actor actor-top" fill="#eaeaea" height="65" name="StakeIBC" rx="3" ry="3" stroke="#666" width="150" x="208" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="283" y="32.5"><tspan dy="0" x="283">"stakeibc.Keeper"</tspan></text></g></g><g><line class="actor-line 200" id="actor0" name="User" stroke="#999" stroke-width="0.5px" x1="75" x2="75" y1="65" y2="1359"></line><g id="root-0"><rect class="actor actor-top" fill="#eaeaea" height="65" name="User" rx="3" ry="3" stroke="#666" width="150" x="0" y="0"></rect><text alignment-baseline="central" class="actor actor-box" dominant-baseline="central" style="text-anchor: middle; font-size: 16px; font-weight: 400;" x="75" y="32.5"><tspan dy="0" x="75">User</tspan></text></g></g><style>#mermaid-jlweibd2t6s{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-jlweibd2t6s .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-jlweibd2t6s .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-jlweibd2t6s .error-icon{fill:#dddddd;}#mermaid-jlweibd2t6s .error-text{fill:#222222;stroke:#222222;}#mermaid-jlweibd2t6s .edge-thickness-normal{stroke-width:1px;}#mermaid-jlweibd2t6s .edge-thickness-thick{stroke-width:3.5px;}#mermaid-jlweibd2t6s .edge-pattern-solid{stroke-dasharray:0;}#mermaid-jlweibd2t6s .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-jlweibd2t6s .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-jlweibd2t6s .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-jlweibd2t6s .marker{fill:#999;stroke:#999;}#mermaid-jlweibd2t6s .marker.cross{stroke:#999;}#mermaid-jlweibd2t6s svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-jlweibd2t6s p{margin:0;}#mermaid-jlweibd2t6s .actor{stroke:#cccccc;fill:#ffffff;}#mermaid-jlweibd2t6s text.actor&gt;tspan{fill:#333;stroke:none;}#mermaid-jlweibd2t6s .actor-line{stroke:#cccccc;}#mermaid-jlweibd2t6s .innerArc{stroke-width:1.5;stroke-dasharray:none;}#mermaid-jlweibd2t6s .messageLine0{stroke-width:1.5;stroke-dasharray:none;stroke:#999999;}#mermaid-jlweibd2t6s .messageLine1{stroke-width:1.5;stroke-dasharray:2,2;stroke:#999999;}#mermaid-jlweibd2t6s #arrowhead path{fill:#999999;stroke:#999999;}#mermaid-jlweibd2t6s .sequenceNumber{fill:#666666;}#mermaid-jlweibd2t6s #sequencenumber{fill:#999999;}#mermaid-jlweibd2t6s #crosshead path{fill:#999999;stroke:#999999;}#mermaid-jlweibd2t6s .messageText{fill:#333333;stroke:none;}#mermaid-jlweibd2t6s .labelBox{stroke:#dddddd;fill:#ffffff;}#mermaid-jlweibd2t6s .labelText,#mermaid-jlweibd2t6s .labelText&gt;tspan{fill:#333;stroke:none;}#mermaid-jlweibd2t6s .loopText,#mermaid-jlweibd2t6s .loopText&gt;tspan{fill:#333;stroke:none;}#mermaid-jlweibd2t6s .loopLine{stroke-width:2px;stroke-dasharray:2,2;stroke:#dddddd;fill:#dddddd;}#mermaid-jlweibd2t6s .note{stroke:#e6d280;fill:#fff5ad;}#mermaid-jlweibd2t6s .noteText,#mermaid-jlweibd2t6s .noteText&gt;tspan{fill:#333;stroke:none;}#mermaid-jlweibd2t6s .activation0{fill:hsl(-120, 0%, 91.7647058824%);stroke:hsl(-120, 0%, 81.7647058824%);}#mermaid-jlweibd2t6s .activation1{fill:hsl(-120, 0%, 91.7647058824%);stroke:hsl(-120, 0%, 81.7647058824%);}#mermaid-jlweibd2t6s .activation2{fill:hsl(-120, 0%, 91.7647058824%);stroke:hsl(-120, 0%, 81.7647058824%);}#mermaid-jlweibd2t6s .actorPopupMenu{position:absolute;}#mermaid-jlweibd2t6s .actorPopupMenuPanel{position:absolute;fill:#ffffff;box-shadow:0px 8px 16px 0px rgba(0,0,0,0.2);filter:drop-shadow(3px 5px 2px rgb(0 0 0 / 0.4));}#mermaid-jlweibd2t6s .actor-man line{stroke:#cccccc;fill:#ffffff;}#mermaid-jlweibd2t6s .actor-man circle,#mermaid-jlweibd2t6s line{stroke:#cccccc;fill:#ffffff;stroke-width:2px;}#mermaid-jlweibd2t6s :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g></g><defs><symbol height="24" id="computer" width="24"><path d="M2 2v13h20v-13h-20zm18 11h-16v-9h16v9zm-10.228 6l.466-1h3.524l.467 1h-4.457zm14.228 3h-24l2-6h2.104l-1.33 4h18.45l-1.297-4h2.073l2 6zm-5-10h-14v-7h14v7z" transform="scale(.5)"></path></symbol></defs><defs><symbol clip-rule="evenodd" fill-rule="evenodd" id="database"><path d="M12.258.001l.256.004.255.005.253.008.251.01.249.012.247.015.246.016.242.019.241.02.239.023.236.024.233.027.231.028.229.031.225.032.223.034.22.036.217.038.214.04.211.041.208.043.205.045.201.046.198.048.194.05.191.051.187.053.183.054.18.056.175.057.172.059.168.06.163.061.16.063.155.064.15.066.074.033.073.033.071.034.07.034.069.035.068.035.067.035.066.035.064.036.064.036.062.036.06.036.06.037.058.037.058.037.055.038.055.038.053.038.052.038.051.039.05.039.048.039.047.039.045.04.044.04.043.04.041.04.04.041.039.041.037.041.036.041.034.041.033.042.032.042.03.042.029.042.027.042.026.043.024.043.023.043.021.043.02.043.018.044.017.043.015.044.013.044.012.044.011.045.009.044.007.045.006.045.004.045.002.045.001.045v17l-.001.045-.002.045-.004.045-.006.045-.007.045-.009.044-.011.045-.012.044-.013.044-.015.044-.017.043-.018.044-.02.043-.021.043-.023.043-.024.043-.026.043-.027.042-.029.042-.03.042-.032.042-.033.042-.034.041-.036.041-.037.041-.039.041-.04.041-.041.04-.043.04-.044.04-.045.04-.047.039-.048.039-.05.039-.051.039-.052.038-.053.038-.055.038-.055.038-.058.037-.058.037-.06.037-.06.036-.062.036-.064.036-.064.036-.066.035-.067.035-.068.035-.069.035-.07.034-.071.034-.073.033-.074.033-.15.066-.155.064-.16.063-.163.061-.168.06-.172.059-.175.057-.18.056-.183.054-.187.053-.191.051-.194.05-.198.048-.201.046-.205.045-.208.043-.211.041-.214.04-.217.038-.22.036-.223.034-.225.032-.229.031-.231.028-.233.027-.236.024-.239.023-.241.02-.242.019-.246.016-.247.015-.249.012-.251.01-.253.008-.255.005-.256.004-.258.001-.258-.001-.256-.004-.255-.005-.253-.008-.251-.01-.249-.012-.247-.015-.245-.016-.243-.019-.241-.02-.238-.023-.236-.024-.234-.027-.231-.028-.228-.031-.226-.032-.223-.034-.22-.036-.217-.038-.214-.04-.211-.041-.208-.043-.204-.045-.201-.046-.198-.048-.195-.05-.19-.051-.187-.053-.184-.054-.179-.056-.176-.057-.172-.059-.167-.06-.164-.061-.159-.063-.155-.064-.151-.066-.074-.033-.072-.033-.072-.034-.07-.034-.069-.035-.068-.035-.067-.035-.066-.035-.064-.036-.063-.036-.062-.036-.061-.036-.06-.037-.058-.037-.057-.037-.056-.038-.055-.038-.053-.038-.052-.038-.051-.039-.049-.039-.049-.039-.046-.039-.046-.04-.044-.04-.043-.04-.041-.04-.04-.041-.039-.041-.037-.041-.036-.041-.034-.041-.033-.042-.032-.042-.03-.042-.029-.042-.027-.042-.026-.043-.024-.043-.023-.043-.021-.043-.02-.043-.018-.044-.017-.043-.015-.044-.013-.044-.012-.044-.011-.045-.009-.044-.007-.045-.006-.045-.004-.045-.002-.045-.001-.045v-17l.001-.045.002-.045.004-.045.006-.045.007-.045.009-.044.011-.045.012-.044.013-.044.015-.044.017-.043.018-.044.02-.043.021-.043.023-.043.024-.043.026-.043.027-.042.029-.042.03-.042.032-.042.033-.042.034-.041.036-.041.037-.041.039-.041.04-.041.041-.04.043-.04.044-.04.046-.04.046-.039.049-.039.049-.039.051-.039.052-.038.053-.038.055-.038.056-.038.057-.037.058-.037.06-.037.061-.036.062-.036.063-.036.064-.036.066-.035.067-.035.068-.035.069-.035.07-.034.072-.034.072-.033.074-.033.151-.066.155-.064.159-.063.164-.061.167-.06.172-.059.176-.057.179-.056.184-.054.187-.053.19-.051.195-.05.198-.048.201-.046.204-.045.208-.043.211-.041.214-.04.217-.038.22-.036.223-.034.226-.032.228-.031.231-.028.234-.027.236-.024.238-.023.241-.02.243-.019.245-.016.247-.015.249-.012.251-.01.253-.008.255-.005.256-.004.258-.001.258.001zm-9.258 20.499v.01l.001.021.003.021.004.022.005.021.006.022.007.022.009.023.01.022.011.023.012.023.013.023.015.023.016.024.017.023.018.024.019.024.021.024.022.025.023.024.024.025.052.049.056.05.061.051.066.051.07.051.075.051.079.052.084.052.088.052.092.052.097.052.102.051.105.052.11.052.114.051.119.051.123.051.127.05.131.05.135.05.139.048.144.049.147.047.152.047.155.047.16.045.163.045.167.043.171.043.176.041.178.041.183.039.187.039.19.037.194.035.197.035.202.033.204.031.209.03.212.029.216.027.219.025.222.024.226.021.23.02.233.018.236.016.24.015.243.012.246.01.249.008.253.005.256.004.259.001.26-.001.257-.004.254-.005.25-.008.247-.011.244-.012.241-.014.237-.016.233-.018.231-.021.226-.021.224-.024.22-.026.216-.027.212-.028.21-.031.205-.031.202-.034.198-.034.194-.036.191-.037.187-.039.183-.04.179-.04.175-.042.172-.043.168-.044.163-.045.16-.046.155-.046.152-.047.148-.048.143-.049.139-.049.136-.05.131-.05.126-.05.123-.051.118-.052.114-.051.11-.052.106-.052.101-.052.096-.052.092-.052.088-.053.083-.051.079-.052.074-.052.07-.051.065-.051.06-.051.056-.05.051-.05.023-.024.023-.025.021-.024.02-.024.019-.024.018-.024.017-.024.015-.023.014-.024.013-.023.012-.023.01-.023.01-.022.008-.022.006-.022.006-.022.004-.022.004-.021.001-.021.001-.021v-4.127l-.077.055-.08.053-.083.054-.085.053-.087.052-.09.052-.093.051-.095.05-.097.05-.1.049-.102.049-.105.048-.106.047-.109.047-.111.046-.114.045-.115.045-.118.044-.12.043-.122.042-.124.042-.126.041-.128.04-.13.04-.132.038-.134.038-.135.037-.138.037-.139.035-.142.035-.143.034-.144.033-.147.032-.148.031-.15.03-.151.03-.153.029-.154.027-.156.027-.158.026-.159.025-.161.024-.162.023-.163.022-.165.021-.166.02-.167.019-.169.018-.169.017-.171.016-.173.015-.173.014-.175.013-.175.012-.177.011-.178.01-.179.008-.179.008-.181.006-.182.005-.182.004-.184.003-.184.002h-.37l-.184-.002-.184-.003-.182-.004-.182-.005-.181-.006-.179-.008-.179-.008-.178-.01-.176-.011-.176-.012-.175-.013-.173-.014-.172-.015-.171-.016-.17-.017-.169-.018-.167-.019-.166-.02-.165-.021-.163-.022-.162-.023-.161-.024-.159-.025-.157-.026-.156-.027-.155-.027-.153-.029-.151-.03-.15-.03-.148-.031-.146-.032-.145-.033-.143-.034-.141-.035-.14-.035-.137-.037-.136-.037-.134-.038-.132-.038-.13-.04-.128-.04-.126-.041-.124-.042-.122-.042-.12-.044-.117-.043-.116-.045-.113-.045-.112-.046-.109-.047-.106-.047-.105-.048-.102-.049-.1-.049-.097-.05-.095-.05-.093-.052-.09-.051-.087-.052-.085-.053-.083-.054-.08-.054-.077-.054v4.127zm0-5.654v.011l.001.021.003.021.004.021.005.022.006.022.007.022.009.022.01.022.011.023.012.023.013.023.015.024.016.023.017.024.018.024.019.024.021.024.022.024.023.025.024.024.052.05.056.05.061.05.066.051.07.051.075.052.079.051.084.052.088.052.092.052.097.052.102.052.105.052.11.051.114.051.119.052.123.05.127.051.131.05.135.049.139.049.144.048.147.048.152.047.155.046.16.045.163.045.167.044.171.042.176.042.178.04.183.04.187.038.19.037.194.036.197.034.202.033.204.032.209.03.212.028.216.027.219.025.222.024.226.022.23.02.233.018.236.016.24.014.243.012.246.01.249.008.253.006.256.003.259.001.26-.001.257-.003.254-.006.25-.008.247-.01.244-.012.241-.015.237-.016.233-.018.231-.02.226-.022.224-.024.22-.025.216-.027.212-.029.21-.03.205-.032.202-.033.198-.035.194-.036.191-.037.187-.039.183-.039.179-.041.175-.042.172-.043.168-.044.163-.045.16-.045.155-.047.152-.047.148-.048.143-.048.139-.05.136-.049.131-.05.126-.051.123-.051.118-.051.114-.052.11-.052.106-.052.101-.052.096-.052.092-.052.088-.052.083-.052.079-.052.074-.051.07-.052.065-.051.06-.05.056-.051.051-.049.023-.025.023-.024.021-.025.02-.024.019-.024.018-.024.017-.024.015-.023.014-.023.013-.024.012-.022.01-.023.01-.023.008-.022.006-.022.006-.022.004-.021.004-.022.001-.021.001-.021v-4.139l-.077.054-.08.054-.083.054-.085.052-.087.053-.09.051-.093.051-.095.051-.097.05-.1.049-.102.049-.105.048-.106.047-.109.047-.111.046-.114.045-.115.044-.118.044-.12.044-.122.042-.124.042-.126.041-.128.04-.13.039-.132.039-.134.038-.135.037-.138.036-.139.036-.142.035-.143.033-.144.033-.147.033-.148.031-.15.03-.151.03-.153.028-.154.028-.156.027-.158.026-.159.025-.161.024-.162.023-.163.022-.165.021-.166.02-.167.019-.169.018-.169.017-.171.016-.173.015-.173.014-.175.013-.175.012-.177.011-.178.009-.179.009-.179.007-.181.007-.182.005-.182.004-.184.003-.184.002h-.37l-.184-.002-.184-.003-.182-.004-.182-.005-.181-.007-.179-.007-.179-.009-.178-.009-.176-.011-.176-.012-.175-.013-.173-.014-.172-.015-.171-.016-.17-.017-.169-.018-.167-.019-.166-.02-.165-.021-.163-.022-.162-.023-.161-.024-.159-.025-.157-.026-.156-.027-.155-.028-.153-.028-.151-.03-.15-.03-.148-.031-.146-.033-.145-.033-.143-.033-.141-.035-.14-.036-.137-.036-.136-.037-.134-.038-.132-.039-.13-.039-.128-.04-.126-.041-.124-.042-.122-.043-.12-.043-.117-.044-.116-.044-.113-.046-.112-.046-.109-.046-.106-.047-.105-.048-.102-.049-.1-.049-.097-.05-.095-.051-.093-.051-.09-.051-.087-.053-.085-.052-.083-.054-.08-.054-.077-.054v4.139zm0-5.666v.011l.001.02.003.022.004.021.005.022.006.021.007.022.009.023.01.022.011.023.012.023.013.023.015.023.016.024.017.024.018.023.019.024.021.025.022.024.023.024.024.025.052.05.056.05.061.05.066.051.07.051.075.052.079.051.084.052.088.052.092.052.097.052.102.052.105.051.11.052.114.051.119.051.123.051.127.05.131.05.135.05.139.049.144.048.147.048.152.047.155.046.16.045.163.045.167.043.171.043.176.042.178.04.183.04.187.038.19.037.194.036.197.034.202.033.204.032.209.03.212.028.216.027.219.025.222.024.226.021.23.02.233.018.236.017.24.014.243.012.246.01.249.008.253.006.256.003.259.001.26-.001.257-.003.254-.006.25-.008.247-.01.244-.013.241-.014.237-.016.233-.018.231-.02.226-.022.224-.024.22-.025.216-.027.212-.029.21-.03.205-.032.202-.033.198-.035.194-.036.191-.037.187-.039.183-.039.179-.041.175-.042.172-.043.168-.044.163-.045.16-.045.155-.047.152-.047.148-.048.143-.049.139-.049.136-.049.131-.051.126-.05.123-.051.118-.052.114-.051.11-.052.106-.052.101-.052.096-.052.092-.052.088-.052.083-.052.079-.052.074-.052.07-.051.065-.051.06-.051.056-.05.051-.049.023-.025.023-.025.021-.024.02-.024.019-.024.018-.024.017-.024.015-.023.014-.024.013-.023.012-.023.01-.022.01-.023.008-.022.006-.022.006-.022.004-.022.004-.021.001-.021.001-.021v-4.153l-.077.054-.08.054-.083.053-.085.053-.087.053-.09.051-.093.051-.095.051-.097.05-.1.049-.102.048-.105.048-.106.048-.109.046-.111.046-.114.046-.115.044-.118.044-.12.043-.122.043-.124.042-.126.041-.128.04-.13.039-.132.039-.134.038-.135.037-.138.036-.139.036-.142.034-.143.034-.144.033-.147.032-.148.032-.15.03-.151.03-.153.028-.154.028-.156.027-.158.026-.159.024-.161.024-.162.023-.163.023-.165.021-.166.02-.167.019-.169.018-.169.017-.171.016-.173.015-.173.014-.175.013-.175.012-.177.01-.178.01-.179.009-.179.007-.181.006-.182.006-.182.004-.184.003-.184.001-.185.001-.185-.001-.184-.001-.184-.003-.182-.004-.182-.006-.181-.006-.179-.007-.179-.009-.178-.01-.176-.01-.176-.012-.175-.013-.173-.014-.172-.015-.171-.016-.17-.017-.169-.018-.167-.019-.166-.02-.165-.021-.163-.023-.162-.023-.161-.024-.159-.024-.157-.026-.156-.027-.155-.028-.153-.028-.151-.03-.15-.03-.148-.032-.146-.032-.145-.033-.143-.034-.141-.034-.14-.036-.137-.036-.136-.037-.134-.038-.132-.039-.13-.039-.128-.041-.126-.041-.124-.041-.122-.043-.12-.043-.117-.044-.116-.044-.113-.046-.112-.046-.109-.046-.106-.048-.105-.048-.102-.048-.1-.05-.097-.049-.095-.051-.093-.051-.09-.052-.087-.052-.085-.053-.083-.053-.08-.054-.077-.054v4.153zm8.74-8.179l-.257.004-.254.005-.25.008-.247.011-.244.012-.241.014-.237.016-.233.018-.231.021-.226.022-.224.023-.22.026-.216.027-.212.028-.21.031-.205.032-.202.033-.198.034-.194.036-.191.038-.187.038-.183.04-.179.041-.175.042-.172.043-.168.043-.163.045-.16.046-.155.046-.152.048-.148.048-.143.048-.139.049-.136.05-.131.05-.126.051-.123.051-.118.051-.114.052-.11.052-.106.052-.101.052-.096.052-.092.052-.088.052-.083.052-.079.052-.074.051-.07.052-.065.051-.06.05-.056.05-.051.05-.023.025-.023.024-.021.024-.02.025-.019.024-.018.024-.017.023-.015.024-.014.023-.013.023-.012.023-.01.023-.01.022-.008.022-.006.023-.006.021-.004.022-.004.021-.001.021-.001.021.001.021.001.021.004.021.004.022.006.021.006.023.008.022.01.022.01.023.012.023.013.023.014.023.015.024.017.023.018.024.019.024.02.025.021.024.023.024.023.025.051.05.056.05.06.05.065.051.07.052.074.051.079.052.083.052.088.052.092.052.096.052.101.052.106.052.11.052.114.052.118.051.123.051.126.051.131.05.136.05.139.049.143.048.148.048.152.048.155.046.16.046.163.045.168.043.172.043.175.042.179.041.183.04.187.038.191.038.194.036.198.034.202.033.205.032.21.031.212.028.216.027.22.026.224.023.226.022.231.021.233.018.237.016.241.014.244.012.247.011.25.008.254.005.257.004.26.001.26-.001.257-.004.254-.005.25-.008.247-.011.244-.012.241-.014.237-.016.233-.018.231-.021.226-.022.224-.023.22-.026.216-.027.212-.028.21-.031.205-.032.202-.033.198-.034.194-.036.191-.038.187-.038.183-.04.179-.041.175-.042.172-.043.168-.043.163-.045.16-.046.155-.046.152-.048.148-.048.143-.048.139-.049.136-.05.131-.05.126-.051.123-.051.118-.051.114-.052.11-.052.106-.052.101-.052.096-.052.092-.052.088-.052.083-.052.079-.052.074-.051.07-.052.065-.051.06-.05.056-.05.051-.05.023-.025.023-.024.021-.024.02-.025.019-.024.018-.024.017-.023.015-.024.014-.023.013-.023.012-.023.01-.023.01-.022.008-.022.006-.023.006-.021.004-.022.004-.021.001-.021.001-.021-.001-.021-.001-.021-.004-.021-.004-.022-.006-.021-.006-.023-.008-.022-.01-.022-.01-.023-.012-.023-.013-.023-.014-.023-.015-.024-.017-.023-.018-.024-.019-.024-.02-.025-.021-.024-.023-.024-.023-.025-.051-.05-.056-.05-.06-.05-.065-.051-.07-.052-.074-.051-.079-.052-.083-.052-.088-.052-.092-.052-.096-.052-.101-.052-.106-.052-.11-.052-.114-.052-.118-.051-.123-.051-.126-.051-.131-.05-.136-.05-.139-.049-.143-.048-.148-.048-.152-.048-.155-.046-.16-.046-.163-.045-.168-.043-.172-.043-.175-.042-.179-.041-.183-.04-.187-.038-.191-.038-.194-.036-.198-.034-.202-.033-.205-.032-.21-.031-.212-.028-.216-.027-.22-.026-.224-.023-.226-.022-.231-.021-.233-.018-.237-.016-.241-.014-.244-.012-.247-.011-.25-.008-.254-.005-.257-.004-.26-.001-.26.001z" transform="scale(.5)"></path></symbol></defs><defs><symbol height="24" id="clock" width="24"><path d="M12 2c5.514 0 10 4.486 10 10s-4.486 10-10 10-10-4.486-10-10 4.486-10 10-10zm0-2c-6.627 0-12 5.373-12 12s5.373 12 12 12 12-5.373 12-12-5.373-12-12-12zm5.848 12.459c.202.038.202.333.001.372-1.907.361-6.045 1.111-6.547 1.111-.719 0-1.301-.582-1.301-1.301 0-.512.77-5.447 1.125-7.445.034-.192.312-.181.343.014l.985 6.238 5.394 1.011z" transform="scale(.5)"></path></symbol></defs><defs><marker id="arrowhead" markerheight="12" markerunits="userSpaceOnUse" markerwidth="12" orient="auto-start-reverse" refx="7.9" refy="5"><path d="M -1 0 L 10 5 L 0 10 z"></path></marker></defs><defs><marker id="crosshead" markerheight="8" markerwidth="15" orient="auto" refx="4" refy="4.5"><path d="M 1,2 L 6,7 M 6,2 L 1,7" fill="none" stroke="#000000" stroke-width="1pt" style="stroke-dasharray: 0, 0;"></path></marker></defs><defs><marker id="filled-head" markerheight="28" markerwidth="20" orient="auto" refx="15.5" refy="7"><path d="M 18,7 L9,13 L14,7 L9,1 Z"></path></marker></defs><defs><marker id="sequencenumber" markerheight="40" markerwidth="60" orient="auto" refx="15" refy="15"><circle cx="15" cy="15" r="6"></circle></marker></defs><g><rect class="note" fill="#EDF2AE" height="38" stroke="#666" width="1389" x="50" y="75"></rect><text alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="745" y="80"><tspan x="745">Liquid Staking Flow</tspan></text></g><g><rect class="note" fill="#EDF2AE" height="38" stroke="#666" width="1181" x="258" y="651"></rect><text alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="849" y="656"><tspan x="849">Epoch-Triggered Delegation</tspan></text></g><g><rect class="note" fill="#EDF2AE" height="38" stroke="#666" width="966" x="258" y="989"></rect><text alignment-baseline="middle" class="noteText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="741" y="994"><tspan x="741">Host Zone Cleanup</tspan></text></g><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="178" y="128">LiquidStake(ATOM)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="76" x2="279" y1="165" y2="165"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="284" y="180">GetHostZone(chainId)</text><path class="messageLine0" d="M 284,217 C 344,207 344,247 284,237" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;"></path><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="540" y="262">GetAccount(depositAddress)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="795" y1="299" y2="299"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="440" y="314">SendCoins(user, depositAddress)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="595" y1="351" y2="351"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="284" y="366">Calculate stToken amount</text><path class="messageLine0" d="M 284,403 C 344,393 344,433 284,423" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;"></path><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="440" y="448">MintCoins(stATOM)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="595" y1="485" y2="485"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="440" y="500">SendCoins(module, user, stATOM)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="595" y1="537" y2="537"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="640" y="552">CreateDepositRecord(amount)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="995" y1="589" y2="589"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="181" y="604">Return stATOM</text><line class="messageLine1" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="stroke-dasharray: 3, 3; fill: none;" x1="282" x2="79" y1="641" y2="641"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="640" y="704">GetDepositRecords(hostZone)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="995" y1="741" y2="741"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="284" y="756">GetTargetValAmtsForHostZone()</text><path class="messageLine0" d="M 284,793 C 344,783 344,823 284,813" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;"></path><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="847" y="838">SendTx(MsgDelegate)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="1410" y1="875" y2="875"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="850" y="890">Packet sent</text><line class="messageLine1" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="stroke-dasharray: 3, 3; fill: none;" x1="1413" x2="287" y1="927" y2="927"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="640" y="942">UpdateDepositRecord(status=DELEGATION_IN_PROGRESS)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="995" y1="979" y2="979"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="440" y="1042">GetBalance(stTokenDenom)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="595" y1="1079" y2="1079"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="440" y="1094">BurnCoins(stTokens)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="595" y1="1131" y2="1131"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="640" y="1146">SetTotalEscrowForDenom(0)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="995" y1="1183" y2="1183"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="540" y="1198">RemoveAccount(depositAddress)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="795" y1="1235" y2="1235"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="640" y="1250">RemoveDepositRecord(chainId)</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="995" y1="1287" y2="1287"></line><text alignment-baseline="middle" class="messageText" dominant-baseline="middle" dy="1em" style="font-size: 16px; font-weight: 400;" text-anchor="middle" x="740" y="1302">RemoveWhitelistedAddressPair()</text><line class="messageLine0" marker-end="url(#arrowhead)" stroke="none" stroke-width="2" style="fill: none;" x1="284" x2="1195" y1="1339" y2="1339"></line></svg>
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
