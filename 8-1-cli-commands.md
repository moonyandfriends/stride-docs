# CLI Commands

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/errors.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This document provides a comprehensive reference for all Command Line Interface (CLI) commands available in the `stakeibc` module. These commands enable users to interact with Stride's liquid staking functionality, administrators to manage host zones and validators, and operators to maintain system health.

For information about the underlying message types and transaction processing, see [Transaction Processing](/4-5-transaction-processing). For details on the liquid staking flow, see [Liquid Staking Flow](/5-1-liquid-staking-flow).

## Command Organization

All `stakeibc` commands are invoked through the `strided tx stakeibc` subcommand. The commands are registered in the `GetTxCmd()` function, which serves as the central registry for all transaction commands in the module.

<div class="deepwiki-diagram">
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-kzfo5f7h9mj" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-0.1445901124698139 0 3268.5704302249396 406" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-kzfo5f7h9mj{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-kzfo5f7h9mj .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-kzfo5f7h9mj .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-kzfo5f7h9mj .error-icon{fill:#dddddd;}#mermaid-kzfo5f7h9mj .error-text{fill:#222222;stroke:#222222;}#mermaid-kzfo5f7h9mj .edge-thickness-normal{stroke-width:1px;}#mermaid-kzfo5f7h9mj .edge-thickness-thick{stroke-width:3.5px;}#mermaid-kzfo5f7h9mj .edge-pattern-solid{stroke-dasharray:0;}#mermaid-kzfo5f7h9mj .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-kzfo5f7h9mj .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-kzfo5f7h9mj .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-kzfo5f7h9mj .marker{fill:#999;stroke:#999;}#mermaid-kzfo5f7h9mj .marker.cross{stroke:#999;}#mermaid-kzfo5f7h9mj svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-kzfo5f7h9mj p{margin:0;}#mermaid-kzfo5f7h9mj .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-kzfo5f7h9mj .cluster-label text{fill:#444;}#mermaid-kzfo5f7h9mj .cluster-label span{color:#444;}#mermaid-kzfo5f7h9mj .cluster-label span p{background-color:transparent;}#mermaid-kzfo5f7h9mj .label text,#mermaid-kzfo5f7h9mj span{fill:#333;color:#333;}#mermaid-kzfo5f7h9mj .node rect,#mermaid-kzfo5f7h9mj .node circle,#mermaid-kzfo5f7h9mj .node ellipse,#mermaid-kzfo5f7h9mj .node polygon,#mermaid-kzfo5f7h9mj .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-kzfo5f7h9mj .rough-node .label text,#mermaid-kzfo5f7h9mj .node .label text,#mermaid-kzfo5f7h9mj .image-shape .label,#mermaid-kzfo5f7h9mj .icon-shape .label{text-anchor:middle;}#mermaid-kzfo5f7h9mj .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-kzfo5f7h9mj .rough-node .label,#mermaid-kzfo5f7h9mj .node .label,#mermaid-kzfo5f7h9mj .image-shape .label,#mermaid-kzfo5f7h9mj .icon-shape .label{text-align:center;}#mermaid-kzfo5f7h9mj .node.clickable{cursor:pointer;}#mermaid-kzfo5f7h9mj .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-kzfo5f7h9mj .arrowheadPath{fill:#0b0b0b;}#mermaid-kzfo5f7h9mj .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-kzfo5f7h9mj .flowchart-link{stroke:#999;fill:none;}#mermaid-kzfo5f7h9mj .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-kzfo5f7h9mj .edgeLabel p{background-color:#ffffff;}#mermaid-kzfo5f7h9mj .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-kzfo5f7h9mj .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-kzfo5f7h9mj .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-kzfo5f7h9mj .cluster text{fill:#444;}#mermaid-kzfo5f7h9mj .cluster span{color:#444;}#mermaid-kzfo5f7h9mj div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-kzfo5f7h9mj .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-kzfo5f7h9mj rect.text{fill:none;stroke-width:0;}#mermaid-kzfo5f7h9mj .icon-shape,#mermaid-kzfo5f7h9mj .image-shape{background-color:#ffffff;text-align:center;}#mermaid-kzfo5f7h9mj .icon-shape p,#mermaid-kzfo5f7h9mj .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-kzfo5f7h9mj .icon-shape rect,#mermaid-kzfo5f7h9mj .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-kzfo5f7h9mj .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-kzfo5f7h9mj .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-kzfo5f7h9mj :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-kzfo5f7h9mj_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1584.629,62L1584.629,66.167C1584.629,70.333,1584.629,78.667,1584.629,86.333C1584.629,94,1584.629,101,1584.629,104.5L1584.629,108" data-edge="true" data-et="edge" data-id="L_CLI_GetTxCmd_0" data-points="W3sieCI6MTU4NC42Mjg5MDYyNSwieSI6NjJ9LHsieCI6MTU4NC42Mjg5MDYyNSwieSI6ODd9LHsieCI6MTU4NC42Mjg5MDYyNSwieSI6MTEyfV0=" id="L_CLI_GetTxCmd_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1510.582,155.248L1337.01,165.207C1163.438,175.166,816.293,195.083,642.721,208.541C469.148,222,469.148,229,469.148,232.5L469.148,236" data-edge="true" data-et="edge" data-id="L_GetTxCmd_UserCmds_0" data-points="W3sieCI6MTUxMC41ODIwMzEyNSwieSI6MTU1LjI0ODM5MzUyNDM3MTE1fSx7IngiOjQ2OS4xNDg0Mzc1LCJ5IjoyMTV9LHsieCI6NDY5LjE0ODQzNzUsInkiOjI0MH1d" id="L_GetTxCmd_UserCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1584.629,190L1584.629,194.167C1584.629,198.333,1584.629,206.667,1584.629,214.333C1584.629,222,1584.629,229,1584.629,232.5L1584.629,236" data-edge="true" data-et="edge" data-id="L_GetTxCmd_AdminCmds_0" data-points="W3sieCI6MTU4NC42Mjg5MDYyNSwieSI6MTkwfSx7IngiOjE1ODQuNjI4OTA2MjUsInkiOjIxNX0seyJ4IjoxNTg0LjYyODkwNjI1LCJ5IjoyNDB9XQ==" id="L_GetTxCmd_AdminCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1658.676,155.076L1840.097,165.064C2021.518,175.051,2384.361,195.025,2565.782,208.513C2747.203,222,2747.203,229,2747.203,232.5L2747.203,236" data-edge="true" data-et="edge" data-id="L_GetTxCmd_OpCmds_0" data-points="W3sieCI6MTY1OC42NzU3ODEyNSwieSI6MTU1LjA3NjI5ODg5MjIwNzgzfSx7IngiOjI3NDcuMjAzMTI1LCJ5IjoyMTV9LHsieCI6Mjc0Ny4yMDMxMjUsInkiOjI0MH1d" id="L_GetTxCmd_OpCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M378.664,279.661L331.805,286.217C284.945,292.774,191.227,305.887,144.367,315.943C97.508,326,97.508,333,97.508,336.5L97.508,340" data-edge="true" data-et="edge" data-id="L_UserCmds_LiquidStake_0" data-points="W3sieCI6Mzc4LjY2NDA2MjUsInkiOjI3OS42NjA1ODQ0MDE5MzR9LHsieCI6OTcuNTA3ODEyNSwieSI6MzE5fSx7IngiOjk3LjUwNzgxMjUsInkiOjM0NH1d" id="L_UserCmds_LiquidStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M403.486,294L393.353,298.167C383.22,302.333,362.954,310.667,352.821,318.333C342.688,326,342.688,333,342.688,336.5L342.688,340" data-edge="true" data-et="edge" data-id="L_UserCmds_LSMLiquidStake_0" data-points="W3sieCI6NDAzLjQ4NjAyNzY0NDIzMDgsInkiOjI5NH0seyJ4IjozNDIuNjg3NSwieSI6MzE5fSx7IngiOjM0Mi42ODc1LCJ5IjozNDR9XQ==" id="L_UserCmds_LSMLiquidStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M534.811,294L544.944,298.167C555.077,302.333,575.343,310.667,585.476,318.333C595.609,326,595.609,333,595.609,336.5L595.609,340" data-edge="true" data-et="edge" data-id="L_UserCmds_RedeemStake_0" data-points="W3sieCI6NTM0LjgxMDg0NzM1NTc2OTMsInkiOjI5NH0seyJ4Ijo1OTUuNjA5Mzc1LCJ5IjozMTl9LHsieCI6NTk1LjYwOTM3NSwieSI6MzQ0fV0=" id="L_UserCmds_RedeemStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M559.633,278.386L613.427,285.155C667.221,291.924,774.81,305.462,828.604,315.731C882.398,326,882.398,333,882.398,336.5L882.398,340" data-edge="true" data-et="edge" data-id="L_UserCmds_Claim_0" data-points="W3sieCI6NTU5LjYzMjgxMjUsInkiOjI3OC4zODU4MTM2NzIxMTEzNH0seyJ4Ijo4ODIuMzk4NDM3NSwieSI6MzE5fSx7IngiOjg4Mi4zOTg0Mzc1LCJ5IjozNDR9XQ==" id="L_UserCmds_Claim_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1488.332,279.517L1437.706,286.098C1387.081,292.678,1285.829,305.839,1235.204,315.92C1184.578,326,1184.578,333,1184.578,336.5L1184.578,340" data-edge="true" data-et="edge" data-id="L_AdminCmds_Register_0" data-points="W3sieCI6MTQ4OC4zMzIwMzEyNSwieSI6Mjc5LjUxNzAwNDY3NzE0MDZ9LHsieCI6MTE4NC41NzgxMjUsInkiOjMxOX0seyJ4IjoxMTg0LjU3ODEyNSwieSI6MzQ0fV0=" id="L_AdminCmds_Register_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1512.016,294L1500.81,298.167C1489.604,302.333,1467.193,310.667,1455.987,318.333C1444.781,326,1444.781,333,1444.781,336.5L1444.781,340" data-edge="true" data-et="edge" data-id="L_AdminCmds_AddVals_0" data-points="W3sieCI6MTUxMi4wMTU3MDAxMjAxOTI0LCJ5IjoyOTR9LHsieCI6MTQ0NC43ODEyNSwieSI6MzE5fSx7IngiOjE0NDQuNzgxMjUsInkiOjM0NH1d" id="L_AdminCmds_AddVals_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1657.242,294L1668.448,298.167C1679.654,302.333,1702.065,310.667,1713.271,318.333C1724.477,326,1724.477,333,1724.477,336.5L1724.477,340" data-edge="true" data-et="edge" data-id="L_AdminCmds_ChangeWeight_0" data-points="W3sieCI6MTY1Ny4yNDIxMTIzNzk4MDc2LCJ5IjoyOTR9LHsieCI6MTcyNC40NzY1NjI1LCJ5IjozMTl9LHsieCI6MTcyNC40NzY1NjI1LCJ5IjozNDR9XQ==" id="L_AdminCmds_ChangeWeight_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M1680.926,278.806L1735.566,285.505C1790.206,292.204,1899.486,305.602,1954.126,315.801C2008.766,326,2008.766,333,2008.766,336.5L2008.766,340" data-edge="true" data-et="edge" data-id="L_AdminCmds_DeleteVal_0" data-points="W3sieCI6MTY4MC45MjU3ODEyNSwieSI6Mjc4LjgwNjE4NzIwMDEwMzF9LHsieCI6MjAwOC43NjU2MjUsInkiOjMxOX0seyJ4IjoyMDA4Ljc2NTYyNSwieSI6MzQ0fV0=" id="L_AdminCmds_DeleteVal_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2631.719,279.89L2573.32,286.408C2514.922,292.927,2398.125,305.963,2339.727,315.982C2281.328,326,2281.328,333,2281.328,336.5L2281.328,340" data-edge="true" data-et="edge" data-id="L_OpCmds_Rebalance_0" data-points="W3sieCI6MjYzMS43MTg3NSwieSI6Mjc5Ljg5MDEyNjEwNjc4ODMzfSx7IngiOjIyODEuMzI4MTI1LCJ5IjozMTl9LHsieCI6MjI4MS4zMjgxMjUsInkiOjM0NH1d" id="L_OpCmds_Rebalance_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2666.877,294L2654.48,298.167C2642.084,302.333,2617.292,310.667,2604.896,318.333C2592.5,326,2592.5,333,2592.5,336.5L2592.5,340" data-edge="true" data-et="edge" data-id="L_OpCmds_Restore_0" data-points="W3sieCI6MjY2Ni44NzY1MDI0MDM4NDYsInkiOjI5NH0seyJ4IjoyNTkyLjUsInkiOjMxOX0seyJ4IjoyNTkyLjUsInkiOjM0NH1d" id="L_OpCmds_Restore_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2827.53,294L2839.926,298.167C2852.322,302.333,2877.114,310.667,2889.51,318.333C2901.906,326,2901.906,333,2901.906,336.5L2901.906,340" data-edge="true" data-et="edge" data-id="L_OpCmds_Calibrate_0" data-points="W3sieCI6MjgyNy41Mjk3NDc1OTYxNTQsInkiOjI5NH0seyJ4IjoyOTAxLjkwNjI1LCJ5IjozMTl9LHsieCI6MjkwMS45MDYyNSwieSI6MzQ0fV0=" id="L_OpCmds_Calibrate_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M2862.688,281.359L2913.142,287.633C2963.596,293.906,3064.505,306.453,3114.96,316.227C3165.414,326,3165.414,333,3165.414,336.5L3165.414,340" data-edge="true" data-et="edge" data-id="L_OpCmds_Clear_0" data-points="W3sieCI6Mjg2Mi42ODc1LCJ5IjoyODEuMzU5MjMxMDk5NzM2Nn0seyJ4IjozMTY1LjQxNDA2MjUsInkiOjMxOX0seyJ4IjozMTY1LjQxNDA2MjUsInkiOjM0NH1d" id="L_OpCmds_Clear_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" style=";"></path></g><g class="edgeLabels"><g class="edgeLabel"><g class="label" data-id="L_CLI_GetTxCmd_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_GetTxCmd_UserCmds_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_GetTxCmd_AdminCmds_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_GetTxCmd_OpCmds_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_UserCmds_LiquidStake_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_UserCmds_LSMLiquidStake_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_UserCmds_RedeemStake_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_UserCmds_Claim_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AdminCmds_Register_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AdminCmds_AddVals_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AdminCmds_ChangeWeight_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AdminCmds_DeleteVal_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_OpCmds_Rebalance_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_OpCmds_Restore_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_OpCmds_Calibrate_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_OpCmds_Clear_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g></g><g class="nodes"><g class="node default" id="flowchart-CLI-0" transform="translate(1584.62890625, 35)"><rect class="basic label-container" height="54" style="" width="193.328125" x="-96.6640625" y="-27"></rect><g class="label" style="" transform="translate(-66.6640625, -12)"><rect></rect><foreignobject height="24" width="133.328125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>strided tx stakeibc</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-GetTxCmd-1" transform="translate(1584.62890625, 151)"><rect class="basic label-container" height="78" style="" width="148.09375" x="-74.046875" y="-39"></rect><g class="label" style="" transform="translate(-44.046875, -24)"><rect></rect><foreignobject height="48" width="88.09375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>GetTxCmd()<br/>tx.go:32-62</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-UserCmds-2" transform="translate(469.1484375, 267)"><rect class="basic label-container" height="54" style="" width="180.96875" x="-90.484375" y="-27"></rect><g class="label" style="" transform="translate(-60.484375, -12)"><rect></rect><foreignobject height="24" width="120.96875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>User Commands</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AdminCmds-3" transform="translate(1584.62890625, 267)"><rect class="basic label-container" height="54" style="" width="192.59375" x="-96.296875" y="-27"></rect><g class="label" style="" transform="translate(-66.296875, -12)"><rect></rect><foreignobject height="24" width="132.59375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Admin Commands</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OpCmds-4" transform="translate(2747.203125, 267)"><rect class="basic label-container" height="54" style="" width="230.96875" x="-115.484375" y="-27"></rect><g class="label" style="" transform="translate(-85.484375, -12)"><rect></rect><foreignobject height="24" width="170.96875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Operational Commands</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-LiquidStake-5" transform="translate(97.5078125, 371)"><rect class="basic label-container" height="54" style="" width="179.015625" x="-89.5078125" y="-27"></rect><g class="label" style="" transform="translate(-59.5078125, -12)"><rect></rect><foreignobject height="24" width="119.015625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdLiquidStake</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-LSMLiquidStake-6" transform="translate(342.6875, 371)"><rect class="basic label-container" height="54" style="" width="211.34375" x="-105.671875" y="-27"></rect><g class="label" style="" transform="translate(-75.671875, -12)"><rect></rect><foreignobject height="24" width="151.34375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdLSMLiquidStake</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-RedeemStake-7" transform="translate(595.609375, 371)"><rect class="basic label-container" height="54" style="" width="194.5" x="-97.25" y="-27"></rect><g class="label" style="" transform="translate(-67.25, -12)"><rect></rect><foreignobject height="24" width="134.5"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRedeemStake</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Claim-8" transform="translate(882.3984375, 371)"><rect class="basic label-container" height="54" style="" width="279.078125" x="-139.5390625" y="-27"></rect><g class="label" style="" transform="translate(-109.5390625, -12)"><rect></rect><foreignobject height="24" width="219.078125"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdClaimUndelegatedTokens</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Register-9" transform="translate(1184.578125, 371)"><rect class="basic label-container" height="54" style="" width="225.28125" x="-112.640625" y="-27"></rect><g class="label" style="" transform="translate(-82.640625, -12)"><rect></rect><foreignobject height="24" width="165.28125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRegisterHostZone</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AddVals-10" transform="translate(1444.78125, 371)"><rect class="basic label-container" height="54" style="" width="195.125" x="-97.5625" y="-27"></rect><g class="label" style="" transform="translate(-67.5625, -12)"><rect></rect><foreignobject height="24" width="135.125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdAddValidators</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ChangeWeight-11" transform="translate(1724.4765625, 371)"><rect class="basic label-container" height="54" style="" width="264.265625" x="-132.1328125" y="-27"></rect><g class="label" style="" transform="translate(-102.1328125, -12)"><rect></rect><foreignobject height="24" width="204.265625"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdChangeValidatorWeight</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-DeleteVal-12" transform="translate(2008.765625, 371)"><rect class="basic label-container" height="54" style="" width="204.3125" x="-102.15625" y="-27"></rect><g class="label" style="" transform="translate(-72.15625, -12)"><rect></rect><foreignobject height="24" width="144.3125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdDeleteValidator</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Rebalance-13" transform="translate(2281.328125, 371)"><rect class="basic label-container" height="54" style="" width="240.8125" x="-120.40625" y="-27"></rect><g class="label" style="" transform="translate(-90.40625, -12)"><rect></rect><foreignobject height="24" width="180.8125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRebalanceValidators</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Restore-14" transform="translate(2592.5, 371)"><rect class="basic label-container" height="54" style="" width="281.53125" x="-140.765625" y="-27"></rect><g class="label" style="" transform="translate(-110.765625, -12)"><rect></rect><foreignobject height="24" width="221.53125"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRestoreInterchainAccount</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Calibrate-15" transform="translate(2901.90625, 371)"><rect class="basic label-container" height="54" style="" width="237.28125" x="-118.640625" y="-27"></rect><g class="label" style="" transform="translate(-88.640625, -12)"><rect></rect><foreignobject height="24" width="177.28125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdCalibrateDelegation</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Clear-16" transform="translate(3165.4140625, 371)"><rect class="basic label-container" height="54" style="" width="189.734375" x="-94.8671875" y="-27"></rect><g class="label" style="" transform="translate(-64.8671875, -12)"><rect></rect><foreignobject height="24" width="129.734375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdClearBalance</p></span></div></foreignobject></g></g></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

### Message Flow Architecture

CLI commands generate message types that are processed by the message server:

<div class="deepwiki-diagram">
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-pnfabfw0jmm" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-0.002332361516096171 0 1064.0046647230322 198" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-pnfabfw0jmm{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-pnfabfw0jmm .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-pnfabfw0jmm .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-pnfabfw0jmm .error-icon{fill:#dddddd;}#mermaid-pnfabfw0jmm .error-text{fill:#222222;stroke:#222222;}#mermaid-pnfabfw0jmm .edge-thickness-normal{stroke-width:1px;}#mermaid-pnfabfw0jmm .edge-thickness-thick{stroke-width:3.5px;}#mermaid-pnfabfw0jmm .edge-pattern-solid{stroke-dasharray:0;}#mermaid-pnfabfw0jmm .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-pnfabfw0jmm .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-pnfabfw0jmm .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-pnfabfw0jmm .marker{fill:#999;stroke:#999;}#mermaid-pnfabfw0jmm .marker.cross{stroke:#999;}#mermaid-pnfabfw0jmm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-pnfabfw0jmm p{margin:0;}#mermaid-pnfabfw0jmm .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-pnfabfw0jmm .cluster-label text{fill:#444;}#mermaid-pnfabfw0jmm .cluster-label span{color:#444;}#mermaid-pnfabfw0jmm .cluster-label span p{background-color:transparent;}#mermaid-pnfabfw0jmm .label text,#mermaid-pnfabfw0jmm span{fill:#333;color:#333;}#mermaid-pnfabfw0jmm .node rect,#mermaid-pnfabfw0jmm .node circle,#mermaid-pnfabfw0jmm .node ellipse,#mermaid-pnfabfw0jmm .node polygon,#mermaid-pnfabfw0jmm .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-pnfabfw0jmm .rough-node .label text,#mermaid-pnfabfw0jmm .node .label text,#mermaid-pnfabfw0jmm .image-shape .label,#mermaid-pnfabfw0jmm .icon-shape .label{text-anchor:middle;}#mermaid-pnfabfw0jmm .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-pnfabfw0jmm .rough-node .label,#mermaid-pnfabfw0jmm .node .label,#mermaid-pnfabfw0jmm .image-shape .label,#mermaid-pnfabfw0jmm .icon-shape .label{text-align:center;}#mermaid-pnfabfw0jmm .node.clickable{cursor:pointer;}#mermaid-pnfabfw0jmm .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-pnfabfw0jmm .arrowheadPath{fill:#0b0b0b;}#mermaid-pnfabfw0jmm .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-pnfabfw0jmm .flowchart-link{stroke:#999;fill:none;}#mermaid-pnfabfw0jmm .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-pnfabfw0jmm .edgeLabel p{background-color:#ffffff;}#mermaid-pnfabfw0jmm .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-pnfabfw0jmm .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-pnfabfw0jmm .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-pnfabfw0jmm .cluster text{fill:#444;}#mermaid-pnfabfw0jmm .cluster span{color:#444;}#mermaid-pnfabfw0jmm div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-pnfabfw0jmm .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-pnfabfw0jmm rect.text{fill:none;stroke-width:0;}#mermaid-pnfabfw0jmm .icon-shape,#mermaid-pnfabfw0jmm .image-shape{background-color:#ffffff;text-align:center;}#mermaid-pnfabfw0jmm .icon-shape p,#mermaid-pnfabfw0jmm .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-pnfabfw0jmm .icon-shape rect,#mermaid-pnfabfw0jmm .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-pnfabfw0jmm .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-pnfabfw0jmm .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-pnfabfw0jmm :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-pnfabfw0jmm_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M170.625,105L181.441,105C192.258,105,213.891,105,234.857,105C255.823,105,276.122,105,286.272,105L296.422,105" data-edge="true" data-et="edge" data-id="L_CLI_MsgType_0" data-points="W3sieCI6MTcwLjYyNSwieSI6MTA1fSx7IngiOjIzNS41MjM0Mzc1LCJ5IjoxMDV9LHsieCI6MzAwLjQyMTg3NSwieSI6MTA1fV0=" id="L_CLI_MsgType_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M457.953,76.087L471.16,71.24C484.367,66.392,510.781,56.696,536.529,51.848C562.276,47,587.357,47,599.897,47L612.438,47" data-edge="true" data-et="edge" data-id="L_MsgType_MsgServer_0" data-points="W3sieCI6NDU3Ljk1MzEyNSwieSI6NzYuMDg3NDY2MDA3NDE2NTd9LHsieCI6NTM3LjE5NTMxMjUsInkiOjQ3fSx7IngiOjYxNi40Mzc1LCJ5Ijo0N31d" id="L_MsgType_MsgServer_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M796.5,47L805.229,47C813.958,47,831.417,47,848.208,47C865,47,881.125,47,889.188,47L897.25,47" data-edge="true" data-et="edge" data-id="L_MsgServer_Keeper_0" data-points="W3sieCI6Nzk2LjUsInkiOjQ3fSx7IngiOjg0OC44NzUsInkiOjQ3fSx7IngiOjkwMS4yNSwieSI6NDd9XQ==" id="L_MsgServer_Keeper_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" d="M457.953,133.913L471.16,138.76C484.367,143.608,510.781,153.304,537.194,158.152C563.607,163,590.018,163,603.224,163L616.43,163" data-edge="true" data-et="edge" data-id="L_MsgType_Validation_0" data-points="W3sieCI6NDU3Ljk1MzEyNSwieSI6MTMzLjkxMjUzMzk5MjU4MzQzfSx7IngiOjUzNy4xOTUzMTI1LCJ5IjoxNjN9LHsieCI6NjIwLjQyOTY4NzUsInkiOjE2M31d" id="L_MsgType_Validation_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" style=";"></path></g><g class="edgeLabels"><g class="edgeLabel" transform="translate(235.5234375, 105)"><g class="label" data-id="L_CLI_MsgType_0" transform="translate(-39.8984375, -12)"><foreignobject height="24" width="79.796875"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Constructs</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(537.1953125, 47)"><g class="label" data-id="L_MsgType_MsgServer_0" transform="translate(-35.2578125, -12)"><foreignobject height="24" width="70.515625"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Routed to</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(848.875, 47)"><g class="label" data-id="L_MsgServer_Keeper_0" transform="translate(-27.375, -12)"><foreignobject height="24" width="54.75"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Invokes</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(537.1953125, 163)"><g class="label" data-id="L_MsgType_Validation_0" transform="translate(-54.2421875, -12)"><foreignobject height="24" width="108.484375"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>ValidateBasic()</p></span></div></foreignobject></g></g></g><g class="nodes"><g class="node default" id="flowchart-CLI-0" transform="translate(89.3125, 105)"><rect class="basic label-container" height="54" style="" width="162.625" x="-81.3125" y="-27"></rect><g class="label" style="" transform="translate(-51.3125, -12)"><rect></rect><foreignobject height="24" width="102.625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CLI Command</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-MsgType-1" transform="translate(379.1875, 105)"><rect class="basic label-container" height="78" style="" width="157.53125" x="-78.765625" y="-39"></rect><g class="label" style="" transform="translate(-48.765625, -24)"><rect></rect><foreignobject height="48" width="97.53125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>MsgXxx Type<br/>tx.pb.go</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-MsgServer-2" transform="translate(706.46875, 47)"><rect class="basic label-container" height="78" style="" width="180.0625" x="-90.03125" y="-39"></rect><g class="label" style="" transform="translate(-60.03125, -24)"><rect></rect><foreignobject height="48" width="120.0625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>msgServer.Xxx()<br/>msg_server.go</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Keeper-3" transform="translate(978.625, 47)"><rect class="basic label-container" height="54" style="" width="154.75" x="-77.375" y="-27"></rect><g class="label" style="" transform="translate(-47.375, -12)"><rect></rect><foreignobject height="24" width="94.75"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Keeper Logic</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Validation-11" transform="translate(706.46875, 163)"><rect class="basic label-container" height="54" style="" width="172.078125" x="-86.0390625" y="-27"></rect><g class="label" style="" transform="translate(-56.0390625, -12)"><rect></rect><foreignobject height="24" width="112.078125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Input Validation</p></span></div></foreignobject></g></g></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/keeper/msg\_server.go1-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L348)

## End User Commands

These commands are intended for users performing liquid staking operations.

### liquid-stake

Stakes native tokens from a host zone and mints stTokens.

**Syntax:**

```
strided tx stakeibc liquid-stake [amount] [hostDenom] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of native tokens to stake (e.g., "1000000") |
| `hostDenom` | String | Native denomination on the host zone (e.g., "uatom") |

**Behavior:**

1. Converts the amount string to `sdkmath.Int` type
2. Constructs `MsgLiquidStake` with user address, amount, and host denom
3. Validates the message via `ValidateBasic()`
4. Broadcasts transaction to the network

**Example:**

```
strided tx stakeibc liquid-stake 1000000 uatom --from mykey --chain-id stride-1
```

**Message Type:** `MsgLiquidStake` contains `Creator` (user address), `Amount`, and `HostDenom` fields.

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96) [x/stakeibc/types/tx.pb.go157-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L157-L209)

---

### lsm-liquid-stake

Liquid stakes LSM (Liquid Staking Module) tokenized shares.

**Syntax:**

```
strided tx stakeibc lsm-liquid-stake [amount] [lsm-token-denom] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of LSM tokens to liquid stake |
| `lsm-token-denom` | String | IBC denomination of LSM tokenized shares |

**Behavior:**

1. Parses amount as `sdkmath.Int`
2. Creates `MsgLSMLiquidStake` with LSM token IBC denomination
3. Transaction may be asynchronous if validator slash check is required
4. Response includes `TransactionComplete` flag indicating completion status

**Example:**

```
strided tx stakeibc lsm-liquid-stake 5000000 ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2 --from mykey
```

**Response:** Returns `MsgLSMLiquidStakeResponse` with `transaction_complete` boolean indicating whether the transaction completed immediately or requires ICQ callback.

**Sources:** [x/stakeibc/client/cli/tx.go98-130](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L98-L130) [x/stakeibc/keeper/msg\_server.go332-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L332-L348)

---

### redeem-stake

Burns stTokens to initiate redemption of native tokens.

**Syntax:**

```
strided tx stakeibc redeem-stake [amount] [hostZoneID] [receiver] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `amount` | Int | Amount of stTokens to redeem |
| `hostZoneID` | String | Chain ID of the host zone (e.g., "cosmoshub-4") |
| `receiver` | String | Address to receive native tokens after unbonding |

**Behavior:**

1. Burns stTokens from user's account
2. Creates user redemption record
3. Native tokens will be claimable after unbonding period
4. Receiver address must be valid bech32 address

**Example:**

```
strided tx stakeibc redeem-stake 1000000 cosmoshub-4 cosmos1abc... --from mykey
```

**Unbonding Period:** Tokens become claimable after the host zone's unbonding period (typically 21 days on mainnet).

**Sources:** [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [x/stakeibc/types/tx.pb.go448-507](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L448-L507)

---

### claim-undelegated-tokens

Claims native tokens after the unbonding period completes.

**Syntax:**

```
strided tx stakeibc claim-undelegated-tokens [host-zone] [epoch] [receiver] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `epoch` | Uint64 | Epoch number when redemption was initiated |
| `receiver` | String | Receiver address specified during redemption |

**Behavior:**

1. Looks up user redemption record by `{chain_id}.{epoch}.{receiver}` key
2. Verifies unbonding period has completed
3. Transfers native tokens from redemption ICA to receiver via IBC
4. Removes the user redemption record

**Example:**

```
strided tx stakeibc claim-undelegated-tokens cosmoshub-4 42 cosmos1abc... --from mykey
```

**Record Key:** User redemption records use composite key format: `{hostZoneId}.{epochNumber}.{receiver}`.

**Sources:** [x/stakeibc/client/cli/tx.go260-294](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L260-L294) [x/stakeibc/types/tx.pb.go630-697](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L630-L697)

---

## Administrative Commands

These commands require elevated privileges and are used to configure and manage host zones and validators.

### register-host-zone

Registers a new host zone for liquid staking.

**Syntax:**

```
strided tx stakeibc register-host-zone [connection-id] [host-denom] [bech32prefix] \
  [ibc-denom] [channel-id] [unbonding-period] [lsm-enabled] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `connection-id` | String | IBC connection ID to the host zone |
| `host-denom` | String | Native denom on host zone (e.g., "uatom") |
| `bech32prefix` | String | Bech32 prefix for host zone addresses (e.g., "cosmos") |
| `ibc-denom` | String | IBC denom of native token on Stride |
| `channel-id` | String | IBC transfer channel ID |
| `unbonding-period` | Uint64 | Unbonding period in seconds |
| `lsm-enabled` | Bool | Whether LSM liquid staking is enabled |

**Optional Flags:**

| Flag | Type | Description | Default |
| --- | --- | --- | --- |
| `--min-redemption-rate` | Dec | Minimum outer redemption rate bound | "0" |
| `--max-redemption-rate` | Dec | Maximum outer redemption rate bound | "0" |
| `--community-pool-treasury-address` | String | Optional treasury address | "" |
| `--max-messages-per-ica-tx` | Uint64 | Max ICA messages per transaction | 0 |

**Example:**

```
strided tx stakeibc register-host-zone connection-0 uatom cosmos \
  ibc/27394FB092D2ECCD56123C74F36E4C1F926001CEADA9CA97EA622B25F41E5EB2 \
  channel-0 1814400 true \
  --min-redemption-rate 0.9 \
  --max-redemption-rate 1.5 \
  --from admin
```

**Sources:** [x/stakeibc/client/cli/tx.go132-221](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L132-L221) [x/stakeibc/types/tx.pb.go546-559](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go#L546-L559)

---

### add-validators

Adds validators to a host zone's validator set.

**Syntax:**

```
strided tx stakeibc add-validators [host-zone] [validator-list-file] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `validator-list-file` | String | Path to JSON file containing validators |

**JSON File Format:**

```
{
  "validator_weights": [
    {"address": "cosmosvaloper1abc...", "weight": 1},
    {"address": "cosmosvaloper1def...", "weight": 2}
  ]
}
```

**Behavior:**

1. Parses validator list from JSON file
2. Adds each validator to host zone
3. Submits ICQ to query validator sharesToTokens rate
4. Validates total validator weights don't exceed weight cap

**Example:**

```
strided tx stakeibc add-validators cosmoshub-4 validators.json --from admin
```

**Weight Cap:** Validators are subject to a 10% weight cap to prevent excessive concentration. The cap is enforced after all validators in the message are added.

**Sources:** [x/stakeibc/client/cli/tx.go329-372](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L329-L372) [x/stakeibc/keeper/msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L107)

---

### change-validator-weight

Updates the weight of a single validator.

**Syntax:**

```
strided tx stakeibc change-validator-weight [host-zone] [address] [weight] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `address` | String | Validator operator address |
| `weight` | Uint64 | New delegation weight |

**Example:**

```
strided tx stakeibc change-validator-weight cosmoshub-4 cosmosvaloper1abc... 5 --from admin
```

**Sources:** [x/stakeibc/client/cli/tx.go375-415](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L375-L415)

---

### change-validator-weights

Updates weights for multiple validators simultaneously.

**Syntax:**

```
strided tx stakeibc change-validator-weights [host-zone] [validator-weight-file] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `validator-weight-file` | String | Path to JSON file with weight updates |

**JSON File Format:**

```
{
  "validator_weights": [
    {"address": "cosmosvaloper1abc...", "weight": 10},
    {"address": "cosmosvaloper1def...", "weight": 15}
  ]
}
```

**Example:**

```
strided tx stakeibc change-validator-weights cosmoshub-4 weights.json --from admin
```

**Validation:** After updating weights, the system checks that no validator exceeds the weight cap.

**Sources:** [x/stakeibc/client/cli/tx.go427-471](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L427-L471) [x/stakeibc/keeper/msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L120-L152)

---

### delete-validator

Removes a validator from a host zone.

**Syntax:**

```
strided tx stakeibc delete-validator [host-zone] [address] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `address` | String | Validator operator address to remove |

**Behavior:**

1. Verifies validator has zero delegation
2. Removes validator from host zone's validator list
3. Cleans up associated state

**Example:**

```
strided tx stakeibc delete-validator cosmoshub-4 cosmosvaloper1abc... --from admin
```

**Prerequisite:** Validator must have zero delegated tokens before removal.

**Sources:** [x/stakeibc/client/cli/tx.go473-502](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L473-L502) [x/stakeibc/keeper/msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L109-L118)

---

## Operational Commands

These commands are used for system maintenance and operational tasks.

### rebalance-validators

Rebalances delegations across validators to match target weights.

**Syntax:**

```
strided tx stakeibc rebalance-validators [host-zone] [num-to-rebalance] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `host-zone` | String | Chain ID of the host zone |
| `num-to-rebalance` | Uint64 | Number of validators to rebalance |

**Behavior:**

1. Calculates target delegation amounts based on validator weights
2. Identifies validators over/under their target allocations
3. Submits ICA redelegation messages to rebalance
4. Processes specified number of validators per invocation

**Example:**

```
strided tx stakeibc rebalance-validators cosmoshub-4 5 --from operator
```

**Sources:** [x/stakeibc/client/cli/tx.go296-327](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L296-L327) [x/stakeibc/keeper/msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L154-L162)

---

### restore-interchain-account

Restores a closed ICA channel by re-registering the interchain account.

**Syntax:**

```
strided tx stakeibc restore-interchain-account [chain-id] [connection-id] [account-owner] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `connection-id` | String | IBC connection ID |
| `account-owner` | String | Account owner identifier |

**Account Owner Formats:**

- **Host Zone ICA:** `{chainId}.{accountType}`
  - Example: `cosmoshub-4.DELEGATION`
- **Trade Route ICA:** `{chainId}.{rewardDenom}-{hostDenom}.{accountType}`
  - Example: `dydx-mainnet-1.uusdc-udydx.CONVERTER_TRADE`

**Valid Account Types:** `DELEGATION`, `FEE`, `WITHDRAWAL`, `REDEMPTION`, `CONVERTER_UNWIND`, `CONVERTER_TRADE`

**Example:**

```
strided tx stakeibc restore-interchain-account cosmoshub-4 connection-0 \
  cosmoshub-4.DELEGATION --from admin
```

**Sources:** [x/stakeibc/client/cli/tx.go504-548](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L504-L548)

---

### close-delegation-channel

Closes a delegation ICA channel (admin-only operation).

**Syntax:**

```
strided tx stakeibc close-delegation-channel [chain-id] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |

**Example:**

```
strided tx stakeibc close-delegation-channel cosmoshub-4 --from admin
```

**Use Case:** Used when a delegation channel needs to be closed for maintenance or migration.

**Sources:** [x/stakeibc/client/cli/tx.go550-583](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L550-L583)

---

### update-delegation

Manually triggers an update of validator delegation state.

**Syntax:**

```
strided tx stakeibc update-delegation [chainid] [valoper] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `valoper` | String | Validator operator address |

**Behavior:**
Submits an ICQ to update the validator's sharesToTokens exchange rate.

**Example:**

```
strided tx stakeibc update-delegation cosmoshub-4 cosmosvaloper1abc... --from operator
```

**Sources:** [x/stakeibc/client/cli/tx.go585-614](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L585-L614)

---

### calibrate-delegation

Calibrates delegation amounts for a validator based on sharesToTokens rate.

**Syntax:**

```
strided tx stakeibc calibrate-delegation [chainid] [valoper] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `valoper` | String | Validator operator address |

**Behavior:**

1. Queries current sharesToTokens rate
2. Recalculates delegation amount based on shares
3. Updates validator state with calibrated amounts

**Example:**

```
strided tx stakeibc calibrate-delegation cosmoshub-4 cosmosvaloper1abc... --from operator
```

**Use Case:** Corrects delegation tracking when sharesToTokens rate changes significantly.

**Sources:** [x/stakeibc/client/cli/tx.go616-645](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L616-L645)

---

### clear-balance

Transfers accumulated fee tokens from fee ICA to Stride.

**Syntax:**

```
strided tx stakeibc clear-balance [chain-id] [amount] [channel-id] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `amount` | Int | Amount of tokens to transfer |
| `channel-id` | String | IBC transfer channel ID |

**Behavior:**

1. Constructs IBC transfer message from fee ICA
2. Transfers tokens to Stride fee account
3. Uses configurable timeout parameter `KeyFeeTransferTimeoutNanos`

**Example:**

```
strided tx stakeibc clear-balance cosmoshub-4 1000000 channel-0 --from operator
```

**Sources:** [x/stakeibc/client/cli/tx.go647-681](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L647-L681) [x/stakeibc/keeper/msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L164-L209)

---

### set-redemption-rate-bounds

Updates the inner redemption rate bounds for a host zone.

**Syntax:**

```
strided tx stakeibc set-redemption-rate-bounds [chainid] [min-bound] [max-bound] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone |
| `min-bound` | Dec | Minimum inner redemption rate |
| `max-bound` | Dec | Maximum inner redemption rate |

**Behavior:**

1. Validates bounds are within outer bounds (governance-controlled)
2. Updates `MinInnerRedemptionRate` and `MaxInnerRedemptionRate`
3. Host zone is halted if redemption rate exceeds these bounds

**Example:**

```
strided tx stakeibc set-redemption-rate-bounds cosmoshub-4 0.95 1.05 --from admin
```

**Bounds Hierarchy:**

- **Outer bounds:** Set via governance, cannot be exceeded by inner bounds
- **Inner bounds:** Set via this command, trigger halting if violated

**Sources:** [x/stakeibc/client/cli/tx.go683-714](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L683-L714)

---

### resume-host-zone

Resumes a halted host zone.

**Syntax:**

```
strided tx stakeibc resume-host-zone [chainid] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chainid` | String | Chain ID of the host zone to resume |

**Behavior:**
Sets the `Halted` flag to `false`, allowing liquid staking operations to resume.

**Example:**

```
strided tx stakeibc resume-host-zone cosmoshub-4 --from admin
```

**Prerequisite:** The underlying issue that caused the halt (e.g., redemption rate violation) must be resolved first.

**Sources:** [x/stakeibc/client/cli/tx.go716-743](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L716-L743)

---

### set-rebate

Registers or updates a community pool rebate configuration.

**Syntax:**

```
strided tx stakeibc set-rebate [chain-id] [rebate-rate] [liquid-staked-sttoken-amount] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `chain-id` | String | Chain ID of the host zone |
| `rebate-rate` | Dec | Rebate percentage as decimal (e.g., 0.2 for 20%) |
| `liquid-staked-sttoken-amount` | Int | Amount liquid staked (in stTokens) |

**Behavior:**

1. Creates or updates `CommunityPoolRebate` for the host zone
2. If rebate rate is 0.0 or liquid stake amount is 0, deletes the rebate
3. Rebate applies to community pool liquid staking fees

**Example:**

```
# Set 20% rebate for 1,000,000 stATOM liquid staked
strided tx stakeibc set-rebate cosmoshub-4 0.2 1000000000000 --from admin

# Delete rebate
strided tx stakeibc set-rebate cosmoshub-4 0.0 0 --from admin
```

**Sources:** [x/stakeibc/client/cli/tx.go745-788](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L745-L788)

---

### toggle-trade-controller

Grants or revokes trading permissions for trade ICA controllers.

**Syntax:**

```
strided tx stakeibc toggle-trade-controller [trade-chain-id] [grant|revoke] [address] [flags]
```

**Parameters:**

| Parameter | Type | Description |
| --- | --- | --- |
| `trade-chain-id` | String | Chain ID where trading occurs |
| `permission-change` | Enum | Either "grant" or "revoke" |
| `address` | String | Address to grant/revoke permissions |

**Optional Flags:**

| Flag | Type | Description | Default |
| --- | --- | --- | --- |
| `--legacy` | Bool | Use legacy Osmosis gamm swap message | false |

**Behavior:**

1. Submits ICA transaction with authz grant/revoke message
2. Grants allow specified address to execute trades on behalf of trade ICA
3. Legacy flag switches between modern and legacy swap messages

**Example:**

```
# Grant trading permissions
strided tx stakeibc toggle-trade-controller osmosis-1 grant osmo1abc... --from admin

# Revoke permissions
strided tx stakeibc toggle-trade-controller osmosis-1 revoke osmo1abc... --from admin

# Grant with legacy swap support
strided tx stakeibc toggle-trade-controller osmosis-1 grant osmo1abc... --legacy --from admin
```

**Sources:** [x/stakeibc/client/cli/tx.go790-838](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L790-L838)

---

## Command Registration Flow

<div class="deepwiki-diagram">
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-w4lmjht614" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-0.009198835379038428 0 1681.221522670758 862" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-w4lmjht614{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-w4lmjht614 .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-w4lmjht614 .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-w4lmjht614 .error-icon{fill:#dddddd;}#mermaid-w4lmjht614 .error-text{fill:#222222;stroke:#222222;}#mermaid-w4lmjht614 .edge-thickness-normal{stroke-width:1px;}#mermaid-w4lmjht614 .edge-thickness-thick{stroke-width:3.5px;}#mermaid-w4lmjht614 .edge-pattern-solid{stroke-dasharray:0;}#mermaid-w4lmjht614 .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-w4lmjht614 .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-w4lmjht614 .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-w4lmjht614 .marker{fill:#999;stroke:#999;}#mermaid-w4lmjht614 .marker.cross{stroke:#999;}#mermaid-w4lmjht614 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-w4lmjht614 p{margin:0;}#mermaid-w4lmjht614 .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-w4lmjht614 .cluster-label text{fill:#444;}#mermaid-w4lmjht614 .cluster-label span{color:#444;}#mermaid-w4lmjht614 .cluster-label span p{background-color:transparent;}#mermaid-w4lmjht614 .label text,#mermaid-w4lmjht614 span{fill:#333;color:#333;}#mermaid-w4lmjht614 .node rect,#mermaid-w4lmjht614 .node circle,#mermaid-w4lmjht614 .node ellipse,#mermaid-w4lmjht614 .node polygon,#mermaid-w4lmjht614 .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-w4lmjht614 .rough-node .label text,#mermaid-w4lmjht614 .node .label text,#mermaid-w4lmjht614 .image-shape .label,#mermaid-w4lmjht614 .icon-shape .label{text-anchor:middle;}#mermaid-w4lmjht614 .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-w4lmjht614 .rough-node .label,#mermaid-w4lmjht614 .node .label,#mermaid-w4lmjht614 .image-shape .label,#mermaid-w4lmjht614 .icon-shape .label{text-align:center;}#mermaid-w4lmjht614 .node.clickable{cursor:pointer;}#mermaid-w4lmjht614 .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-w4lmjht614 .arrowheadPath{fill:#0b0b0b;}#mermaid-w4lmjht614 .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-w4lmjht614 .flowchart-link{stroke:#999;fill:none;}#mermaid-w4lmjht614 .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-w4lmjht614 .edgeLabel p{background-color:#ffffff;}#mermaid-w4lmjht614 .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-w4lmjht614 .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-w4lmjht614 .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-w4lmjht614 .cluster text{fill:#444;}#mermaid-w4lmjht614 .cluster span{color:#444;}#mermaid-w4lmjht614 div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-w4lmjht614 .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-w4lmjht614 rect.text{fill:none;stroke-width:0;}#mermaid-w4lmjht614 .icon-shape,#mermaid-w4lmjht614 .image-shape{background-color:#ffffff;text-align:center;}#mermaid-w4lmjht614 .icon-shape p,#mermaid-w4lmjht614 .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-w4lmjht614 .icon-shape rect,#mermaid-w4lmjht614 .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-w4lmjht614 .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-w4lmjht614 .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-w4lmjht614 :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-w4lmjht614_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M823.93,86L823.93,92.167C823.93,98.333,823.93,110.667,823.93,122.333C823.93,134,823.93,145,823.93,150.5L823.93,156" data-edge="true" data-et="edge" data-id="L_GetTxCmd_CobraCmd_0" data-points="W3sieCI6ODIzLjkyOTY4NzUsInkiOjg2fSx7IngiOjgyMy45Mjk2ODc1LCJ5IjoxMjN9LHsieCI6ODIzLjkyOTY4NzUsInkiOjE2MH1d" id="L_GetTxCmd_CobraCmd_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M823.93,238L823.93,244.167C823.93,250.333,823.93,262.667,823.93,274.333C823.93,286,823.93,297,823.93,302.5L823.93,308" data-edge="true" data-et="edge" data-id="L_CobraCmd_AddCmd_0" data-points="W3sieCI6ODIzLjkyOTY4NzUsInkiOjIzOH0seyJ4Ijo4MjMuOTI5Njg3NSwieSI6Mjc1fSx7IngiOjgyMy45Mjk2ODc1LCJ5IjozMTJ9XQ==" id="L_CobraCmd_AddCmd_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M718.234,347.174L623.78,354.478C529.326,361.782,340.417,376.391,245.962,387.196C151.508,398,151.508,405,151.508,408.5L151.508,412" data-edge="true" data-et="edge" data-id="L_AddCmd_LiquidStake_0" data-points="W3sieCI6NzE4LjIzNDM3NSwieSI6MzQ3LjE3MzY3MjU5MjA3NjIzfSx7IngiOjE1MS41MDc4MTI1LCJ5IjozOTF9LHsieCI6MTUxLjUwNzgxMjUsInkiOjQxNn1d" id="L_AddCmd_LiquidStake_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M718.234,352.223L666.576,358.686C614.917,365.149,511.599,378.074,459.94,388.037C408.281,398,408.281,405,408.281,408.5L408.281,412" data-edge="true" data-et="edge" data-id="L_AddCmd_LSM_0" data-points="W3sieCI6NzE4LjIzNDM3NSwieSI6MzUyLjIyMzA4ODkyMzU1NjkzfSx7IngiOjQwOC4yODEyNSwieSI6MzkxfSx7IngiOjQwOC4yODEyNSwieSI6NDE2fV0=" id="L_AddCmd_LSM_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M753.448,366L742.571,370.167C731.695,374.333,709.941,382.667,699.064,390.333C688.188,398,688.188,405,688.188,408.5L688.188,412" data-edge="true" data-et="edge" data-id="L_AddCmd_Register_0" data-points="W3sieCI6NzUzLjQ0ODE2NzA2NzMwNzcsInkiOjM2Nn0seyJ4Ijo2ODguMTg3NSwieSI6MzkxfSx7IngiOjY4OC4xODc1LCJ5Ijo0MTZ9XQ==" id="L_AddCmd_Register_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M894.411,366L905.288,370.167C916.165,374.333,937.918,382.667,948.795,390.333C959.672,398,959.672,405,959.672,408.5L959.672,412" data-edge="true" data-et="edge" data-id="L_AddCmd_Redeem_0" data-points="W3sieCI6ODk0LjQxMTIwNzkzMjY5MjMsInkiOjM2Nn0seyJ4Ijo5NTkuNjcxODc1LCJ5IjozOTF9LHsieCI6OTU5LjY3MTg3NSwieSI6NDE2fV0=" id="L_AddCmd_Redeem_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M929.625,351.66L984.363,358.217C1039.102,364.774,1148.578,377.887,1203.316,387.943C1258.055,398,1258.055,405,1258.055,408.5L1258.055,412" data-edge="true" data-et="edge" data-id="L_AddCmd_Claim_0" data-points="W3sieCI6OTI5LjYyNSwieSI6MzUxLjY2MDMwODA5MDk4NzZ9LHsieCI6MTI1OC4wNTQ2ODc1LCJ5IjozOTF9LHsieCI6MTI1OC4wNTQ2ODc1LCJ5Ijo0MTZ9XQ==" id="L_AddCmd_Claim_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M929.625,346.434L1035.237,353.861C1140.849,361.289,1352.073,376.145,1457.685,387.072C1563.297,398,1563.297,405,1563.297,408.5L1563.297,412" data-edge="true" data-et="edge" data-id="L_AddCmd_Others_0" data-points="W3sieCI6OTI5LjYyNSwieSI6MzQ2LjQzMzU5NTAyOTUzMzN9LHsieCI6MTU2My4yOTY4NzUsInkiOjM5MX0seyJ4IjoxNTYzLjI5Njg3NSwieSI6NDE2fV0=" id="L_AddCmd_Others_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M151.508,470L151.508,476.167C151.508,482.333,151.508,494.667,151.508,506.333C151.508,518,151.508,529,151.508,534.5L151.508,540" data-edge="true" data-et="edge" data-id="L_LiquidStake_MsgType_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjQ3MH0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NTA3fSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo1NDR9XQ==" id="L_LiquidStake_MsgType_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M151.508,598L151.508,604.167C151.508,610.333,151.508,622.667,151.508,634.333C151.508,646,151.508,657,151.508,662.5L151.508,668" data-edge="true" data-et="edge" data-id="L_MsgType_ValidateBasic_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjU5OH0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NjM1fSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo2NzJ9XQ==" id="L_MsgType_ValidateBasic_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path><path class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" d="M151.508,726L151.508,732.167C151.508,738.333,151.508,750.667,151.508,762.333C151.508,774,151.508,785,151.508,790.5L151.508,796" data-edge="true" data-et="edge" data-id="L_ValidateBasic_Broadcast_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjcyNn0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NzYzfSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo4MDB9XQ==" id="L_ValidateBasic_Broadcast_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" style=";"></path></g><g class="edgeLabels"><g class="edgeLabel" transform="translate(823.9296875, 123)"><g class="label" data-id="L_GetTxCmd_CobraCmd_0" transform="translate(-28.15625, -12)"><foreignobject height="24" width="56.3125"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Creates</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(823.9296875, 275)"><g class="label" data-id="L_CobraCmd_AddCmd_0" transform="translate(-33.8515625, -12)"><foreignobject height="24" width="67.703125"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Registers</p></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_LiquidStake_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_LSM_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_Register_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_Redeem_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_Claim_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel"><g class="label" data-id="L_AddCmd_Others_0" transform="translate(0, 0)"><foreignobject height="0" width="0"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(151.5078125, 507)"><g class="label" data-id="L_LiquidStake_MsgType_0" transform="translate(-39.8984375, -12)"><foreignobject height="24" width="79.796875"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Constructs</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(151.5078125, 635)"><g class="label" data-id="L_MsgType_ValidateBasic_0" transform="translate(-32.9453125, -12)"><foreignobject height="24" width="65.890625"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Validates</p></span></div></foreignobject></g></g><g class="edgeLabel" transform="translate(151.5078125, 763)"><g class="label" data-id="L_ValidateBasic_Broadcast_0" transform="translate(-40.734375, -12)"><foreignobject height="24" width="81.46875"><div class="labelBkg" style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="edgeLabel"><p>Broadcasts</p></span></div></foreignobject></g></g></g><g class="nodes"><g class="node default" id="flowchart-GetTxCmd-0" transform="translate(823.9296875, 47)"><rect class="basic label-container" height="78" style="" width="148.09375" x="-74.046875" y="-39"></rect><g class="label" style="" transform="translate(-44.046875, -24)"><rect></rect><foreignobject height="48" width="88.09375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>GetTxCmd()<br/>tx.go:32</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-CobraCmd-1" transform="translate(823.9296875, 199)"><rect class="basic label-container" height="78" style="" width="223.453125" x="-111.7265625" y="-39"></rect><g class="label" style="" transform="translate(-81.7265625, -24)"><rect></rect><foreignobject height="48" width="163.453125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>cobra.Command<br/>stakeibc subcommand</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AddCmd-2" transform="translate(823.9296875, 339)"><rect class="basic label-container" height="54" style="" width="211.390625" x="-105.6953125" y="-27"></rect><g class="label" style="" transform="translate(-75.6953125, -12)"><rect></rect><foreignobject height="24" width="151.390625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>cmd.AddCommand()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-LiquidStake-3" transform="translate(151.5078125, 443)"><rect class="basic label-container" height="54" style="" width="190.609375" x="-95.3046875" y="-27"></rect><g class="label" style="" transform="translate(-65.3046875, -12)"><rect></rect><foreignobject height="24" width="130.609375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdLiquidStake()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-LSM-4" transform="translate(408.28125, 443)"><rect class="basic label-container" height="54" style="" width="222.9375" x="-111.46875" y="-27"></rect><g class="label" style="" transform="translate(-81.46875, -12)"><rect></rect><foreignobject height="24" width="162.9375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdLSMLiquidStake()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Register-5" transform="translate(688.1875, 443)"><rect class="basic label-container" height="54" style="" width="236.875" x="-118.4375" y="-27"></rect><g class="label" style="" transform="translate(-88.4375, -12)"><rect></rect><foreignobject height="24" width="176.875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRegisterHostZone()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Redeem-6" transform="translate(959.671875, 443)"><rect class="basic label-container" height="54" style="" width="206.09375" x="-103.046875" y="-27"></rect><g class="label" style="" transform="translate(-73.046875, -12)"><rect></rect><foreignobject height="24" width="146.09375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdRedeemStake()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Claim-7" transform="translate(1258.0546875, 443)"><rect class="basic label-container" height="54" style="" width="290.671875" x="-145.3359375" y="-27"></rect><g class="label" style="" transform="translate(-115.3359375, -12)"><rect></rect><foreignobject height="24" width="230.671875"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>CmdClaimUndelegatedTokens()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Others-8" transform="translate(1563.296875, 443)"><rect class="basic label-container" height="54" style="" width="219.8125" x="-109.90625" y="-27"></rect><g class="label" style="" transform="translate(-79.90625, -12)"><rect></rect><foreignobject height="24" width="159.8125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>... 15 more commands</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-MsgType-9" transform="translate(151.5078125, 571)"><rect class="basic label-container" height="54" style="" width="162.53125" x="-81.265625" y="-27"></rect><g class="label" style="" transform="translate(-51.265625, -12)"><rect></rect><foreignobject height="24" width="102.53125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>types.MsgXxx</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-ValidateBasic-10" transform="translate(151.5078125, 699)"><rect class="basic label-container" height="54" style="" width="202.46875" x="-101.234375" y="-27"></rect><g class="label" style="" transform="translate(-71.234375, -12)"><rect></rect><foreignobject height="24" width="142.46875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>msg.ValidateBasic()</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-Broadcast-11" transform="translate(151.5078125, 827)"><rect class="basic label-container" height="54" style="" width="287.015625" x="-143.5078125" y="-27"></rect><g class="label" style="" transform="translate(-113.5078125, -12)"><rect></rect><foreignobject height="24" width="227.015625"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>tx.GenerateOrBroadcastTxCLI()</p></span></div></foreignobject></g></g></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

---

## Message Type Mapping

The table below maps CLI commands to their corresponding message types and handler functions:

| CLI Command | Message Type | Handler Function | File Reference |
| --- | --- | --- | --- |
| `liquid-stake` | `MsgLiquidStake` | `msgServer.LiquidStake()` | [msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L222-L307) |
| `lsm-liquid-stake` | `MsgLSMLiquidStake` | `msgServer.LSMLiquidStake()` | [msg\_server.go332-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L332-L348) |
| `redeem-stake` | `MsgRedeemStake` | `msgServer.RedeemStake()` | [msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L309-L312) |
| `claim-undelegated-tokens` | `MsgClaimUndelegatedTokens` | `msgServer.ClaimUndelegatedTokens()` | [handler.go42-44](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L42-L44) |
| `register-host-zone` | `MsgRegisterHostZone` | `msgServer.RegisterHostZone()` | [msg\_server.go40-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L40-L43) |
| `add-validators` | `MsgAddValidators` | `msgServer.AddValidators()` | [msg\_server.go87-107](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L87-L107) |
| `change-validator-weight` | `MsgChangeValidatorWeights` | `msgServer.ChangeValidatorWeight()` | [msg\_server.go120-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L120-L152) |
| `delete-validator` | `MsgDeleteValidator` | `msgServer.DeleteValidator()` | [msg\_server.go109-118](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L109-L118) |
| `rebalance-validators` | `MsgRebalanceValidators` | `msgServer.RebalanceValidators()` | [msg\_server.go154-162](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L154-L162) |
| `restore-interchain-account` | `MsgRestoreInterchainAccount` | `msgServer.RestoreInterchainAccount()` | [handler.go57-59](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L57-L59) |
| `close-delegation-channel` | `MsgCloseDelegationChannel` | `msgServer.CloseDelegationChannel()` | [handler.go51-53](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L51-L53) |
| `update-delegation` | `MsgUpdateValidatorSharesExchRate` | `msgServer.UpdateValidatorSharesExchRate()` | [handler.go60-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L60-L62) |
| `calibrate-delegation` | `MsgCalibrateDelegation` | `msgServer.CalibrateDelegation()` | [handler.go63-65](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L63-L65) |
| `clear-balance` | `MsgClearBalance` | `msgServer.ClearBalance()` | [msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/msg_server.go#L164-L209) |
| `set-redemption-rate-bounds` | `MsgUpdateInnerRedemptionRateBounds` | `msgServer.UpdateInnerRedemptionRateBounds()` | [handler.go66-68](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L66-L68) |
| `resume-host-zone` | `MsgResumeHostZone` | `msgServer.ResumeHostZone()` | [handler.go69-71](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L69-L71) |
| `set-rebate` | `MsgSetCommunityPoolRebate` | `msgServer.SetCommunityPoolRebate()` | [handler.go81-83](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L81-L83) |
| `toggle-trade-controller` | `MsgToggleTradeController` | `msgServer.ToggleTradeController()` | [handler.go84-86](https://github.com/moonyandfriends/stride/blob/fec6f9e4/handler.go#L84-L86) |

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/handler.go17-92](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go#L17-L92) [x/stakeibc/keeper/msg\_server.go1-348](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L1-L348)

---

## Command Categories and Access Control

<div class="deepwiki-diagram">
<svg aria-roledescription="flowchart-v2" class="flowchart" id="mermaid-pl8vyfi4aqb" preserveaspectratio="xMidYMid meet" role="graphics-document document" style="max-width: 100%; touch-action: none; user-select: none; cursor: grab; min-height: fit-content; max-height: 100%;" viewbox="-65.46763392857144 0 1238.857142857143 1084" xmlns="http://www.w3.org/2000/svg" xmlns:xlink="http://www.w3.org/1999/xlink"><style>#mermaid-pl8vyfi4aqb{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;}@keyframes edge-animation-frame{from{stroke-dashoffset:0;}}@keyframes dash{to{stroke-dashoffset:0;}}#mermaid-pl8vyfi4aqb .edge-animation-slow{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 50s linear infinite;stroke-linecap:round;}#mermaid-pl8vyfi4aqb .edge-animation-fast{stroke-dasharray:9,5!important;stroke-dashoffset:900;animation:dash 20s linear infinite;stroke-linecap:round;}#mermaid-pl8vyfi4aqb .error-icon{fill:#dddddd;}#mermaid-pl8vyfi4aqb .error-text{fill:#222222;stroke:#222222;}#mermaid-pl8vyfi4aqb .edge-thickness-normal{stroke-width:1px;}#mermaid-pl8vyfi4aqb .edge-thickness-thick{stroke-width:3.5px;}#mermaid-pl8vyfi4aqb .edge-pattern-solid{stroke-dasharray:0;}#mermaid-pl8vyfi4aqb .edge-thickness-invisible{stroke-width:0;fill:none;}#mermaid-pl8vyfi4aqb .edge-pattern-dashed{stroke-dasharray:3;}#mermaid-pl8vyfi4aqb .edge-pattern-dotted{stroke-dasharray:2;}#mermaid-pl8vyfi4aqb .marker{fill:#999;stroke:#999;}#mermaid-pl8vyfi4aqb .marker.cross{stroke:#999;}#mermaid-pl8vyfi4aqb svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;}#mermaid-pl8vyfi4aqb p{margin:0;}#mermaid-pl8vyfi4aqb .label{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;color:#333;}#mermaid-pl8vyfi4aqb .cluster-label text{fill:#444;}#mermaid-pl8vyfi4aqb .cluster-label span{color:#444;}#mermaid-pl8vyfi4aqb .cluster-label span p{background-color:transparent;}#mermaid-pl8vyfi4aqb .label text,#mermaid-pl8vyfi4aqb span{fill:#333;color:#333;}#mermaid-pl8vyfi4aqb .node rect,#mermaid-pl8vyfi4aqb .node circle,#mermaid-pl8vyfi4aqb .node ellipse,#mermaid-pl8vyfi4aqb .node polygon,#mermaid-pl8vyfi4aqb .node path{fill:#ffffff;stroke:#dddddd;stroke-width:1px;}#mermaid-pl8vyfi4aqb .rough-node .label text,#mermaid-pl8vyfi4aqb .node .label text,#mermaid-pl8vyfi4aqb .image-shape .label,#mermaid-pl8vyfi4aqb .icon-shape .label{text-anchor:middle;}#mermaid-pl8vyfi4aqb .node .katex path{fill:#000;stroke:#000;stroke-width:1px;}#mermaid-pl8vyfi4aqb .rough-node .label,#mermaid-pl8vyfi4aqb .node .label,#mermaid-pl8vyfi4aqb .image-shape .label,#mermaid-pl8vyfi4aqb .icon-shape .label{text-align:center;}#mermaid-pl8vyfi4aqb .node.clickable{cursor:pointer;}#mermaid-pl8vyfi4aqb .root .anchor path{fill:#999!important;stroke-width:0;stroke:#999;}#mermaid-pl8vyfi4aqb .arrowheadPath{fill:#0b0b0b;}#mermaid-pl8vyfi4aqb .edgePath .path{stroke:#999;stroke-width:2.0px;}#mermaid-pl8vyfi4aqb .flowchart-link{stroke:#999;fill:none;}#mermaid-pl8vyfi4aqb .edgeLabel{background-color:#ffffff;text-align:center;}#mermaid-pl8vyfi4aqb .edgeLabel p{background-color:#ffffff;}#mermaid-pl8vyfi4aqb .edgeLabel rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-pl8vyfi4aqb .labelBkg{background-color:rgba(255, 255, 255, 0.5);}#mermaid-pl8vyfi4aqb .cluster rect{fill:#f8f8f8;stroke:#dddddd;stroke-width:1px;}#mermaid-pl8vyfi4aqb .cluster text{fill:#444;}#mermaid-pl8vyfi4aqb .cluster span{color:#444;}#mermaid-pl8vyfi4aqb div.mermaidTooltip{position:absolute;text-align:center;max-width:200px;padding:2px;font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:12px;background:#dddddd;border:1px solid hsl(0, 0%, 76.6666666667%);border-radius:2px;pointer-events:none;z-index:100;}#mermaid-pl8vyfi4aqb .flowchartTitleText{text-anchor:middle;font-size:18px;fill:#333;}#mermaid-pl8vyfi4aqb rect.text{fill:none;stroke-width:0;}#mermaid-pl8vyfi4aqb .icon-shape,#mermaid-pl8vyfi4aqb .image-shape{background-color:#ffffff;text-align:center;}#mermaid-pl8vyfi4aqb .icon-shape p,#mermaid-pl8vyfi4aqb .image-shape p{background-color:#ffffff;padding:2px;}#mermaid-pl8vyfi4aqb .icon-shape rect,#mermaid-pl8vyfi4aqb .image-shape rect{opacity:0.5;background-color:#ffffff;fill:#ffffff;}#mermaid-pl8vyfi4aqb .label-icon{display:inline-block;height:1em;overflow:visible;vertical-align:-0.125em;}#mermaid-pl8vyfi4aqb .node .label-icon path{fill:currentColor;stroke:revert;stroke-width:revert;}#mermaid-pl8vyfi4aqb :root{--mermaid-font-family:"trebuchet ms",verdana,arial,sans-serif;}</style><g><marker class="marker flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-pointEnd" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 0 L 10 5 L 0 10 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-pointStart" markerheight="8" markerunits="userSpaceOnUse" markerwidth="8" orient="auto" refx="4.5" refy="5" viewbox="0 0 10 10"><path class="arrowMarkerPath" d="M 0 5 L 10 10 L 10 0 z" style="stroke-width: 1; stroke-dasharray: 1, 0;"></path></marker><marker class="marker flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-circleEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="11" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-circleStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5" viewbox="0 0 10 10"><circle class="arrowMarkerPath" cx="5" cy="5" r="5" style="stroke-width: 1; stroke-dasharray: 1, 0;"></circle></marker><marker class="marker cross flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-crossEnd" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="12" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><marker class="marker cross flowchart-v2" id="mermaid-pl8vyfi4aqb_flowchart-v2-crossStart" markerheight="11" markerunits="userSpaceOnUse" markerwidth="11" orient="auto" refx="-1" refy="5.2" viewbox="0 0 11 11"><path class="arrowMarkerPath" d="M 1,1 l 9,9 M 10,1 l -9,9" style="stroke-width: 2; stroke-dasharray: 1, 0;"></path></marker><g class="root"><g class="clusters"></g><g class="edgePaths"></g><g class="edgeLabels"></g><g class="nodes"><g class="root" transform="translate(0, 140)"><g class="clusters"><g class="cluster" data-look="classic" id="subGraph2"><rect height="788" style="" width="330.5625" x="8" y="8"></rect><g class="cluster-label" transform="translate(87.796875, 8)"><foreignobject height="24" width="170.96875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Operational Commands</p></span></div></foreignobject></g></g></g><g class="edgePaths"></g><g class="edgeLabels"></g><g class="nodes"><g class="node default" id="flowchart-OC1-12" transform="translate(173.28125, 82)"><rect class="basic label-container" height="78" style="" width="208.40625" x="-104.203125" y="-39"></rect><g class="label" style="" transform="translate(-74.203125, -24)"><rect></rect><foreignobject height="48" width="148.40625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>rebalance-validators<br/>Operator/Admin</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OC2-13" transform="translate(173.28125, 210)"><rect class="basic label-container" height="78" style="" width="255.5625" x="-127.78125" y="-39"></rect><g class="label" style="" transform="translate(-97.78125, -24)"><rect></rect><foreignobject height="48" width="195.5625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>restore-interchain-account<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OC3-14" transform="translate(173.28125, 338)"><rect class="basic label-container" height="78" style="" width="245.90625" x="-122.953125" y="-39"></rect><g class="label" style="" transform="translate(-92.953125, -24)"><rect></rect><foreignobject height="48" width="185.90625"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>close-delegation-channel<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OC4-15" transform="translate(173.28125, 466)"><rect class="basic label-container" height="78" style="" width="194.125" x="-97.0625" y="-39"></rect><g class="label" style="" transform="translate(-67.0625, -24)"><rect></rect><foreignobject height="48" width="134.125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>update-delegation<br/>Operator/Admin</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OC5-16" transform="translate(173.28125, 594)"><rect class="basic label-container" height="78" style="" width="205.953125" x="-102.9765625" y="-39"></rect><g class="label" style="" transform="translate(-72.9765625, -24)"><rect></rect><foreignobject height="48" width="145.953125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>calibrate-delegation<br/>Operator/Admin</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-OC6-17" transform="translate(173.28125, 722)"><rect class="basic label-container" height="78" style="" width="174.25" x="-87.125" y="-39"></rect><g class="label" style="" transform="translate(-57.125, -24)"><rect></rect><foreignobject height="48" width="114.25"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>clear-balance<br/>Operator/Admin</p></span></div></foreignobject></g></g></g></g><g class="root" transform="translate(380.5625, 0)"><g class="clusters"><g class="cluster" data-look="classic" id="subGraph1"><rect height="1068" style="" width="335" x="8" y="8"></rect><g class="cluster-label" transform="translate(109.203125, 8)"><foreignobject height="24" width="132.59375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Admin Commands</p></span></div></foreignobject></g></g></g><g class="edgePaths"></g><g class="edgeLabels"></g><g class="nodes"><g class="node default" id="flowchart-AC1-4" transform="translate(175.5, 82)"><rect class="basic label-container" height="78" style="" width="195.609375" x="-97.8046875" y="-39"></rect><g class="label" style="" transform="translate(-67.8046875, -24)"><rect></rect><foreignobject height="48" width="135.609375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>register-host-zone<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC2-5" transform="translate(175.5, 210)"><rect class="basic label-container" height="78" style="" width="164.8125" x="-82.40625" y="-39"></rect><g class="label" style="" transform="translate(-52.40625, -24)"><rect></rect><foreignobject height="48" width="104.8125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>add-validators<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC3-6" transform="translate(175.5, 338)"><rect class="basic label-container" height="78" style="" width="257.28125" x="-128.640625" y="-39"></rect><g class="label" style="" transform="translate(-98.640625, -24)"><rect></rect><foreignobject height="48" width="197.28125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>change-validator-weight(s)<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC4-7" transform="translate(175.5, 466)"><rect class="basic label-container" height="78" style="" width="174.46875" x="-87.234375" y="-39"></rect><g class="label" style="" transform="translate(-57.234375, -24)"><rect></rect><foreignobject height="48" width="114.46875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>delete-validator<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC5-8" transform="translate(175.5, 606)"><rect class="basic label-container" height="102" style="" width="260" x="-130" y="-51"></rect><g class="label" style="" transform="translate(-100, -36)"><rect></rect><foreignobject height="72" width="200"><div style="display: table; white-space: break-spaces; line-height: 1.5; max-width: 200px; text-align: center; width: 200px;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>set-redemption-rate-bounds<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC6-9" transform="translate(175.5, 746)"><rect class="basic label-container" height="78" style="" width="194.703125" x="-97.3515625" y="-39"></rect><g class="label" style="" transform="translate(-67.3515625, -24)"><rect></rect><foreignobject height="48" width="134.703125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>resume-host-zone<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC7-10" transform="translate(175.5, 874)"><rect class="basic label-container" height="78" style="" width="140.25" x="-70.125" y="-39"></rect><g class="label" style="" transform="translate(-40.125, -24)"><rect></rect><foreignobject height="48" width="80.25"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>set-rebate<br/>Admin only</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-AC8-11" transform="translate(175.5, 1002)"><rect class="basic label-container" height="78" style="" width="227.328125" x="-113.6640625" y="-39"></rect><g class="label" style="" transform="translate(-83.6640625, -24)"><rect></rect><foreignobject height="48" width="167.328125"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>toggle-trade-controller<br/>Admin only</p></span></div></foreignobject></g></g></g></g><g class="root" transform="translate(765.5625, 268)"><g class="clusters"><g class="cluster" data-look="classic" id="subGraph0"><rect height="532" style="" width="326.359375" x="8" y="8"></rect><g class="cluster-label" transform="translate(105.5703125, 8)"><foreignobject height="24" width="131.21875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>Public Commands</p></span></div></foreignobject></g></g></g><g class="edgePaths"></g><g class="edgeLabels"></g><g class="nodes"><g class="node default" id="flowchart-PC1-0" transform="translate(171.1796875, 82)"><rect class="basic label-container" height="78" style="" width="166.34375" x="-83.171875" y="-39"></rect><g class="label" style="" transform="translate(-53.171875, -24)"><rect></rect><foreignobject height="48" width="106.34375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>liquid-stake<br/>No restrictions</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-PC2-1" transform="translate(171.1796875, 210)"><rect class="basic label-container" height="78" style="" width="177.6875" x="-88.84375" y="-39"></rect><g class="label" style="" transform="translate(-58.84375, -24)"><rect></rect><foreignobject height="48" width="117.6875"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>lsm-liquid-stake<br/>No restrictions</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-PC3-2" transform="translate(171.1796875, 338)"><rect class="basic label-container" height="78" style="" width="166.34375" x="-83.171875" y="-39"></rect><g class="label" style="" transform="translate(-53.171875, -24)"><rect></rect><foreignobject height="48" width="106.34375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>redeem-stake<br/>No restrictions</p></span></div></foreignobject></g></g><g class="node default" id="flowchart-PC4-3" transform="translate(171.1796875, 466)"><rect class="basic label-container" height="78" style="" width="251.359375" x="-125.6796875" y="-39"></rect><g class="label" style="" transform="translate(-95.6796875, -24)"><rect></rect><foreignobject height="48" width="191.359375"><div style="display: table-cell; white-space: nowrap; line-height: 1.5; max-width: 200px; text-align: center;" xmlns="http://www.w3.org/1999/xhtml"><span class="nodeLabel"><p>claim-undelegated-tokens<br/>No restrictions</p></span></div></foreignobject></g></g></g></g></g></g></g></svg>
</div>

**Access Notes:**

- **Public Commands:** Any user with tokens can execute
- **Admin Commands:** Require governance approval or admin key
- **Operational Commands:** Typically require operator privileges, some require admin

**Sources:** [x/stakeibc/client/cli/tx.go1-839](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L1-L839) [x/stakeibc/types/codec.go12-38](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go#L12-L38)

---

## Common Flags

All commands support standard Cosmos SDK transaction flags:

| Flag | Description |
| --- | --- |
| `--from` | Name or address of private key with which to sign |
| `--chain-id` | Chain ID of Stride network |
| `--fees` | Fees to pay for transaction |
| `--gas` | Gas limit for transaction |
| `--gas-prices` | Gas prices in decimal format |
| `--node` | RPC node to connect to |
| `--broadcast-mode` | Transaction broadcast mode (sync, async, block) |
| `--yes` | Skip confirmation prompt |

**Example with flags:**

```
strided tx stakeibc liquid-stake 1000000 uatom \
  --from mykey \
  --chain-id stride-1 \
  --gas auto \
  --gas-prices 0.001ustrd \
  --node https://rpc.stride.zone:443 \
  --yes
```

**Sources:** Cosmos SDK standard transaction flags

---

## Error Handling

Common error types returned by CLI commands:

| Error | Cause | Resolution |
| --- | --- | --- |
| `ErrInvalidToken` | Invalid denomination or IBC denom | Verify denom format and host zone registration |
| `ErrHostZoneNotFound` | Host zone doesn't exist | Check chain ID and ensure host zone is registered |
| `ErrHaltedHostZone` | Host zone is halted | Wait for admin to resume host zone |
| `ErrRedemptionRateOutsideSafetyBounds` | Redemption rate exceeded bounds | Contact admin to resolve rate issue |
| `ErrValidatorNotFound` | Validator doesn't exist | Verify validator address and host zone |
| `ErrInsufficientFunds` | Insufficient balance | Check account balance |

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)
