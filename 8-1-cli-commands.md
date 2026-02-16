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
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-kzfo5f7h9mj" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-kzfo5f7h9mj .edge-thickness-normal{stroke-width:1px}#mermaid-kzfo5f7h9mj .edge-pattern-solid{stroke-dasharray:0}#mermaid-kzfo5f7h9mj .marker{fill:#999;stroke:#999}#mermaid-kzfo5f7h9mj .marker.cross{stroke:#999}#mermaid-kzfo5f7h9mj .label,#mermaid-kzfo5f7h9mj svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-kzfo5f7h9mj svg{font-size:16px}#mermaid-kzfo5f7h9mj .label{color:#333}#mermaid-kzfo5f7h9mj .node circle,#mermaid-kzfo5f7h9mj .node path,#mermaid-kzfo5f7h9mj .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-kzfo5f7h9mj .node .label{text-align:center}#mermaid-kzfo5f7h9mj .flowchart-link{stroke:#999;fill:none}#mermaid-kzfo5f7h9mj :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-kzfo5f7h9mj_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_CLI_GetTxCmd_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="M1584.629 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CLI_GetTxCmd_0" data-points="W3sieCI6MTU4NC42Mjg5MDYyNSwieSI6NjJ9LHsieCI6MTU4NC42Mjg5MDYyNSwieSI6ODd9LHsieCI6MTU4NC42Mjg5MDYyNSwieSI6MTEyfV0="/><path id="L_GetTxCmd_UserCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1510.582 155.248-173.572 9.959c-173.572 9.959-520.717 29.876-694.289 43.334C469.148 222 469.148 229 469.148 232.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetTxCmd_UserCmds_0" data-points="W3sieCI6MTUxMC41ODIwMzEyNSwieSI6MTU1LjI0ODM5MzUyNDM3MTE1fSx7IngiOjQ2OS4xNDg0Mzc1LCJ5IjoyMTV9LHsieCI6NDY5LjE0ODQzNzUsInkiOjI0MH1d"/><path id="L_GetTxCmd_AdminCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="M1584.629 190v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetTxCmd_AdminCmds_0" data-points="W3sieCI6MTU4NC42Mjg5MDYyNSwieSI6MTkwfSx7IngiOjE1ODQuNjI4OTA2MjUsInkiOjIxNX0seyJ4IjoxNTg0LjYyODkwNjI1LCJ5IjoyNDB9XQ=="/><path id="L_GetTxCmd_OpCmds_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1658.676 155.076 181.421 9.988c181.421 9.987 544.264 29.961 725.685 43.449S2747.203 229 2747.203 232.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetTxCmd_OpCmds_0" data-points="W3sieCI6MTY1OC42NzU3ODEyNSwieSI6MTU1LjA3NjI5ODg5MjIwNzgzfSx7IngiOjI3NDcuMjAzMTI1LCJ5IjoyMTV9LHsieCI6Mjc0Ny4yMDMxMjUsInkiOjI0MH1d"/><path id="L_UserCmds_LiquidStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m378.664 279.661-46.859 6.556c-46.86 6.557-140.578 19.67-187.438 29.726C97.508 326 97.508 333 97.508 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UserCmds_LiquidStake_0" data-points="W3sieCI6Mzc4LjY2NDA2MjUsInkiOjI3OS42NjA1ODQ0MDE5MzR9LHsieCI6OTcuNTA3ODEyNSwieSI6MzE5fSx7IngiOjk3LjUwNzgxMjUsInkiOjM0NH1d"/><path id="L_UserCmds_LSMLiquidStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m403.486 294-10.133 4.167c-10.133 4.166-30.399 12.5-40.532 20.166S342.688 333 342.688 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UserCmds_LSMLiquidStake_0" data-points="W3sieCI6NDAzLjQ4NjAyNzY0NDIzMDgsInkiOjI5NH0seyJ4IjozNDIuNjg3NSwieSI6MzE5fSx7IngiOjM0Mi42ODc1LCJ5IjozNDR9XQ=="/><path id="L_UserCmds_RedeemStake_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m534.811 294 10.133 4.167c10.133 4.166 30.399 12.5 40.532 20.166S595.609 333 595.609 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UserCmds_RedeemStake_0" data-points="W3sieCI6NTM0LjgxMDg0NzM1NTc2OTMsInkiOjI5NH0seyJ4Ijo1OTUuNjA5Mzc1LCJ5IjozMTl9LHsieCI6NTk1LjYwOTM3NSwieSI6MzQ0fV0="/><path id="L_UserCmds_Claim_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m559.633 278.386 53.794 6.769c53.794 6.769 161.383 20.307 215.177 30.576S882.398 333 882.398 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UserCmds_Claim_0" data-points="W3sieCI6NTU5LjYzMjgxMjUsInkiOjI3OC4zODU4MTM2NzIxMTEzNH0seyJ4Ijo4ODIuMzk4NDM3NSwieSI6MzE5fSx7IngiOjg4Mi4zOTg0Mzc1LCJ5IjozNDR9XQ=="/><path id="L_AdminCmds_Register_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1488.332 279.517-50.626 6.581c-50.625 6.58-151.877 19.741-202.502 29.822s-50.626 17.08-50.626 20.58v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AdminCmds_Register_0" data-points="W3sieCI6MTQ4OC4zMzIwMzEyNSwieSI6Mjc5LjUxNzAwNDY3NzE0MDZ9LHsieCI6MTE4NC41NzgxMjUsInkiOjMxOX0seyJ4IjoxMTg0LjU3ODEyNSwieSI6MzQ0fV0="/><path id="L_AdminCmds_AddVals_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1512.016 294-11.206 4.167c-11.206 4.166-33.617 12.5-44.823 20.166S1444.781 333 1444.781 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AdminCmds_AddVals_0" data-points="W3sieCI6MTUxMi4wMTU3MDAxMjAxOTI0LCJ5IjoyOTR9LHsieCI6MTQ0NC43ODEyNSwieSI6MzE5fSx7IngiOjE0NDQuNzgxMjUsInkiOjM0NH1d"/><path id="L_AdminCmds_ChangeWeight_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1657.242 294 11.206 4.167c11.206 4.166 33.617 12.5 44.823 20.166s11.206 14.667 11.206 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AdminCmds_ChangeWeight_0" data-points="W3sieCI6MTY1Ny4yNDIxMTIzNzk4MDc2LCJ5IjoyOTR9LHsieCI6MTcyNC40NzY1NjI1LCJ5IjozMTl9LHsieCI6MTcyNC40NzY1NjI1LCJ5IjozNDR9XQ=="/><path id="L_AdminCmds_DeleteVal_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m1680.926 278.806 54.64 6.699c54.64 6.699 163.92 20.097 218.56 30.296s54.64 17.199 54.64 20.699v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AdminCmds_DeleteVal_0" data-points="W3sieCI6MTY4MC45MjU3ODEyNSwieSI6Mjc4LjgwNjE4NzIwMDEwMzF9LHsieCI6MjAwOC43NjU2MjUsInkiOjMxOX0seyJ4IjoyMDA4Ljc2NTYyNSwieSI6MzQ0fV0="/><path id="L_OpCmds_Rebalance_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m2631.719 279.89-58.399 6.518c-58.398 6.519-175.195 19.555-233.593 29.574C2281.328 326 2281.328 333 2281.328 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpCmds_Rebalance_0" data-points="W3sieCI6MjYzMS43MTg3NSwieSI6Mjc5Ljg5MDEyNjEwNjc4ODMzfSx7IngiOjIyODEuMzI4MTI1LCJ5IjozMTl9LHsieCI6MjI4MS4zMjgxMjUsInkiOjM0NH1d"/><path id="L_OpCmds_Restore_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m2666.877 294-12.397 4.167c-12.396 4.166-37.188 12.5-49.584 20.166S2592.5 333 2592.5 336.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpCmds_Restore_0" data-points="W3sieCI6MjY2Ni44NzY1MDI0MDM4NDYsInkiOjI5NH0seyJ4IjoyNTkyLjUsInkiOjMxOX0seyJ4IjoyNTkyLjUsInkiOjM0NH1d"/><path id="L_OpCmds_Calibrate_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m2827.53 294 12.396 4.167c12.396 4.166 37.188 12.5 49.584 20.166s12.396 14.667 12.396 18.167v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpCmds_Calibrate_0" data-points="W3sieCI6MjgyNy41Mjk3NDc1OTYxNTQsInkiOjI5NH0seyJ4IjoyOTAxLjkwNjI1LCJ5IjozMTl9LHsieCI6MjkwMS45MDYyNSwieSI6MzQ0fV0="/><path id="L_OpCmds_Clear_0" marker-end="url(#mermaid-kzfo5f7h9mj_flowchart-v2-pointEnd)" d="m2862.688 281.359 50.454 6.274c50.454 6.273 151.363 18.82 201.818 28.594 50.454 9.773 50.454 16.773 50.454 20.273v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_OpCmds_Clear_0" data-points="W3sieCI6Mjg2Mi42ODc1LCJ5IjoyODEuMzU5MjMxMDk5NzM2Nn0seyJ4IjozMTY1LjQxNDA2MjUsInkiOjMxOX0seyJ4IjozMTY1LjQxNDA2MjUsInkiOjM0NH1d"/></g><g class="nodes"><g id="flowchart-CLI-0" class="node default"><path d="M1487.965 8h193.328v54h-193.328z" class="basic label-container"/><rect class="label" transform="translate(1517.965 23)"/></g><g id="flowchart-GetTxCmd-1" class="node default"><path d="M1510.582 112h148.094v78h-148.094z" class="basic label-container"/><rect class="label" transform="translate(1540.582 127)"/></g><g id="flowchart-UserCmds-2" class="node default"><path d="M378.664 240h180.97v54h-180.97z" class="basic label-container"/><rect class="label" transform="translate(408.664 255)"/></g><g id="flowchart-AdminCmds-3" class="node default"><path d="M1488.332 240h192.594v54h-192.594z" class="basic label-container"/><rect class="label" transform="translate(1518.332 255)"/></g><g id="flowchart-OpCmds-4" class="node default"><path d="M2631.72 240h230.968v54H2631.72z" class="basic label-container"/><rect class="label" transform="translate(2661.719 255)"/></g><g id="flowchart-LiquidStake-5" class="node default"><path d="M8 344h179.016v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 359)"/></g><g id="flowchart-LSMLiquidStake-6" class="node default"><path d="M237.016 344H448.36v54H237.016z" class="basic label-container"/><rect class="label" transform="translate(267.016 359)"/></g><g id="flowchart-RedeemStake-7" class="node default"><path d="M498.36 344h194.5v54h-194.5z" class="basic label-container"/><rect class="label" transform="translate(528.36 359)"/></g><g id="flowchart-Claim-8" class="node default"><path d="M742.86 344h279.077v54H742.86z" class="basic label-container"/><rect class="label" transform="translate(772.86 359)"/></g><g id="flowchart-Register-9" class="node default"><path d="M1071.937 344h225.281v54h-225.28z" class="basic label-container"/><rect class="label" transform="translate(1101.938 359)"/></g><g id="flowchart-AddVals-10" class="node default"><path d="M1347.218 344h195.125v54h-195.125z" class="basic label-container"/><rect class="label" transform="translate(1377.219 359)"/></g><g id="flowchart-ChangeWeight-11" class="node default"><path d="M1592.344 344h264.266v54h-264.266z" class="basic label-container"/><rect class="label" transform="translate(1622.344 359)"/></g><g id="flowchart-DeleteVal-12" class="node default"><path d="M1906.61 344h204.313v54H1906.61z" class="basic label-container"/><rect class="label" transform="translate(1936.61 359)"/></g><g id="flowchart-Rebalance-13" class="node default"><path d="M2160.922 344h240.813v54h-240.813z" class="basic label-container"/><rect class="label" transform="translate(2190.922 359)"/></g><g id="flowchart-Restore-14" class="node default"><path d="M2451.734 344h281.531v54h-281.531z" class="basic label-container"/><rect class="label" transform="translate(2481.734 359)"/></g><g id="flowchart-Calibrate-15" class="node default"><path d="M2783.265 344h237.281v54h-237.28z" class="basic label-container"/><rect class="label" transform="translate(2813.266 359)"/></g><g id="flowchart-Clear-16" class="node default"><path d="M3070.547 344h189.734v54h-189.734z" class="basic label-container"/><rect class="label" transform="translate(3100.547 359)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/client/cli/tx.go32-62](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L32-L62)

### Message Flow Architecture

CLI commands generate message types that are processed by the message server:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-pnfabfw0jmm" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-pnfabfw0jmm .edge-thickness-normal{stroke-width:1px}#mermaid-pnfabfw0jmm .edge-pattern-solid{stroke-dasharray:0}#mermaid-pnfabfw0jmm .marker{fill:#999;stroke:#999}#mermaid-pnfabfw0jmm .marker.cross{stroke:#999}#mermaid-pnfabfw0jmm .label,#mermaid-pnfabfw0jmm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-pnfabfw0jmm svg{font-size:16px}#mermaid-pnfabfw0jmm .label{color:#333}#mermaid-pnfabfw0jmm .node circle,#mermaid-pnfabfw0jmm .node path,#mermaid-pnfabfw0jmm .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-pnfabfw0jmm .node .label{text-align:center}#mermaid-pnfabfw0jmm .flowchart-link{stroke:#999;fill:none}#mermaid-pnfabfw0jmm :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-pnfabfw0jmm_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pnfabfw0jmm_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pnfabfw0jmm_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pnfabfw0jmm_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pnfabfw0jmm_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-pnfabfw0jmm_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_CLI_MsgType_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" d="M170.625 105h125.797" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CLI_MsgType_0" data-points="W3sieCI6MTcwLjYyNSwieSI6MTA1fSx7IngiOjIzNS41MjM0Mzc1LCJ5IjoxMDV9LHsieCI6MzAwLjQyMTg3NSwieSI6MTA1fV0="/><path id="L_MsgType_MsgServer_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" d="m457.953 76.087 13.207-4.847c13.207-4.848 39.621-14.544 65.369-19.392S587.357 47 599.897 47h12.541" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgType_MsgServer_0" data-points="W3sieCI6NDU3Ljk1MzEyNSwieSI6NzYuMDg3NDY2MDA3NDE2NTd9LHsieCI6NTM3LjE5NTMxMjUsInkiOjQ3fSx7IngiOjYxNi40Mzc1LCJ5Ijo0N31d"/><path id="L_MsgServer_Keeper_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" d="M796.5 47h100.75" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgServer_Keeper_0" data-points="W3sieCI6Nzk2LjUsInkiOjQ3fSx7IngiOjg0OC44NzUsInkiOjQ3fSx7IngiOjkwMS4yNSwieSI6NDd9XQ=="/><path id="L_MsgType_Validation_0" marker-end="url(#mermaid-pnfabfw0jmm_flowchart-v2-pointEnd)" d="m457.953 133.913 13.207 4.847c13.207 4.848 39.621 14.544 66.034 19.392S590.018 163 603.224 163h13.206" class="edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgType_Validation_0" data-points="W3sieCI6NDU3Ljk1MzEyNSwieSI6MTMzLjkxMjUzMzk5MjU4MzQzfSx7IngiOjUzNy4xOTUzMTI1LCJ5IjoxNjN9LHsieCI6NjIwLjQyOTY4NzUsInkiOjE2M31d" style="stroke-dasharray:2"/></g><g class="nodes"><g id="flowchart-CLI-0" class="node default"><path d="M8 78h162.625v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 93)"/></g><g id="flowchart-MsgType-1" class="node default"><path d="M300.422 66h157.53v78h-157.53z" class="basic label-container"/><rect class="label" transform="translate(330.422 81)"/></g><g id="flowchart-MsgServer-2" class="node default"><path d="M616.438 8H796.5v78H616.438z" class="basic label-container"/><rect class="label" transform="translate(646.438 23)"/></g><g id="flowchart-Keeper-3" class="node default"><path d="M901.25 20H1056v54H901.25z" class="basic label-container"/><rect class="label" transform="translate(931.25 35)"/></g><g id="flowchart-Validation-11" class="node default"><path d="M620.43 136h172.078v54H620.43z" class="basic label-container"/><rect class="label" transform="translate(650.43 151)"/></g></g></g></svg>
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
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-w4lmjht614" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-w4lmjht614 .edge-thickness-normal{stroke-width:1px}#mermaid-w4lmjht614 .edge-pattern-solid{stroke-dasharray:0}#mermaid-w4lmjht614 .marker{fill:#999;stroke:#999}#mermaid-w4lmjht614 .marker.cross{stroke:#999}#mermaid-w4lmjht614 .label,#mermaid-w4lmjht614 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-w4lmjht614 svg{font-size:16px}#mermaid-w4lmjht614 .label{color:#333}#mermaid-w4lmjht614 .node circle,#mermaid-w4lmjht614 .node path,#mermaid-w4lmjht614 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-w4lmjht614 .node .label{text-align:center}#mermaid-w4lmjht614 .flowchart-link{stroke:#999;fill:none}#mermaid-w4lmjht614 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-w4lmjht614_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-w4lmjht614_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-w4lmjht614_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-w4lmjht614_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-w4lmjht614_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-w4lmjht614_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_GetTxCmd_CobraCmd_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="M823.93 86v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetTxCmd_CobraCmd_0" data-points="W3sieCI6ODIzLjkyOTY4NzUsInkiOjg2fSx7IngiOjgyMy45Mjk2ODc1LCJ5IjoxMjN9LHsieCI6ODIzLjkyOTY4NzUsInkiOjE2MH1d"/><path id="L_CobraCmd_AddCmd_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="M823.93 238v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CobraCmd_AddCmd_0" data-points="W3sieCI6ODIzLjkyOTY4NzUsInkiOjIzOH0seyJ4Ijo4MjMuOTI5Njg3NSwieSI6Mjc1fSx7IngiOjgyMy45Mjk2ODc1LCJ5IjozMTJ9XQ=="/><path id="L_AddCmd_LiquidStake_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m718.234 347.174-94.454 7.304c-94.454 7.304-283.363 21.913-377.818 32.718C151.508 398 151.508 405 151.508 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_LiquidStake_0" data-points="W3sieCI6NzE4LjIzNDM3NSwieSI6MzQ3LjE3MzY3MjU5MjA3NjIzfSx7IngiOjE1MS41MDc4MTI1LCJ5IjozOTF9LHsieCI6MTUxLjUwNzgxMjUsInkiOjQxNn1d"/><path id="L_AddCmd_LSM_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m718.234 352.223-51.658 6.463c-51.659 6.463-154.977 19.388-206.636 29.351S408.281 405 408.281 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_LSM_0" data-points="W3sieCI6NzE4LjIzNDM3NSwieSI6MzUyLjIyMzA4ODkyMzU1NjkzfSx7IngiOjQwOC4yODEyNSwieSI6MzkxfSx7IngiOjQwOC4yODEyNSwieSI6NDE2fV0="/><path id="L_AddCmd_Register_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m753.448 366-10.877 4.167c-10.876 4.166-32.63 12.5-43.507 20.166S688.188 405 688.188 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_Register_0" data-points="W3sieCI6NzUzLjQ0ODE2NzA2NzMwNzcsInkiOjM2Nn0seyJ4Ijo2ODguMTg3NSwieSI6MzkxfSx7IngiOjY4OC4xODc1LCJ5Ijo0MTZ9XQ=="/><path id="L_AddCmd_Redeem_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m894.411 366 10.877 4.167c10.877 4.166 32.63 12.5 43.507 20.166S959.672 405 959.672 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_Redeem_0" data-points="W3sieCI6ODk0LjQxMTIwNzkzMjY5MjMsInkiOjM2Nn0seyJ4Ijo5NTkuNjcxODc1LCJ5IjozOTF9LHsieCI6OTU5LjY3MTg3NSwieSI6NDE2fV0="/><path id="L_AddCmd_Claim_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m929.625 351.66 54.738 6.557c54.739 6.557 164.215 19.67 218.953 29.726C1258.055 398 1258.055 405 1258.055 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_Claim_0" data-points="W3sieCI6OTI5LjYyNSwieSI6MzUxLjY2MDMwODA5MDk4NzZ9LHsieCI6MTI1OC4wNTQ2ODc1LCJ5IjozOTF9LHsieCI6MTI1OC4wNTQ2ODc1LCJ5Ijo0MTZ9XQ=="/><path id="L_AddCmd_Others_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="m929.625 346.434 105.612 7.427c105.612 7.428 316.836 22.284 422.448 33.211C1563.297 398 1563.297 405 1563.297 408.5v3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddCmd_Others_0" data-points="W3sieCI6OTI5LjYyNSwieSI6MzQ2LjQzMzU5NTAyOTUzMzN9LHsieCI6MTU2My4yOTY4NzUsInkiOjM5MX0seyJ4IjoxNTYzLjI5Njg3NSwieSI6NDE2fV0="/><path id="L_LiquidStake_MsgType_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="M151.508 470v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LiquidStake_MsgType_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjQ3MH0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NTA3fSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo1NDR9XQ=="/><path id="L_MsgType_ValidateBasic_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="M151.508 598v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgType_ValidateBasic_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjU5OH0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NjM1fSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo2NzJ9XQ=="/><path id="L_ValidateBasic_Broadcast_0" marker-end="url(#mermaid-w4lmjht614_flowchart-v2-pointEnd)" d="M151.508 726v70" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateBasic_Broadcast_0" data-points="W3sieCI6MTUxLjUwNzgxMjUsInkiOjcyNn0seyJ4IjoxNTEuNTA3ODEyNSwieSI6NzYzfSx7IngiOjE1MS41MDc4MTI1LCJ5Ijo4MDB9XQ=="/></g><g class="nodes"><g id="flowchart-GetTxCmd-0" class="node default"><path d="M749.883 8h148.094v78H749.883z" class="basic label-container"/><rect class="label" transform="translate(779.883 23)"/></g><g id="flowchart-CobraCmd-1" class="node default"><path d="M712.203 160h223.453v78H712.203z" class="basic label-container"/><rect class="label" transform="translate(742.203 175)"/></g><g id="flowchart-AddCmd-2" class="node default"><path d="M718.235 312h211.39v54h-211.39z" class="basic label-container"/><rect class="label" transform="translate(748.234 327)"/></g><g id="flowchart-LiquidStake-3" class="node default"><path d="M56.203 416h190.609v54H56.202z" class="basic label-container"/><rect class="label" transform="translate(86.203 431)"/></g><g id="flowchart-LSM-4" class="node default"><path d="M296.812 416H519.75v54H296.812z" class="basic label-container"/><rect class="label" transform="translate(326.813 431)"/></g><g id="flowchart-Register-5" class="node default"><path d="M569.75 416h236.875v54H569.75z" class="basic label-container"/><rect class="label" transform="translate(599.75 431)"/></g><g id="flowchart-Redeem-6" class="node default"><path d="M856.625 416h206.094v54H856.625z" class="basic label-container"/><rect class="label" transform="translate(886.625 431)"/></g><g id="flowchart-Claim-7" class="node default"><path d="M1112.719 416h290.672v54h-290.672z" class="basic label-container"/><rect class="label" transform="translate(1142.719 431)"/></g><g id="flowchart-Others-8" class="node default"><path d="M1453.39 416h219.814v54H1453.39z" class="basic label-container"/><rect class="label" transform="translate(1483.39 431)"/></g><g id="flowchart-MsgType-9" class="node default"><path d="M70.242 544h162.53v54H70.243z" class="basic label-container"/><rect class="label" transform="translate(100.242 559)"/></g><g id="flowchart-ValidateBasic-10" class="node default"><path d="M50.274 672h202.469v54H50.273z" class="basic label-container"/><rect class="label" transform="translate(80.273 687)"/></g><g id="flowchart-Broadcast-11" class="node default"><path d="M8 800h287.016v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 815)"/></g></g></g></svg>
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
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-pl8vyfi4aqb" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-pl8vyfi4aqb .marker{fill:#999;stroke:#999}#mermaid-pl8vyfi4aqb .marker.cross{stroke:#999}#mermaid-pl8vyfi4aqb .label,#mermaid-pl8vyfi4aqb svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-pl8vyfi4aqb svg{font-size:16px}#mermaid-pl8vyfi4aqb .label{color:#333}#mermaid-pl8vyfi4aqb .node circle,#mermaid-pl8vyfi4aqb .node path,#mermaid-pl8vyfi4aqb .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-pl8vyfi4aqb .node .label{text-align:center}#mermaid-pl8vyfi4aqb .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-pl8vyfi4aqb :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-pl8vyfi4aqb_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="nodes"><g class="root"><g class="clusters" transform="translate(0 140)"><path id="subGraph2" d="M8 8h330.563v788H8z" class="cluster" data-look="classic"/></g><g class="nodes" transform="translate(0 140)"><g id="flowchart-OC1-12" class="node default"><path d="M69.078 43h208.406v78H69.078z" class="basic label-container"/><rect class="label" transform="translate(99.078 58)"/></g><g id="flowchart-OC2-13" class="node default"><path d="M45.5 171h255.563v78H45.5z" class="basic label-container"/><rect class="label" transform="translate(75.5 186)"/></g><g id="flowchart-OC3-14" class="node default"><path d="M50.328 299h245.906v78H50.328z" class="basic label-container"/><rect class="label" transform="translate(80.328 314)"/></g><g id="flowchart-OC4-15" class="node default"><path d="M76.218 427h194.125v78H76.218z" class="basic label-container"/><rect class="label" transform="translate(106.219 442)"/></g><g id="flowchart-OC5-16" class="node default"><path d="M70.304 555h205.953v78H70.304z" class="basic label-container"/><rect class="label" transform="translate(100.305 570)"/></g><g id="flowchart-OC6-17" class="node default"><path d="M86.156 683h174.25v78H86.156z" class="basic label-container"/><rect class="label" transform="translate(116.156 698)"/></g></g></g><g class="root"><g class="clusters" transform="translate(380.563)"><path id="subGraph1" d="M8 8h335v1068H8z" class="cluster" data-look="classic"/></g><g class="nodes" transform="translate(380.563)"><g id="flowchart-AC1-4" class="node default"><path d="M77.695 43h195.609v78H77.695z" class="basic label-container"/><rect class="label" transform="translate(107.695 58)"/></g><g id="flowchart-AC2-5" class="node default"><path d="M93.094 171h164.813v78H93.094z" class="basic label-container"/><rect class="label" transform="translate(123.094 186)"/></g><g id="flowchart-AC3-6" class="node default"><path d="M46.859 299H304.14v78H46.859z" class="basic label-container"/><rect class="label" transform="translate(76.86 314)"/></g><g id="flowchart-AC4-7" class="node default"><path d="M88.266 427h174.469v78H88.266z" class="basic label-container"/><rect class="label" transform="translate(118.266 442)"/></g><g id="flowchart-AC5-8" class="node default"><path d="M45.5 555h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(75.5 570)"/></g><g id="flowchart-AC6-9" class="node default"><path d="M78.148 707h194.703v78H78.148z" class="basic label-container"/><rect class="label" transform="translate(108.148 722)"/></g><g id="flowchart-AC7-10" class="node default"><path d="M105.375 835h140.25v78h-140.25z" class="basic label-container"/><rect class="label" transform="translate(135.375 850)"/></g><g id="flowchart-AC8-11" class="node default"><path d="M61.836 963h227.328v78H61.836z" class="basic label-container"/><rect class="label" transform="translate(91.836 978)"/></g></g></g><g class="root"><g class="clusters" transform="translate(765.563 268)"><path id="subGraph0" d="M8 8h326.359v532H8z" class="cluster" data-look="classic"/></g><g class="nodes" transform="translate(765.563 268)"><g id="flowchart-PC1-0" class="node default"><path d="M88.008 43h166.344v78H88.008z" class="basic label-container"/><rect class="label" transform="translate(118.008 58)"/></g><g id="flowchart-PC2-1" class="node default"><path d="M82.336 171h177.688v78H82.336z" class="basic label-container"/><rect class="label" transform="translate(112.336 186)"/></g><g id="flowchart-PC3-2" class="node default"><path d="M88.008 299h166.344v78H88.008z" class="basic label-container"/><rect class="label" transform="translate(118.008 314)"/></g><g id="flowchart-PC4-3" class="node default"><path d="M45.5 427h251.359v78H45.499z" class="basic label-container"/><rect class="label" transform="translate(75.5 442)"/></g></g></g></g></g></svg>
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
