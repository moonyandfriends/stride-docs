# Liquid Staking Overview

Relevant source files

- [docs/static/openapi.yml](https://github.com/moonyandfriends/stride/blob/fec6f9e4/docs/static/openapi.yml)
- [proto/stride/stakeibc/host\_zone.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto)
- [proto/stride/stakeibc/tx.proto](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto)
- [x/interchainquery/keeper/abci.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/abci.go)
- [x/interchainquery/keeper/keeper.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/keeper.go)
- [x/interchainquery/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/msg_server.go)
- [x/interchainquery/keeper/queries.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/interchainquery/keeper/queries.go)
- [x/records/keeper/epoch\_unbonding\_record.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go)
- [x/stakeibc/client/cli/tx.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go)
- [x/stakeibc/handler.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/handler.go)
- [x/stakeibc/keeper/hooks.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go)
- [x/stakeibc/keeper/msg\_server.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go)
- [x/stakeibc/keeper/msg\_server\_test.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server_test.go)
- [x/stakeibc/keeper/rebalance.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/rebalance.go)
- [x/stakeibc/types/codec.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/codec.go)
- [x/stakeibc/types/host\_zone.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go)
- [x/stakeibc/types/message\_deprecate\_host\_zone.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/message_deprecate_host_zone.go)
- [x/stakeibc/types/tx.pb.go](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/tx.pb.go)

## Purpose and Scope

This document explains the fundamental mechanics of liquid staking on Stride, including how stTokens are minted, how redemption rates work, and the high-level flow of staking and redemption operations. For detailed step-by-step user flows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For in-depth information about host zone data structures and management, see [Host Zones](/3-2-host-zones). For detailed redemption rate bounds and safety mechanisms, see [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds).

---

## What is Liquid Staking

Liquid staking on Stride allows users to stake native tokens from Cosmos chains (like ATOM, OSMO, JUNO) and receive liquid staked tokens (stTokens like stATOM, stOSMO, stJUNO) in return. These stTokens:

1. **Represent staked native tokens** at a redemption rate that increases over time as staking rewards accrue
2. **Remain liquid and transferable** while the underlying tokens earn staking rewards
3. **Can be redeemed** for native tokens after an unbonding period

The core value proposition is that users earn staking rewards while maintaining liquidity through tradeable stTokens.

**Sources:** [x/stakeibc/keeper/msg\_server.go211-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L211-L307) [proto/stride/stakeibc/tx.proto78-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L94)

---

## Core Concepts

### stTokens

stTokens (e.g., stATOM, stOSMO) are minted on Stride when users deposit native tokens. The denomination follows the pattern `st{hostDenom}` where `hostDenom` is the native token's base denomination.

**Key characteristics:**

- Minted 1:1 initially (when redemption rate = 1.0)
- Amount minted decreases as redemption rate increases
- Freely transferable on Stride
- Can be used in DeFi protocols

### Redemption Rate

The redemption rate determines the exchange rate between stTokens and native tokens. It is defined as:

```
redemption_rate = total_native_staked / total_stTokens_supply
```

**Properties:**

- Starts at 1.0 when a host zone is registered
- Increases over time as staking rewards accumulate
- If redemption rate = 1.15, then 1 stATOM can be redeemed for 1.15 ATOM
- Stored on each `HostZone` in the `redemption_rate` field

### Host Zones

Host zones represent external Cosmos chains where native tokens are staked. Each host zone tracks:

- **Chain identity**: `chain_id`, `connection_id`, `host_denom`, `ibc_denom`
- **ICA addresses**: Delegation, withdrawal, redemption, fee accounts
- **Redemption rate**: Current and previous epoch rates
- **Validator set**: List of validators with weights and delegations
- **Safety bounds**: Min/max redemption rate limits

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [x/stakeibc/types/host\_zone.pb.go71-154](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L154)

---

## Liquid Staking Process

### MsgLiquidStake Transaction Flow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-f0qu5ymtlzv" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-f0qu5ymtlzv .edge-thickness-normal{stroke-width:1px}#mermaid-f0qu5ymtlzv .edge-pattern-solid{stroke-dasharray:0}#mermaid-f0qu5ymtlzv .marker{fill:#999;stroke:#999}#mermaid-f0qu5ymtlzv .marker.cross{stroke:#999}#mermaid-f0qu5ymtlzv .label,#mermaid-f0qu5ymtlzv svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-f0qu5ymtlzv svg{font-size:16px}#mermaid-f0qu5ymtlzv .label{color:#333}#mermaid-f0qu5ymtlzv .node circle,#mermaid-f0qu5ymtlzv .node path,#mermaid-f0qu5ymtlzv .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-f0qu5ymtlzv .node .label{text-align:center}#mermaid-f0qu5ymtlzv .flowchart-link{stroke:#999;fill:none}#mermaid-f0qu5ymtlzv :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-f0qu5ymtlzv_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_User_MsgLiquidStake_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 110v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_User_MsgLiquidStake_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxMTB9LHsieCI6MjY0LjE1NjI1LCJ5IjoxMzV9LHsieCI6MjY0LjE1NjI1LCJ5IjoxNjB9XQ=="/><path id="L_MsgLiquidStake_Validate_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 238v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgLiquidStake_Validate_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoyMzh9LHsieCI6MjY0LjE1NjI1LCJ5IjoyNjN9LHsieCI6MjY0LjE1NjI1LCJ5IjoyODh9XQ=="/><path id="L_Validate_GetHostZone_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 342v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Validate_GetHostZone_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjozNDJ9LHsieCI6MjY0LjE1NjI1LCJ5IjozNjd9LHsieCI6MjY0LjE1NjI1LCJ5IjozOTJ9XQ=="/><path id="L_GetHostZone_CheckRedemptionRate_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 446v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetHostZone_CheckRedemptionRate_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5Ijo0NDZ9LHsieCI6MjY0LjE1NjI1LCJ5Ijo0NzF9LHsieCI6MjY0LjE1NjI1LCJ5Ijo0OTZ9XQ=="/><path id="L_CheckRedemptionRate_GetDepositRecord_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 550v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckRedemptionRate_GetDepositRecord_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5Ijo1NTB9LHsieCI6MjY0LjE1NjI1LCJ5Ijo1NzV9LHsieCI6MjY0LjE1NjI1LCJ5Ijo2MDB9XQ=="/><path id="L_GetDepositRecord_CalcStAmount_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 654v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetDepositRecord_CalcStAmount_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5Ijo2NTR9LHsieCI6MjY0LjE1NjI1LCJ5Ijo2Nzl9LHsieCI6MjY0LjE1NjI1LCJ5Ijo3MDR9XQ=="/><path id="L_CalcStAmount_TransferNative_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 806v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CalcStAmount_TransferNative_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5Ijo4MDZ9LHsieCI6MjY0LjE1NjI1LCJ5Ijo4MzF9LHsieCI6MjY0LjE1NjI1LCJ5Ijo4NTZ9XQ=="/><path id="L_TransferNative_MintStTokens_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 934v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_TransferNative_MintStTokens_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5Ijo5MzR9LHsieCI6MjY0LjE1NjI1LCJ5Ijo5NTl9LHsieCI6MjY0LjE1NjI1LCJ5Ijo5ODR9XQ=="/><path id="L_MintStTokens_SendStTokens_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 1062v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MintStTokens_SendStTokens_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxMDYyfSx7IngiOjI2NC4xNTYyNSwieSI6MTA4N30seyJ4IjoyNjQuMTU2MjUsInkiOjExMTJ9XQ=="/><path id="L_SendStTokens_UpdateRecord_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 1190v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SendStTokens_UpdateRecord_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxMTkwfSx7IngiOjI2NC4xNTYyNSwieSI6MTIxNX0seyJ4IjoyNjQuMTU2MjUsInkiOjEyNDB9XQ=="/><path id="L_UpdateRecord_EpochTrigger_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 1318v46" class="edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UpdateRecord_EpochTrigger_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxMzE4fSx7IngiOjI2NC4xNTYyNSwieSI6MTM0M30seyJ4IjoyNjQuMTU2MjUsInkiOjEzNjh9XQ==" style="stroke-dasharray:2"/><path id="L_EpochTrigger_TransferToHost_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 1446v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_EpochTrigger_TransferToHost_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxNDQ2fSx7IngiOjI2NC4xNTYyNSwieSI6MTQ3MX0seyJ4IjoyNjQuMTU2MjUsInkiOjE0OTZ9XQ=="/><path id="L_TransferToHost_DelegateOnHost_0" marker-end="url(#mermaid-f0qu5ymtlzv_flowchart-v2-pointEnd)" d="M264.156 1574v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_TransferToHost_DelegateOnHost_0" data-points="W3sieCI6MjY0LjE1NjI1LCJ5IjoxNTc0fSx7IngiOjI2NC4xNTYyNSwieSI6MTU5OX0seyJ4IjoyNjQuMTU2MjUsInkiOjE2MjR9XQ=="/></g><g class="nodes"><g id="flowchart-User-0" class="node default"><path d="M134.156 8h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(164.156 23)"/></g><g id="flowchart-MsgLiquidStake-1" class="node default"><path d="M127.781 160h272.75v78h-272.75z" class="basic label-container"/><rect class="label" transform="translate(157.781 175)"/></g><g id="flowchart-Validate-2" class="node default"><path d="M169.687 288h188.938v54H169.687z" class="basic label-container"/><rect class="label" transform="translate(199.688 303)"/></g><g id="flowchart-GetHostZone-3" class="node default"><path d="M118.148 392h292.016v54H118.148z" class="basic label-container"/><rect class="label" transform="translate(148.148 407)"/></g><g id="flowchart-CheckRedemptionRate-4" class="node default"><path d="M88.937 496h350.438v54H88.937z" class="basic label-container"/><rect class="label" transform="translate(118.938 511)"/></g><g id="flowchart-GetDepositRecord-5" class="node default"><path d="M8 600h512.313v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 615)"/></g><g id="flowchart-CalcStAmount-6" class="node default"><path d="M134.156 704h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(164.156 719)"/></g><g id="flowchart-TransferNative-7" class="node default"><path d="M143.797 856h240.72v78h-240.72z" class="basic label-container"/><rect class="label" transform="translate(173.797 871)"/></g><g id="flowchart-MintStTokens-8" class="node default"><path d="M146.508 984h235.297v78H146.508z" class="basic label-container"/><rect class="label" transform="translate(176.508 999)"/></g><g id="flowchart-SendStTokens-9" class="node default"><path d="M60.601 1112h407.11v78H60.6z" class="basic label-container"/><rect class="label" transform="translate(90.602 1127)"/></g><g id="flowchart-UpdateRecord-10" class="node default"><path d="M134.156 1240h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(164.156 1255)"/></g><g id="flowchart-EpochTrigger-11" class="node default"><path d="M148.672 1368h230.97v78h-230.97z" class="basic label-container"/><rect class="label" transform="translate(178.672 1383)"/></g><g id="flowchart-TransferToHost-12" class="node default"><path d="M90.531 1496h347.25v78H90.531z" class="basic label-container"/><rect class="label" transform="translate(120.531 1511)"/></g><g id="flowchart-DelegateOnHost-13" class="node default"><path d="M97.648 1624h333.016v78H97.648z" class="basic label-container"/><rect class="label" transform="translate(127.648 1639)"/></g></g></g></svg>
</div>

### Message Structure

| Field | Type | Description |
| --- | --- | --- |
| `creator` | `string` | User's Stride address |
| `amount` | `sdkmath.Int` | Amount of native tokens to stake |
| `host_denom` | `string` | Native denom (e.g., "uatom") |

**Response:**

- `st_token`: The minted stToken coin (denom + amount)

**Sources:** [proto/stride/stakeibc/tx.proto78-94](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L78-L94) [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### Calculation Example

Given:

- User deposits: 1000 ATOM
- Current redemption rate: 1.15

Calculation:

```
stTokens_minted = 1000 / 1.15 = 869.565 stATOM (rounded down)
```

The user receives 869 stATOM, which represents claim to 1000 ATOM worth of staked value.

**Sources:** [x/stakeibc/keeper/msg\_server.go276-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L276-L280)

---

## Redemption Process

### MsgRedeemStake Transaction Flow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-16phs1r65yk" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-16phs1r65yk .edge-thickness-normal{stroke-width:1px}#mermaid-16phs1r65yk .edge-pattern-solid{stroke-dasharray:0}#mermaid-16phs1r65yk .edge-pattern-dotted{stroke-dasharray:2}#mermaid-16phs1r65yk .marker{fill:#999;stroke:#999}#mermaid-16phs1r65yk .marker.cross{stroke:#999}#mermaid-16phs1r65yk .label,#mermaid-16phs1r65yk svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-16phs1r65yk svg{font-size:16px}#mermaid-16phs1r65yk .label{color:#333}#mermaid-16phs1r65yk .node circle,#mermaid-16phs1r65yk .node path,#mermaid-16phs1r65yk .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-16phs1r65yk .node .label{text-align:center}#mermaid-16phs1r65yk .flowchart-link{stroke:#999;fill:none}#mermaid-16phs1r65yk :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-16phs1r65yk_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-16phs1r65yk_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-16phs1r65yk_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-16phs1r65yk_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-16phs1r65yk_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-16phs1r65yk_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_User_MsgRedeemStake_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 86v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_User_MsgRedeemStake_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6ODZ9LHsieCI6MjEyLjI5Njg3NSwieSI6MTExfSx7IngiOjIxMi4yOTY4NzUsInkiOjEzNn1d"/><path id="L_MsgRedeemStake_ValidateRedemption_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 214v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgRedeemStake_ValidateRedemption_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MjE0fSx7IngiOjIxMi4yOTY4NzUsInkiOjIzOX0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoyNjR9XQ=="/><path id="L_ValidateRedemption_BurnStTokens_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 366v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateRedemption_BurnStTokens_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MzY2fSx7IngiOjIxMi4yOTY4NzUsInkiOjM5MX0seyJ4IjoyMTIuMjk2ODc1LCJ5Ijo0MTZ9XQ=="/><path id="L_BurnStTokens_CalcNative_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 494v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BurnStTokens_CalcNative_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6NDk0fSx7IngiOjIxMi4yOTY4NzUsInkiOjUxOX0seyJ4IjoyMTIuMjk2ODc1LCJ5Ijo1NDR9XQ=="/><path id="L_CalcNative_CreateUserRecord_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 646v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CalcNative_CreateUserRecord_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6NjQ2fSx7IngiOjIxMi4yOTY4NzUsInkiOjY3MX0seyJ4IjoyMTIuMjk2ODc1LCJ5Ijo2OTZ9XQ=="/><path id="L_CreateUserRecord_AddToHostZoneUnbonding_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 798v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CreateUserRecord_AddToHostZoneUnbonding_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6Nzk4fSx7IngiOjIxMi4yOTY4NzUsInkiOjgyM30seyJ4IjoyMTIuMjk2ODc1LCJ5Ijo4NDh9XQ=="/><path id="L_AddToHostZoneUnbonding_AddToEpochUnbondingRecord_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 926v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddToHostZoneUnbonding_AddToEpochUnbondingRecord_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6OTI2fSx7IngiOjIxMi4yOTY4NzUsInkiOjk1MX0seyJ4IjoyMTIuMjk2ODc1LCJ5Ijo5NzZ9XQ=="/><path id="L_AddToEpochUnbondingRecord_DayEpoch_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1054v46" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_AddToEpochUnbondingRecord_DayEpoch_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTA1NH0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxMDc5fSx7IngiOjIxMi4yOTY4NzUsInkiOjExMDR9XQ=="/><path id="L_DayEpoch_UndelegateICA_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1182v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DayEpoch_UndelegateICA_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTE4Mn0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxMjA3fSx7IngiOjIxMi4yOTY4NzUsInkiOjEyMzJ9XQ=="/><path id="L_UndelegateICA_UnbondingPeriod_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1310v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UndelegateICA_UnbondingPeriod_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTMxMH0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxMzM1fSx7IngiOjIxMi4yOTY4NzUsInkiOjEzNjB9XQ=="/><path id="L_UnbondingPeriod_SweepUnbonded_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1462v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_UnbondingPeriod_SweepUnbonded_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTQ2Mn0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxNDg3fSx7IngiOjIxMi4yOTY4NzUsInkiOjE1MTJ9XQ=="/><path id="L_SweepUnbonded_ClaimTokens_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1590v46" class="edge-thickness-normal edge-pattern-dotted edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_SweepUnbonded_ClaimTokens_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTU5MH0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxNjE1fSx7IngiOjIxMi4yOTY4NzUsInkiOjE2NDB9XQ=="/><path id="L_ClaimTokens_IBCTransfer_0" marker-end="url(#mermaid-16phs1r65yk_flowchart-v2-pointEnd)" d="M212.297 1718v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ClaimTokens_IBCTransfer_0" data-points="W3sieCI6MjEyLjI5Njg3NSwieSI6MTcxOH0seyJ4IjoyMTIuMjk2ODc1LCJ5IjoxNzQzfSx7IngiOjIxMi4yOTY4NzUsInkiOjE3Njh9XQ=="/></g><g class="nodes"><g id="flowchart-User-0" class="node default"><path d="M113.086 8h198.422v78H113.086z" class="basic label-container"/><rect class="label" transform="translate(143.086 23)"/></g><g id="flowchart-MsgRedeemStake-1" class="node default"><path d="M68.18 136h288.234v78H68.18z" class="basic label-container"/><rect class="label" transform="translate(98.18 151)"/></g><g id="flowchart-ValidateRedemption-2" class="node default"><path d="M83.109 264h258.375v102H83.109z" class="basic label-container"/><rect class="label" transform="translate(113.11 279)"/></g><g id="flowchart-BurnStTokens-3" class="node default"><path d="M8 416h408.594v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 431)"/></g><g id="flowchart-CalcNative-4" class="node default"><path d="M82.297 544h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 559)"/></g><g id="flowchart-CreateUserRecord-5" class="node default"><path d="M82.297 696h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 711)"/></g><g id="flowchart-AddToHostZoneUnbonding-6" class="node default"><path d="M82.297 848h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 863)"/></g><g id="flowchart-AddToEpochUnbondingRecord-7" class="node default"><path d="M82.297 976h260v78h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 991)"/></g><g id="flowchart-DayEpoch-8" class="node default"><path d="M63.89 1104h296.814v78H63.89z" class="basic label-container"/><rect class="label" transform="translate(93.89 1119)"/></g><g id="flowchart-UndelegateICA-9" class="node default"><path d="M87.524 1232H337.07v78H87.524z" class="basic label-container"/><rect class="label" transform="translate(117.523 1247)"/></g><g id="flowchart-UnbondingPeriod-10" class="node default"><path d="M82.297 1360h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 1375)"/></g><g id="flowchart-SweepUnbonded-11" class="node default"><path d="M39.914 1512H384.68v78H39.914z" class="basic label-container"/><rect class="label" transform="translate(69.914 1527)"/></g><g id="flowchart-ClaimTokens-12" class="node default"><path d="M74.305 1640h275.984v78H74.305z" class="basic label-container"/><rect class="label" transform="translate(104.305 1655)"/></g><g id="flowchart-IBCTransfer-13" class="node default"><path d="M82.297 1768h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(112.297 1783)"/></g></g></g></svg>
</div>

### Redemption Calculation

Given:

- User redeems: 869 stATOM
- Current redemption rate: 1.15

Calculation:

```
native_tokens = 869 * 1.15 = 999.35 ATOM (rounded down to 999)
```

The user will receive 999 ATOM after the unbonding period completes.

**Sources:** [x/stakeibc/client/cli/tx.go223-258](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L223-L258) [proto/stride/stakeibc/tx.proto123-135](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/tx.proto#L123-L135)

---

## Epoch-Driven Architecture

Stride's liquid staking operations are triggered by three epoch types, each with different durations:

### Epoch Types and Operations

| Epoch Type | Mainnet Duration | Dockernet Duration | Primary Operations |
| --- | --- | --- | --- |
| `STRIDE_EPOCH` | 6 hours | 20 seconds | Deposits, delegations, reward claims |
| `DAY_EPOCH` | 24 hours | 120 seconds | Unbonding initiation, cleanup |
| `MINT_EPOCH` | 30 minutes | N/A | Reward auctions |

### STRIDE\_EPOCH Operations

The following operations run on `STRIDE_EPOCH` boundaries, controlled by interval parameters:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-08jgadmvduhp" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-08jgadmvduhp .edge-thickness-normal{stroke-width:1px}#mermaid-08jgadmvduhp .edge-pattern-solid{stroke-dasharray:0}#mermaid-08jgadmvduhp .marker{fill:#999;stroke:#999}#mermaid-08jgadmvduhp .marker.cross{stroke:#999}#mermaid-08jgadmvduhp .label,#mermaid-08jgadmvduhp svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-08jgadmvduhp svg{font-size:16px}#mermaid-08jgadmvduhp .label{color:#333}#mermaid-08jgadmvduhp .node circle,#mermaid-08jgadmvduhp .node path,#mermaid-08jgadmvduhp .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-08jgadmvduhp .node .label{text-align:center}#mermaid-08jgadmvduhp .flowchart-link{stroke:#999;fill:none}#mermaid-08jgadmvduhp .cluster rect{fill:#f8f8f8;stroke:#ddd;stroke-width:1px}#mermaid-08jgadmvduhp :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-08jgadmvduhp_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-08jgadmvduhp_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-08jgadmvduhp_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-08jgadmvduhp_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-08jgadmvduhp_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-08jgadmvduhp_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="clusters"><path id="subGraph1" d="M333.25 8H730.5v708H333.25z" class="cluster" data-look="classic"/><path id="subGraph0" d="M333.25 736H730.5v540H333.25z" class="cluster" data-look="classic"/></g><g class="edgePaths"><path id="L_BeforeEpochStart_ClaimRewards_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m226.938 759 13.552 6.5c13.552 6.5 40.656 19.5 58.375 26 17.718 6.5 26.052 6.5 38.55 6.5h45.827" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_ClaimRewards_0" data-points="W3sieCI6MjI2LjkzNzUsInkiOjc1OX0seyJ4IjozMDguMjUsInkiOjc5OH0seyJ4IjozMzMuMjUsInkiOjc5OH0seyJ4IjozODcuMjQyMTg3NSwieSI6Nzk4fV0="/><path id="L_BeforeEpochStart_CreateDeposits_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m180.473 759 21.296 23.833c21.296 23.834 63.889 71.5 89.352 95.334C316.583 902 324.917 902 336.126 902h39.382" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_CreateDeposits_0" data-points="W3sieCI6MTgwLjQ3MzIxNDI4NTcxNDI4LCJ5Ijo3NTl9LHsieCI6MzA4LjI1LCJ5Ijo5MDJ9LHsieCI6MzMzLjI1LCJ5Ijo5MDJ9LHsieCI6Mzc5LjUwNzgxMjUsInkiOjkwMn1d"/><path id="L_BeforeEpochStart_SetWithdrawal_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m167.801 759 23.408 41.167c23.408 41.166 70.225 123.5 97.8 164.666C316.583 1006 324.917 1006 341.858 1006h68.04" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_SetWithdrawal_0" data-points="W3sieCI6MTY3LjgwMTEzNjM2MzYzNjM3LCJ5Ijo3NTl9LHsieCI6MzA4LjI1LCJ5IjoxMDA2fSx7IngiOjMzMy4yNSwieSI6MTAwNn0seyJ4Ijo0MTMuODk4NDM3NSwieSI6MTAwNn1d"/><path id="L_BeforeEpochStart_UpdateRR_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m155.757 681 25.415-97.833c25.416-97.834 76.247-293.5 105.829-391.334C316.583 94 324.917 94 339.854 94h58.021" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_UpdateRR_0" data-points="W3sieCI6MTU1Ljc1NjU4OTQ1Njg2OTAyLCJ5Ijo2ODF9LHsieCI6MzA4LjI1LCJ5Ijo5NH0seyJ4IjozMzMuMjUsInkiOjk0fSx7IngiOjQwMS44NzUsInkiOjk0fV0="/><path id="L_BeforeEpochStart_TransferDeposits_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m158.675 681 24.929-74.5c24.929-74.5 74.788-223.5 103.884-298 29.095-74.5 37.429-74.5 45.095-74.5h21.667" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_TransferDeposits_0" data-points="W3sieCI6MTU4LjY3NTE1NDMyMDk4NzY0LCJ5Ijo2ODF9LHsieCI6MzA4LjI1LCJ5IjoyMzR9LHsieCI6MzMzLjI1LCJ5IjoyMzR9LHsieCI6MzU4LjI1LCJ5IjoyMzR9XQ=="/><path id="L_BeforeEpochStart_Delegate_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m163.341 681 24.152-53.167c24.151-53.166 72.454-159.5 100.772-212.666C316.583 362 324.917 362 333.77 362h27.597" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_Delegate_0" data-points="W3sieCI6MTYzLjM0MTEzMTI4NDkxNjIsInkiOjY4MX0seyJ4IjozMDguMjUsInkiOjM2Mn0seyJ4IjozMzMuMjUsInkiOjM2Mn0seyJ4IjozNjUuMzY3MTg3NSwieSI6MzYyfV0="/><path id="L_BeforeEpochStart_Reinvest_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m174.718 681 22.256-29.833c22.255-29.834 66.765-89.5 93.187-119.334C316.583 502 324.917 502 339.854 502h58.021" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_Reinvest_0" data-points="W3sieCI6MTc0LjcxODQ2MzMwMjc1MjMsInkiOjY4MX0seyJ4IjozMDguMjUsInkiOjUwMn0seyJ4IjozMzMuMjUsInkiOjUwMn0seyJ4Ijo0MDEuODc1LCJ5Ijo1MDJ9XQ=="/><path id="L_BeforeEpochStart_Rebalance_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m226.938 681 13.552-6.5c13.552-6.5 40.656-19.5 58.375-26 17.718-6.5 26.052-6.5 42.321-6.5h64.681" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_Rebalance_0" data-points="W3sieCI6MjI2LjkzNzUsInkiOjY4MX0seyJ4IjozMDguMjUsInkiOjY0Mn0seyJ4IjozMzMuMjUsInkiOjY0Mn0seyJ4Ijo0MDkuODY3MTg3NSwieSI6NjQyfV0="/><path id="L_BeforeEpochStart_SweepUnbonded_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m161.888 759 24.393 58.5c24.394 58.5 73.182 175.5 101.742 234s36.894 58.5 44.767 58.5h22.702" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_SweepUnbonded_0" data-points="W3sieCI6MTYxLjg4NzUsInkiOjc1OX0seyJ4IjozMDguMjUsInkiOjExMTB9LHsieCI6MzMzLjI1LCJ5IjoxMTEwfSx7IngiOjM1OS40OTIxODc1LCJ5IjoxMTEwfV0="/><path id="L_BeforeEpochStart_TransferRewards_0" marker-end="url(#mermaid-08jgadmvduhp_flowchart-v2-pointEnd)" d="m158.464 759 24.964 75.833c24.965 75.834 74.893 227.5 104.024 303.334C316.583 1214 324.917 1214 340.342 1214h60.463" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BeforeEpochStart_TransferRewards_0" data-points="W3sieCI6MTU4LjQ2MzgxNTc4OTQ3MzcsInkiOjc1OX0seyJ4IjozMDguMjUsInkiOjEyMTR9LHsieCI6MzMzLjI1LCJ5IjoxMjE0fSx7IngiOjQwNC44MDQ2ODc1LCJ5IjoxMjE0fV0="/></g><g class="nodes"><g id="flowchart-BeforeEpochStart-0" class="node default"><path d="M8 681h275.25v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 696)"/></g><g id="flowchart-ClaimRewards-1" class="node default"><path d="M387.242 771h289.266v54H387.242z" class="basic label-container"/><rect class="label" transform="translate(417.242 786)"/></g><g id="flowchart-CreateDeposits-2" class="node default"><path d="M379.508 875h304.734v54H379.508z" class="basic label-container"/><rect class="label" transform="translate(409.508 890)"/></g><g id="flowchart-SetWithdrawal-3" class="node default"><path d="M413.898 979h235.953v54H413.898z" class="basic label-container"/><rect class="label" transform="translate(443.898 994)"/></g><g id="flowchart-SweepUnbonded-4" class="node default"><path d="M359.492 1083h344.766v54H359.492z" class="basic label-container"/><rect class="label" transform="translate(389.492 1098)"/></g><g id="flowchart-TransferRewards-5" class="node default"><path d="M404.805 1187h254.141v54H404.805z" class="basic label-container"/><rect class="label" transform="translate(434.805 1202)"/></g><g id="flowchart-UpdateRR-6" class="node default"><path d="M401.875 43h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(431.875 58)"/></g><g id="flowchart-TransferDeposits-7" class="node default"><path d="M358.25 195H705.5v78H358.25z" class="basic label-container"/><rect class="label" transform="translate(388.25 210)"/></g><g id="flowchart-Delegate-8" class="node default"><path d="M365.367 323h333.016v78H365.367z" class="basic label-container"/><rect class="label" transform="translate(395.367 338)"/></g><g id="flowchart-Reinvest-9" class="node default"><path d="M401.875 451h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(431.875 466)"/></g><g id="flowchart-Rebalance-10" class="node default"><path d="M409.867 603h244.016v78H409.867z" class="basic label-container"/><rect class="label" transform="translate(439.867 618)"/></g></g></g></svg>
</div>

**Default intervals:**

- `redemptionRateInterval`: 1 (every STRIDE\_EPOCH)
- `depositInterval`: 1 (every STRIDE\_EPOCH)
- `delegationInterval`: 1 (every STRIDE\_EPOCH)
- `reinvestInterval`: 1 (every STRIDE\_EPOCH)

**Sources:** [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99)

### DAY\_EPOCH Operations

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-yoxkzv69rtl" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-yoxkzv69rtl .edge-thickness-normal{stroke-width:1px}#mermaid-yoxkzv69rtl .edge-pattern-solid{stroke-dasharray:0}#mermaid-yoxkzv69rtl .marker{fill:#999;stroke:#999}#mermaid-yoxkzv69rtl .marker.cross{stroke:#999}#mermaid-yoxkzv69rtl .label,#mermaid-yoxkzv69rtl svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-yoxkzv69rtl svg{font-size:16px}#mermaid-yoxkzv69rtl .label{color:#333}#mermaid-yoxkzv69rtl .node circle,#mermaid-yoxkzv69rtl .node path,#mermaid-yoxkzv69rtl .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-yoxkzv69rtl .node .label{text-align:center}#mermaid-yoxkzv69rtl .flowchart-link{stroke:#999;fill:none}#mermaid-yoxkzv69rtl :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-yoxkzv69rtl_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-yoxkzv69rtl_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-yoxkzv69rtl_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-yoxkzv69rtl_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-yoxkzv69rtl_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-yoxkzv69rtl_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_DayEpochStart_InitiateUnbonding_0" marker-end="url(#mermaid-yoxkzv69rtl_flowchart-v2-pointEnd)" d="M215.406 47h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_DayEpochStart_InitiateUnbonding_0" data-points="W3sieCI6MjE1LjQwNjI1LCJ5Ijo0N30seyJ4IjoyNDAuNDA2MjUsInkiOjQ3fSx7IngiOjI2NS40MDYyNSwieSI6NDd9XQ=="/><path id="L_InitiateUnbonding_CleanupRecords_0" marker-end="url(#mermaid-yoxkzv69rtl_flowchart-v2-pointEnd)" d="M562.219 47h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_InitiateUnbonding_CleanupRecords_0" data-points="W3sieCI6NTYyLjIxODc1LCJ5Ijo0N30seyJ4Ijo1ODcuMjE4NzUsInkiOjQ3fSx7IngiOjYxMi4yMTg3NSwieSI6NDd9XQ=="/><path id="L_CleanupRecords_CreateRecord_0" marker-end="url(#mermaid-yoxkzv69rtl_flowchart-v2-pointEnd)" d="M928.297 47h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CleanupRecords_CreateRecord_0" data-points="W3sieCI6OTI4LjI5Njg3NSwieSI6NDd9LHsieCI6OTUzLjI5Njg3NSwieSI6NDd9LHsieCI6OTc4LjI5Njg3NSwieSI6NDd9XQ=="/></g><g class="nodes"><g id="flowchart-DayEpochStart-0" class="node default"><path d="M8 20h207.406v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 35)"/></g><g id="flowchart-InitiateUnbonding-1" class="node default"><path d="M265.407 8h296.812v78H265.406z" class="basic label-container"/><rect class="label" transform="translate(295.406 23)"/></g><g id="flowchart-CleanupRecords-2" class="node default"><path d="M612.219 8h316.078v78H612.219z" class="basic label-container"/><rect class="label" transform="translate(642.219 23)"/></g><g id="flowchart-CreateRecord-3" class="node default"><path d="M978.297 8h296.547v78H978.297z" class="basic label-container"/><rect class="label" transform="translate(1008.297 23)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/keeper/hooks.go28-36](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L28-L36)

---

## Key Data Structures

### HostZone

The `HostZone` struct is the central data structure for tracking each external chain:

```
type HostZone struct {
    ChainId              string          // e.g., "cosmoshub-4"
    ConnectionId         string          // IBC connection ID
    TransferChannelId    string          // IBC transfer channel ID
    HostDenom            string          // Native denom (e.g., "uatom")
    IbcDenom             string          // IBC denom on Stride
    UnbondingPeriod      uint64          // Days (e.g., 21)
    
    // ICA Addresses
    DepositAddress           string      // Receives native tokens from users
    DelegationIcaAddress     string      // Performs staking operations
    WithdrawalIcaAddress     string      // Collects rewards
    RedemptionIcaAddress     string      // Receives unbonded tokens
    FeeIcaAddress            string      // Fee collection
    
    // Validators and Delegations
    Validators           []*Validator    // List of validators with weights
    TotalDelegations     sdkmath.Int     // Total staked amount
    
    // Redemption Rate
    RedemptionRate           sdkmath.LegacyDec    // Current rate
    LastRedemptionRate       sdkmath.LegacyDec    // Previous epoch rate
    MinRedemptionRate        sdkmath.LegacyDec    // Outer min bound (governance)
    MaxRedemptionRate        sdkmath.LegacyDec    // Outer max bound (governance)
    MinInnerRedemptionRate   sdkmath.LegacyDec    // Inner min bound (admin)
    MaxInnerRedemptionRate   sdkmath.LegacyDec    // Inner max bound (admin)
    
    // State
    Halted                   bool         // Emergency halt flag
    Deprecated               bool         // Deprecation marker
    LsmLiquidStakeEnabled    bool         // LSM support
}
```

**Sources:** [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146) [x/stakeibc/types/host\_zone.pb.go71-154](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/host_zone.pb.go#L71-L154)

### DepositRecord

Tracks native tokens deposited during an epoch, awaiting delegation:

```
type DepositRecord struct {
    Id                      uint64           // Unique ID
    Amount                  sdkmath.Int      // Amount to be delegated
    Denom                   string           // Native denom
    HostZoneId              string           // Target host zone
    Status                  DepositRecord_Status
    DepositEpochNumber      uint64           // Epoch when deposit occurred
    Source                  DepositRecord_Source  // STRIDE or WITHDRAWAL_ICA
}
```

**Lifecycle:**

1. Created during `CreateDepositRecordsForEpoch()`
2. Updated as users call `MsgLiquidStake`
3. Transferred to host zone via `TransferExistingDepositsToHostZones()`
4. Delegated via `StakeExistingDepositsOnHostZones()`

**Sources:** [x/stakeibc/keeper/hooks.go49-69](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L49-L69)

### EpochUnbondingRecord

Aggregates all unbonding activity for a specific epoch across all host zones:

```
type EpochUnbondingRecord struct {
    EpochNumber           uint64                   // Epoch identifier
    HostZoneUnbondings    []*HostZoneUnbonding    // Per-host unbonding info
}

type HostZoneUnbonding struct {
    HostZoneId                string
    Status                    HostZoneUnbonding_Status
    NativeTokenAmount         sdkmath.Int
    UserRedemptionRecords     []string  // List of user record IDs
    UnbondingTime             uint64    // When unbonding completes
}
```

**Lifecycle:**

1. Created empty at start of `DAY_EPOCH`
2. Populated with redemption records throughout the day
3. Unbonding initiated at next `DAY_EPOCH`
4. Status transitions: `UNBONDING_QUEUE` → `UNBONDING_IN_PROGRESS` → `EXIT_TRANSFER_QUEUE` → `EXIT_TRANSFER_IN_PROGRESS` → `CLAIMABLE`

**Sources:** [x/records/keeper/epoch\_unbonding\_record.go1-161](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L1-L161)

### UserRedemptionRecord

Tracks individual user redemptions:

```
type UserRedemptionRecord struct {
    Id                 string          // Format: {chainId}.{epochNumber}.{receiver}
    Receiver           string          // User's address (host zone format)
    Amount             sdkmath.Int     // Amount of native tokens to receive
    Denom              string          // Native denom
    HostZoneId         string          
    EpochNumber        uint64          
    ClaimIsPending     bool            
}
```

**Sources:** Referenced in [x/records/keeper/epoch\_unbonding\_record.go88-100](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/records/keeper/epoch_unbonding_record.go#L88-L100)

---

## Safety Mechanisms

### Redemption Rate Bounds

The redemption rate is constrained by nested safety bounds to prevent manipulation:

```
MinRedemptionRate (governance)
    ├─ MinInnerRedemptionRate (admin)
    │     ├─ [Operating Range]
    │     └─ MaxInnerRedemptionRate (admin)
    └─ MaxRedemptionRate (governance)
```

**Behavior:**

- If redemption rate exceeds inner bounds → host zone is **halted**
- Outer bounds are set by governance and cannot be exceeded
- Inner bounds are adjustable by admin for operational flexibility

**Sources:** [proto/stride/stakeibc/host\_zone.proto99-126](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L99-L126) [x/stakeibc/keeper/msg\_server.go246-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L246-L250)

### Host Zone Halting

A host zone is halted (`Halted = true`) when:

1. Redemption rate exceeds inner bounds
2. Host zone is deprecated via governance

**Effects of halting:**

- `MsgLiquidStake` transactions are rejected
- Epoch operations skip the halted host zone
- Prevents further deposits to compromised chain

**Sources:** [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234) [x/stakeibc/keeper/msg\_server.go67-84](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L67-L84)

### Validation Checks in LiquidStake

Before minting stTokens, the handler validates:

1. **Host zone exists and not halted**: [x/stakeibc/keeper/msg\_server.go226-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L226-L234)
2. **Valid addresses**: [x/stakeibc/keeper/msg\_server.go237-244](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L237-L244)
3. **Redemption rate within bounds**: [x/stakeibc/keeper/msg\_server.go246-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L246-L250)
4. **Epoch tracker exists**: [x/stakeibc/keeper/msg\_server.go253-256](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L253-L256)
5. **Deposit record exists**: [x/stakeibc/keeper/msg\_server.go257-260](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L257-L260)
6. **Valid IBC token**: [x/stakeibc/keeper/msg\_server.go263-267](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L263-L267)
7. **Sufficient user balance**: [x/stakeibc/keeper/msg\_server.go270-273](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L270-L273)
8. **Non-zero stTokens minted**: [x/stakeibc/keeper/msg\_server.go277-280](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L277-L280)

---

## Summary

Stride's liquid staking system enables users to:

1. **Deposit** native tokens and receive tradeable stTokens
2. **Earn** staking rewards through an increasing redemption rate
3. **Redeem** stTokens for native tokens after an unbonding period

The architecture relies on:

- **Epoch-driven operations** for batched, predictable execution
- **Interchain Accounts** for remote chain control
- **Redemption rate mechanics** for value accrual
- **Safety bounds** for risk mitigation

For detailed implementation flows, see [Liquid Staking Flow](/5-1-liquid-staking-flow). For cross-chain communication details, see [Interchain Accounts](/3-5-interchain-accounts-ica) and [Interchain Queries](/3-6-interchain-queries-icq).

**Sources:** [x/stakeibc/keeper/msg\_server.go211-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L211-L307) [x/stakeibc/keeper/hooks.go18-99](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/hooks.go#L18-L99) [proto/stride/stakeibc/host\_zone.proto25-146](https://github.com/moonyandfriends/stride/blob/fec6f9e4/proto/stride/stakeibc/host_zone.proto#L25-L146)
