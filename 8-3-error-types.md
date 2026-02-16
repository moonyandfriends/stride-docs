# Error Types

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

This page documents all error types defined in the stakeibc module, their error codes, and common scenarios in which they occur. These errors are used throughout transaction validation, state transitions, and cross-chain operations to provide precise failure information.

For information about transaction message validation, see [CLI Commands](/8-1-cli-commands). For redemption rate safety bounds that trigger certain errors, see [Redemption Rates and Safety Bounds](/3-4-redemption-rates-and-safety-bounds).

## Error Registration System

The stakeibc module uses the Cosmos SDK's `errorsmod` package to register sentinel errors with unique error codes. All errors are registered in the module namespace with codes starting from 1501.

**Error Structure**

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-vpm4rd8b4sh" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-vpm4rd8b4sh .edge-thickness-normal{stroke-width:1px}#mermaid-vpm4rd8b4sh .edge-pattern-solid{stroke-dasharray:0}#mermaid-vpm4rd8b4sh .marker{fill:#999;stroke:#999}#mermaid-vpm4rd8b4sh .marker.cross{stroke:#999}#mermaid-vpm4rd8b4sh .label,#mermaid-vpm4rd8b4sh svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-vpm4rd8b4sh svg{font-size:16px}#mermaid-vpm4rd8b4sh .label{color:#333}#mermaid-vpm4rd8b4sh .node circle,#mermaid-vpm4rd8b4sh .node path,#mermaid-vpm4rd8b4sh .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-vpm4rd8b4sh .node .label{text-align:center}#mermaid-vpm4rd8b4sh .flowchart-link{stroke:#999;fill:none}#mermaid-vpm4rd8b4sh :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-vpm4rd8b4sh_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_ErrorDefinition_ErrorCode_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m148.726 84 8.887-6.167c8.887-6.166 26.66-18.5 47.383-24.666S249.391 47 261.227 47h11.836" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ErrorDefinition_ErrorCode_0" data-points="W3sieCI6MTQ4LjcyNjI1NDExMTg0MjEsInkiOjg0fSx7IngiOjIwMi4wNDY4NzUsInkiOjQ3fSx7IngiOjI3Ny4wNjI1LCJ5Ijo0N31d"/><path id="L_ErrorDefinition_ErrorMessage_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m174.666 162 4.563 2.167c4.564 2.166 13.691 6.5 28.713 8.666S243.88 175 254.339 175h10.458" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ErrorDefinition_ErrorMessage_0" data-points="W3sieCI6MTc0LjY2NjAxNTYyNSwieSI6MTYyfSx7IngiOjIwMi4wNDY4NzUsInkiOjE3NX0seyJ4IjoyNjguNzk2ODc1LCJ5IjoxNzV9XQ=="/><path id="L_ErrorDefinition_Usage_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m116.254 162 14.298 23.5c14.299 23.5 42.897 70.5 60.696 94s24.799 23.5 28.299 23.5h3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ErrorDefinition_Usage_0" data-points="W3sieCI6MTE2LjI1MzUxNTYyNSwieSI6MTYyfSx7IngiOjIwMi4wNDY4NzUsInkiOjMwM30seyJ4IjoyMjcuMDQ2ODc1LCJ5IjozMDN9XQ=="/><path id="L_Usage_Validation_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m388.648 264 18.661-19.5c18.66-19.5 55.98-58.5 78.14-78s29.16-19.5 32.66-19.5h3.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Usage_Validation_0" data-points="W3sieCI6Mzg4LjY0ODQzNzUsInkiOjI2NH0seyJ4Ijo1MDAuNjA5Mzc1LCJ5IjoxNDd9LHsieCI6NTI1LjYwOTM3NSwieSI6MTQ3fV0="/><path id="L_Usage_StateChecks_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m463.289 264 6.22-2.167c6.22-2.166 18.66-6.5 31.264-8.666C513.378 251 526.146 251 532.53 251h6.384" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Usage_StateChecks_0" data-points="W3sieCI6NDYzLjI4OTA2MjUsInkiOjI2NH0seyJ4Ijo1MDAuNjA5Mzc1LCJ5IjoyNTF9LHsieCI6NTQyLjkxNDA2MjUsInkiOjI1MX1d"/><path id="L_Usage_ICAFailures_0" marker-end="url(#mermaid-vpm4rd8b4sh_flowchart-v2-pointEnd)" d="m463.289 342 6.22 2.167c6.22 2.166 18.66 6.5 29.542 8.666C509.932 355 519.255 355 523.917 355h4.661" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Usage_ICAFailures_0" data-points="W3sieCI6NDYzLjI4OTA2MjUsInkiOjM0Mn0seyJ4Ijo1MDAuNjA5Mzc1LCJ5IjozNTV9LHsieCI6NTMyLjU3ODEyNSwieSI6MzU1fV0="/></g><g class="nodes"><g id="flowchart-ErrorDefinition-0" class="node default"><path d="M8 84h169.047v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 99)"/></g><g id="flowchart-ErrorCode-1" class="node default"><path d="M277.062 8h148.531v78h-148.53z" class="basic label-container"/><rect class="label" transform="translate(307.063 23)"/></g><g id="flowchart-ErrorMessage-2" class="node default"><path d="M268.797 136H433.86v78H268.797z" class="basic label-container"/><rect class="label" transform="translate(298.797 151)"/></g><g id="flowchart-Usage-3" class="node default"><path d="M227.047 264H475.61v78H227.047z" class="basic label-container"/><rect class="label" transform="translate(257.047 279)"/></g><g id="flowchart-Validation-11" class="node default"><path d="M525.61 120h190.75v54H525.61z" class="basic label-container"/><rect class="label" transform="translate(555.61 135)"/></g><g id="flowchart-StateChecks-13" class="node default"><path d="M542.914 224h156.141v54h-156.14z" class="basic label-container"/><rect class="label" transform="translate(572.914 239)"/></g><g id="flowchart-ICAFailures-15" class="node default"><path d="M532.578 328h176.813v54H532.578z" class="basic label-container"/><rect class="label" transform="translate(562.578 343)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/types/errors.go1-74](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L1-L74)

## Error Categories

Errors are organized into functional categories based on their usage context:

### Validation Errors

Errors thrown during message and parameter validation:

| Error Code | Error Name | Triggered By |
| --- | --- | --- |
| 1501 | `ErrInvalidVersion` | Invalid version information |
| 1502 | `ErrInvalidToken` | Invalid token denomination |
| 1507 | `ErrInvalidAmount` | Invalid amount specified |
| 1516 | `ErrRequiredFieldEmpty` | Required field is missing |
| 1517 | `ErrInvalidNumValidator` | Invalid number of validators |
| 1524 | `ErrInvalidPacketCompletionTime` | Invalid IBC packet timing |
| 1530 | `ErrInvalidInterchainAccountAddress` | Invalid ICA address format |
| 1548 | `ErrInvalidValidatorDelegationUpdates` | Invalid delegation update data |
| 1551 | `ErrInvalidBounds` | Invalid safety bounds configuration |
| 1556 | `ErrInvalidDenom` | Invalid denomination |
| 1563 | `ErrInvalidDelegationsInProgress` | Invalid delegation state |
| 1564 | `ErrInvalidUndelegationsInProgress` | Invalid undelegation state |

### State Errors

Errors thrown when expected state is not found or is incorrect:

| Error Code | Error Name | Triggered By |
| --- | --- | --- |
| 1503 | `ErrInvalidHostZone` | Host zone not registered |
| 1505 | `ErrEpochNotFound` | Required epoch not found |
| 1506 | `ErrRecordNotFound` | Deposit/redemption record not found |
| 1510 | `ErrValidatorNotFound` | Validator not in host zone |
| 1515 | `ErrInvalidUserRedemptionRecord` | User redemption record error |
| 1519 | `ErrHostZoneNotFound` | Host zone does not exist |
| 1521 | `ErrParamNotFound` | Module parameter not found |
| 1526 | `ErrFeeAccountNotRegistered` | Fee account not configured |
| 1531 | `ErrICAAccountNotFound` | ICA account not found |
| 1541 | `ErrRewardCollectorAccountNotFound` | Reward collector missing |
| 1544 | `ErrStTokenNotFound` | stToken denomination not found |
| 1547 | `ErrValidatorSharesToTokensRateNotKnown` | Validator rate unknown |
| 1559 | `ErrTradeRouteNotFound` | Trade route does not exist |

### Business Logic Errors

Errors thrown when business rules are violated:

| Error Code | Error Name | Triggered By |
| --- | --- | --- |
| 1508 | `ErrValidatorAlreadyExists` | Duplicate validator registration |
| 1509 | `ErrNoValidatorWeights` | No non-zero validator weights |
| 1511 | `ErrWeightsNotDifferent` | Weight change has no effect |
| 1512 | `ErrValidatorDelegationChg` | Cannot change validator delegation |
| 1513 | `ErrAcctNotScopedForFunc` | Account lacks permissions |
| 1514 | `ErrInsufficientFunds` | Insufficient balance |
| 1518 | `ErrValidatorNotRemoved` | Validator removal failed |
| 1527 | `ErrRedemptionRateOutsideSafetyBounds` | Redemption rate unsafe |
| 1535 | `ErrSlashExceedsSafetyThreshold` | Slash amount too large |
| 1539 | `ErrMaxNumValidators` | Too many validators |
| 1540 | `ErrUndelegationAmount` | Undelegation exceeds staked amount |
| 1542 | `ErrHaltedHostZone` | Host zone is halted |
| 1543 | `ErrInsufficientLiquidStake` | Liquid stake amount too small |
| 1545 | `ErrInvalidLSMToken` | LSM token validation failed |
| 1546 | `ErrValidatorWasSlashed` | Validator detected as slashed |
| 1549 | `ErrLSMLiquidStakeDisabledForHostZone` | LSM not enabled |
| 1550 | `ErrUnableToRemoveValidator` | Validator has delegation |
| 1552 | `ErrCalibrationThresholdExceeded` | Calibration out of bounds |
| 1553 | `ErrHostZoneNotHalted` | Expected halted host zone |
| 1557 | `ErrTradeRouteAlreadyExists` | Duplicate trade route |
| 1560 | `ErrValidatorExceedsWeightCap` | Validator weight too high |
| 1561 | `ErrFeeSplitInvariantFailed` | Fee calculation error |
| 1562 | `ErrFailedToRegisterRebate` | Rebate registration failed |
| 1565 | `ErrRedemptionsDisabled` | Redemptions not enabled |

### Cross-Chain Operation Errors

Errors related to IBC, ICA, and ICQ operations:

| Error Code | Error Name | Triggered By |
| --- | --- | --- |
| 1504 | `ErrICAStake` | ICA staking transaction failed |
| 1520 | `ErrOutsideIcqWindow` | ICQ submitted outside window |
| 1532 | `ErrICATxFailed` | ICA transaction submission failed |
| 1533 | `ErrICQFailed` | ICQ submission failed |
| 1558 | `ErrClientStateNotTendermint` | Non-Tendermint IBC client |

### Operational Errors

Errors related to registration, encoding, and operations:

| Error Code | Error Name | Triggered By |
| --- | --- | --- |
| 1522 | `ErrUnmarshalFailure` | Data unmarshaling error |
| 1523 | `ErrMarshalFailure` | Data marshaling error |
| 1525 | `ErrIntCast` | Integer casting failure |
| 1528 | `ErrTxMsgDataInvalid` | Invalid transaction message data |
| 1529 | `ErrFailedToRegisterHostZone` | Host zone registration failed |
| 1534 | `ErrDivisionByZero` | Division by zero detected |
| 1536 | `ErrInvalidEpoch` | Invalid epoch tracker |
| 1538 | `ErrNoValidatorAmts` | Cannot fetch validator amounts |
| 1554 | `ErrFailedToLiquidStake` | Liquid stake operation failed |
| 1555 | `ErrUnableToRedeemStake` | Redemption operation failed |

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)

## Complete Error Reference

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-bviilg9z68" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-bviilg9z68 .edge-thickness-normal{stroke-width:1px}#mermaid-bviilg9z68 .edge-pattern-solid{stroke-dasharray:0}#mermaid-bviilg9z68 .marker{fill:#999;stroke:#999}#mermaid-bviilg9z68 .marker.cross{stroke:#999}#mermaid-bviilg9z68 .label,#mermaid-bviilg9z68 svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-bviilg9z68 svg{font-size:16px}#mermaid-bviilg9z68 .label{color:#333}#mermaid-bviilg9z68 .node circle,#mermaid-bviilg9z68 .node path,#mermaid-bviilg9z68 .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-bviilg9z68 .node .label{text-align:center}#mermaid-bviilg9z68 .flowchart-link{stroke:#999;fill:none}#mermaid-bviilg9z68 :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-bviilg9z68_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bviilg9z68_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bviilg9z68_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bviilg9z68_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-bviilg9z68_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-bviilg9z68_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="nodes"><g class="root"><g class="clusters"><path id="subGraph0" d="M8 8h3203.594v172H8z" class="cluster" data-look="classic" style="fill:#f8f8f8;stroke:#ddd;stroke-width:1px"/></g><g class="edgePaths"><path id="L_LS_Start_LS_Validate_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M259.688 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Start_LS_Validate_0" data-points="W3sieCI6MjU5LjY4NzUsInkiOjk0fSx7IngiOjI5Ny4xODc1LCJ5Ijo5NH0seyJ4IjozMzQuNjg3NSwieSI6OTR9XQ=="/><path id="L_LS_Validate_LS_HostZone_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M556.578 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Validate_LS_HostZone_0" data-points="W3sieCI6NTU2LjU3ODEyNSwieSI6OTR9LHsieCI6NTk0LjA3ODEyNSwieSI6OTR9LHsieCI6NjMxLjU3ODEyNSwieSI6OTR9XQ=="/><path id="L_LS_HostZone_LS_Halted_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M891.578 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_HostZone_LS_Halted_0" data-points="W3sieCI6ODkxLjU3ODEyNSwieSI6OTR9LHsieCI6OTI5LjA3ODEyNSwieSI6OTR9LHsieCI6OTY2LjU3ODEyNSwieSI6OTR9XQ=="/><path id="L_LS_Halted_LS_Rate_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M1218.078 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Halted_LS_Rate_0" data-points="W3sieCI6MTIxOC4wNzgxMjUsInkiOjk0fSx7IngiOjEyNTUuNTc4MTI1LCJ5Ijo5NH0seyJ4IjoxMjkzLjA3ODEyNSwieSI6OTR9XQ=="/><path id="L_LS_Rate_LS_Epoch_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M1656.156 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Rate_LS_Epoch_0" data-points="W3sieCI6MTY1Ni4xNTYyNSwieSI6OTR9LHsieCI6MTY5My42NTYyNSwieSI6OTR9LHsieCI6MTczMS4xNTYyNSwieSI6OTR9XQ=="/><path id="L_LS_Epoch_LS_Record_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M1981.219 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Epoch_LS_Record_0" data-points="W3sieCI6MTk4MS4yMTg3NSwieSI6OTR9LHsieCI6MjAxOC43MTg3NSwieSI6OTR9LHsieCI6MjA1Ni4yMTg3NSwieSI6OTR9XQ=="/><path id="L_LS_Record_LS_Balance_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M2312.594 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Record_LS_Balance_0" data-points="W3sieCI6MjMxMi41OTM3NSwieSI6OTR9LHsieCI6MjM1MC4wOTM3NSwieSI6OTR9LHsieCI6MjM4Ny41OTM3NSwieSI6OTR9XQ=="/><path id="L_LS_Balance_LS_Amount_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M2643.109 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Balance_LS_Amount_0" data-points="W3sieCI6MjY0My4xMDkzNzUsInkiOjk0fSx7IngiOjI2ODAuNjA5Mzc1LCJ5Ijo5NH0seyJ4IjoyNzE4LjEwOTM3NSwieSI6OTR9XQ=="/><path id="L_LS_Amount_LS_Success_0" marker-end="url(#mermaid-bviilg9z68_flowchart-v2-pointEnd)" d="M2978.109 94h71" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_LS_Amount_LS_Success_0" data-points="W3sieCI6Mjk3OC4xMDkzNzUsInkiOjk0fSx7IngiOjMwMTUuNjA5Mzc1LCJ5Ijo5NH0seyJ4IjozMDUzLjEwOTM3NSwieSI6OTR9XQ=="/></g><g class="nodes"><g id="flowchart-LS_Start-0" class="node default"><path d="M45.5 67h214.188v54H45.5z" class="basic label-container"/><rect class="label" transform="translate(75.5 82)"/></g><g id="flowchart-LS_Validate-2" class="node default"><path d="M334.688 55h221.89v78h-221.89z" class="basic label-container"/><rect class="label" transform="translate(364.688 70)"/></g><g id="flowchart-LS_HostZone-4" class="node default"><path d="M631.578 43h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(661.578 58)"/></g><g id="flowchart-LS_Halted-6" class="node default"><path d="M966.578 55h251.5v78h-251.5z" class="basic label-container"/><rect class="label" transform="translate(996.578 70)"/></g><g id="flowchart-LS_Rate-8" class="node default"><path d="M1293.078 43h363.078v102h-363.078z" class="basic label-container"/><rect class="label" transform="translate(1323.078 58)"/></g><g id="flowchart-LS_Epoch-10" class="node default"><path d="M1731.157 55h250.063v78h-250.063z" class="basic label-container"/><rect class="label" transform="translate(1761.156 70)"/></g><g id="flowchart-LS_Record-12" class="node default"><path d="M2056.218 55h256.375v78h-256.375z" class="basic label-container"/><rect class="label" transform="translate(2086.219 70)"/></g><g id="flowchart-LS_Balance-14" class="node default"><path d="M2387.594 55h255.516v78h-255.516z" class="basic label-container"/><rect class="label" transform="translate(2417.594 70)"/></g><g id="flowchart-LS_Amount-16" class="node default"><path d="M2718.11 43h260v102h-260z" class="basic label-container"/><rect class="label" transform="translate(2748.11 58)"/></g><g id="flowchart-LS_Success-18" class="node default"><path d="M3053.11 67h120.984v54H3053.11z" class="basic label-container"/><rect class="label" transform="translate(3083.11 82)"/></g></g></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### Table: All Stakeibc Error Types

| Code | Constant | Message | Common Causes |
| --- | --- | --- | --- |
| 1501 | `ErrInvalidVersion` | "invalid version" | Version mismatch in IBC packets |
| 1502 | `ErrInvalidToken` | "invalid token denom" | Non-IBC token, wrong denom format |
| 1503 | `ErrInvalidHostZone` | "host zone not registered" | Host zone lookup by name fails |
| 1504 | `ErrICAStake` | "ICA stake failed" | ICA delegation transaction error |
| 1505 | `ErrEpochNotFound` | "epoch not found" | Missing STRIDE\_EPOCH or DAY\_EPOCH |
| 1506 | `ErrRecordNotFound` | "record not found" | Deposit/redemption record missing |
| 1507 | `ErrInvalidAmount` | "invalid amount" | Negative or zero amount |
| 1508 | `ErrValidatorAlreadyExists` | "validator already exists" | Duplicate validator address/name |
| 1509 | `ErrNoValidatorWeights` | "no non-zero validator weights" | All validators have zero weight |
| 1510 | `ErrValidatorNotFound` | "validator not found" | Validator not in host zone list |
| 1511 | `ErrWeightsNotDifferent` | "validator weights haven't changed" | Weight update has no effect |
| 1512 | `ErrValidatorDelegationChg` | "can't change delegation on validator" | Validator delegation in progress |
| 1513 | `ErrAcctNotScopedForFunc` | "this account can't call this function" | Unauthorized account |
| 1514 | `ErrInsufficientFunds` | "balance is insufficient" | User balance < liquid stake amount |
| 1515 | `ErrInvalidUserRedemptionRecord` | "user redemption record error" | Redemption record validation fails |
| 1516 | `ErrRequiredFieldEmpty` | "required field is missing" | Missing required message field |
| 1517 | `ErrInvalidNumValidator` | "invalid number of validators" | Too many/few validators |
| 1518 | `ErrValidatorNotRemoved` | "validator not removed" | Validator deletion failed |
| 1519 | `ErrHostZoneNotFound` | "host zone not found" | Host zone by chain ID not found |
| 1520 | `ErrOutsideIcqWindow` | "outside time window that accepts icqs" | ICQ submitted at wrong time |
| 1521 | `ErrParamNotFound` | "param not found" | Module parameter not set |
| 1522 | `ErrUnmarshalFailure` | "unable to unmarshal data structure" | Protobuf unmarshal error |
| 1523 | `ErrMarshalFailure` | "unable to marshal data structure" | Protobuf marshal error |
| 1524 | `ErrInvalidPacketCompletionTime` | "invalid packet completion time" | IBC packet timeout invalid |
| 1525 | `ErrIntCast` | "unable to cast to safe cast int" | Safe integer conversion failed |
| 1526 | `ErrFeeAccountNotRegistered` | "fee account is not registered" | Fee ICA account missing |
| 1527 | `ErrRedemptionRateOutsideSafetyBounds` | "redemption rate outside safety bounds" | Rate exceeds min/max bounds |
| 1528 | `ErrTxMsgDataInvalid` | "TxMsgData invalid" | ICA callback data invalid |
| 1529 | `ErrFailedToRegisterHostZone` | "failed to register host zone" | Host zone registration error |
| 1530 | `ErrInvalidInterchainAccountAddress` | "invalid interchain account address" | ICA address format invalid |
| 1531 | `ErrICAAccountNotFound` | "ICA account not found on host zone" | Required ICA not registered |
| 1532 | `ErrICATxFailed` | "failed to submit ICA transaction" | ICA tx submission error |
| 1533 | `ErrICQFailed` | "failed to submit ICQ" | ICQ submission error |
| 1534 | `ErrDivisionByZero` | "division by zero" | Zero denominator in calculation |
| 1535 | `ErrSlashExceedsSafetyThreshold` | "slash is greater than safety threshold" | Validator slash too large |
| 1536 | `ErrInvalidEpoch` | "invalid epoch tracker" | Epoch tracker malformed |
| 1538 | `ErrNoValidatorAmts` | "could not fetch validator amts" | Validator amount calculation failed |
| 1539 | `ErrMaxNumValidators` | "max number of validators reached" | Validator limit exceeded |
| 1540 | `ErrUndelegationAmount` | "Undelegation amount is greater than stakedBal" | Undelegation > delegation |
| 1541 | `ErrRewardCollectorAccountNotFound` | "Reward Collector account not found" | Reward account missing |
| 1542 | `ErrHaltedHostZone` | "Halted host zone found" | Host zone is halted |
| 1543 | `ErrInsufficientLiquidStake` | "Liquid staked amount is too small" | Would mint 0 stTokens |
| 1544 | `ErrStTokenNotFound` | "denom not found in stToken list" | stToken denom not recognized |
| 1545 | `ErrInvalidLSMToken` | "Invalid LSM token" | LSM token format invalid |
| 1546 | `ErrValidatorWasSlashed` | "Validator was slashed" | Validator slash detected |
| 1547 | `ErrValidatorSharesToTokensRateNotKnown` | "Validator sharesToTokens rate not known" | Rate not yet queried |
| 1548 | `ErrInvalidValidatorDelegationUpdates` | "Invalid validator delegation updates" | Delegation update validation failed |
| 1549 | `ErrLSMLiquidStakeDisabledForHostZone` | "LSM liquid stake is disabled for host zone" | LSM not enabled on host zone |
| 1550 | `ErrUnableToRemoveValidator` | "Unable to remove validator" | Validator has non-zero delegation |
| 1551 | `ErrInvalidBounds` | "Invalid safety bounds - inner bounds must be within outer bounds" | Inner bounds exceed outer bounds |
| 1552 | `ErrCalibrationThresholdExceeded` | "Calibration threshold exceeded" | Delegation calibration out of range |
| 1553 | `ErrHostZoneNotHalted` | "host zone is not halted" | Expected halted host zone |
| 1554 | `ErrFailedToLiquidStake` | "Failed to liquid stake" | General liquid stake failure |
| 1555 | `ErrUnableToRedeemStake` | "Failed to redeem stake" | General redemption failure |
| 1556 | `ErrInvalidDenom` | "Invalid denom" | Denomination format invalid |
| 1557 | `ErrTradeRouteAlreadyExists` | "Trade route already exists" | Duplicate trade route key |
| 1558 | `ErrClientStateNotTendermint` | "Client state not tendermint" | IBC client not Tendermint |
| 1559 | `ErrTradeRouteNotFound` | "trade route not found" | Trade route lookup failed |
| 1560 | `ErrValidatorExceedsWeightCap` | "validator exceeds weight cap" | Validator weight > 10% of total |
| 1561 | `ErrFeeSplitInvariantFailed` | "failed to calculate fee split" | Fee calculation invariant broken |
| 1562 | `ErrFailedToRegisterRebate` | "failed to register rebate" | Rebate registration error |
| 1563 | `ErrInvalidDelegationsInProgress` | "invalid delegation changes in progress" | Invalid delegation state |
| 1564 | `ErrInvalidUndelegationsInProgress` | "invalid undelegation changes in progress" | Invalid undelegation state |
| 1565 | `ErrRedemptionsDisabled` | "redemptions disabled" | Host zone redemptions disabled |

**Sources:** [x/stakeibc/types/errors.go8-73](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/types/errors.go#L8-L73)

## Error Handling Patterns

### Error Wrapping

Errors are typically wrapped with additional context using `errorsmod.Wrapf`:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-hsriaf5uuwj" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-hsriaf5uuwj .edge-thickness-normal{stroke-width:1px}#mermaid-hsriaf5uuwj .edge-pattern-solid{stroke-dasharray:0}#mermaid-hsriaf5uuwj .marker{fill:#999;stroke:#999}#mermaid-hsriaf5uuwj .marker.cross{stroke:#999}#mermaid-hsriaf5uuwj .label,#mermaid-hsriaf5uuwj svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-hsriaf5uuwj svg{font-size:16px}#mermaid-hsriaf5uuwj .label{color:#333}#mermaid-hsriaf5uuwj .node circle,#mermaid-hsriaf5uuwj .node path,#mermaid-hsriaf5uuwj .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-hsriaf5uuwj .node .label{text-align:center}#mermaid-hsriaf5uuwj .flowchart-link{stroke:#999;fill:none}#mermaid-hsriaf5uuwj :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-hsriaf5uuwj_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hsriaf5uuwj_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hsriaf5uuwj_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hsriaf5uuwj_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-hsriaf5uuwj_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-hsriaf5uuwj_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_BaseError_Wrap_0" marker-end="url(#mermaid-hsriaf5uuwj_flowchart-v2-pointEnd)" d="M240.188 47h5.546c5.547 0 16.641 0 37.76 16.351s52.263 49.051 67.836 65.402l15.572 16.35" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_BaseError_Wrap_0" data-points="W3sieCI6MjQwLjE4NzUsInkiOjQ3fSx7IngiOjI3My40Njg3NSwieSI6NDd9LHsieCI6MzY5LjY2MDQwMDM5MDYyNSwieSI6MTQ4fV0="/><path id="L_ContextMsg_Wrap_0" marker-end="url(#mermaid-hsriaf5uuwj_flowchart-v2-pointEnd)" d="M248.469 175h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ContextMsg_Wrap_0" data-points="W3sieCI6MjQ4LjQ2ODc1LCJ5IjoxNzV9LHsieCI6MjczLjQ2ODc1LCJ5IjoxNzV9LHsieCI6Mjk4LjQ2ODc1LCJ5IjoxNzV9XQ=="/><path id="L_Params_Wrap_0" marker-end="url(#mermaid-hsriaf5uuwj_flowchart-v2-pointEnd)" d="M199.578 303h12.315c12.315 0 36.946 0 64.833-16.351s59.031-49.051 74.604-65.402l15.572-16.35" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Params_Wrap_0" data-points="W3sieCI6MTk5LjU3ODEyNSwieSI6MzAzfSx7IngiOjI3My40Njg3NSwieSI6MzAzfSx7IngiOjM2OS42NjA0MDAzOTA2MjUsInkiOjIwMn1d"/><path id="L_Wrap_FinalError_0" marker-end="url(#mermaid-hsriaf5uuwj_flowchart-v2-pointEnd)" d="M492.281 175h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_Wrap_FinalError_0" data-points="W3sieCI6NDkyLjI4MTI1LCJ5IjoxNzV9LHsieCI6NTE3LjI4MTI1LCJ5IjoxNzV9LHsieCI6NTQyLjI4MTI1LCJ5IjoxNzV9XQ=="/></g><g class="nodes"><g id="flowchart-BaseError-0" class="node default"><path d="M16.281 8h223.906v78H16.281z" class="basic label-container"/><rect class="label" transform="translate(46.281 23)"/></g><g id="flowchart-Wrap-1" class="node default"><path d="M298.469 148h193.813v54H298.469z" class="basic label-container"/><rect class="label" transform="translate(328.469 163)"/></g><g id="flowchart-ContextMsg-2" class="node default"><path d="M8 136h240.47v78H8z" class="basic label-container"/><rect class="label" transform="translate(38 151)"/></g><g id="flowchart-Params-3" class="node default"><path d="M56.89 264h142.688v78H56.89z" class="basic label-container"/><rect class="label" transform="translate(86.89 279)"/></g><g id="flowchart-FinalError-4" class="node default"><path d="M542.281 112h260v126h-260z" class="basic label-container"/><rect class="label" transform="translate(572.281 127)"/></g></g></g></svg>
</div>

**Example Pattern:**

- [x/stakeibc/keeper/host\_zone.go48-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L48-L49) - Wrapping `ErrHostZoneNotFound` with chain ID
- [x/stakeibc/keeper/msg\_server.go228-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L228-L229) - Wrapping `ErrInvalidToken` with denom details

**Sources:** [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54) [x/stakeibc/keeper/msg\_server.go226-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L226-L234)

### Validation Flow

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-sft7t4y3mpm" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-sft7t4y3mpm .edge-thickness-normal{stroke-width:1px}#mermaid-sft7t4y3mpm .edge-pattern-solid{stroke-dasharray:0}#mermaid-sft7t4y3mpm .marker{fill:#999;stroke:#999}#mermaid-sft7t4y3mpm .marker.cross{stroke:#999}#mermaid-sft7t4y3mpm .label,#mermaid-sft7t4y3mpm svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-sft7t4y3mpm svg{font-size:16px}#mermaid-sft7t4y3mpm .label{color:#333}#mermaid-sft7t4y3mpm .node circle,#mermaid-sft7t4y3mpm .node path,#mermaid-sft7t4y3mpm .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-sft7t4y3mpm .node .label{text-align:center}#mermaid-sft7t4y3mpm .flowchart-link{stroke:#999;fill:none}#mermaid-sft7t4y3mpm :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-sft7t4y3mpm_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-sft7t4y3mpm_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-sft7t4y3mpm_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-sft7t4y3mpm_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-sft7t4y3mpm_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-sft7t4y3mpm_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_MsgReceived_ValidateBasic_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="M572.758 62v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgReceived_ValidateBasic_0" data-points="W3sieCI6NTcyLjc1NzgxMjUsInkiOjYyfSx7IngiOjU3Mi43NTc4MTI1LCJ5Ijo4N30seyJ4Ijo1NzIuNzU3ODEyNSwieSI6MTEyfV0="/><path id="L_ValidateBasic_MsgServer_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m507.91 214-7.841 6.167c-7.841 6.166-23.524 18.5-31.365 30.166S460.863 273 460.863 278.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateBasic_MsgServer_0" data-points="W3sieCI6NTA3LjkwOTg0NTUyNTU2ODIsInkiOjIxNH0seyJ4Ijo0NjAuODYzMjgxMjUsInkiOjI1MX0seyJ4Ijo0NjAuODYzMjgxMjUsInkiOjI4OH1d"/><path id="L_ValidateBasic_Return1_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m637.606 214 7.841 6.167c7.841 6.166 23.523 18.5 31.364 30.166s7.841 22.667 7.841 28.167v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateBasic_Return1_0" data-points="W3sieCI6NjM3LjYwNTc3OTQ3NDQzMTgsInkiOjIxNH0seyJ4Ijo2ODQuNjUyMzQzNzUsInkiOjI1MX0seyJ4Ijo2ODQuNjUyMzQzNzUsInkiOjI4OH1d"/><path id="L_MsgServer_GetHostZone_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="M460.863 342v46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgServer_GetHostZone_0" data-points="W3sieCI6NDYwLjg2MzI4MTI1LCJ5IjozNDJ9LHsieCI6NDYwLjg2MzI4MTI1LCJ5IjozNjd9LHsieCI6NDYwLjg2MzI4MTI1LCJ5IjozOTJ9XQ=="/><path id="L_GetHostZone_Return2_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m526.639 494 7.954 6.167c7.953 6.166 23.86 18.5 31.813 32.166C574.359 546 574.359 561 574.359 568.5v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetHostZone_Return2_0" data-points="W3sieCI6NTI2LjYzOTQyNjQ5MTQ3NzMsInkiOjQ5NH0seyJ4Ijo1NzQuMzU5Mzc1LCJ5Ijo1MzF9LHsieCI6NTc0LjM1OTM3NSwieSI6NTgwfV0="/><path id="L_GetHostZone_CheckBalance_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m395.087 494-7.953 6.167c-7.954 6.166-23.86 18.5-31.813 30.166C347.367 542 347.367 553 347.367 558.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_GetHostZone_CheckBalance_0" data-points="W3sieCI6Mzk1LjA4NzEzNjAwODUyMjc1LCJ5Ijo0OTR9LHsieCI6MzQ3LjM2NzE4NzUsInkiOjUzMX0seyJ4IjozNDcuMzY3MTg3NSwieSI6NTY4fV0="/><path id="L_CheckBalance_Return3_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m425.229 646 12.311 6.167c12.312 6.166 36.935 18.5 49.246 32.166C499.098 698 499.098 713 499.098 720.5v7.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckBalance_Return3_0" data-points="W3sieCI6NDI1LjIyODg3NTQxMTE4NDIsInkiOjY0Nn0seyJ4Ijo0OTkuMDk3NjU2MjUsInkiOjY4M30seyJ4Ijo0OTkuMDk3NjU2MjUsInkiOjczMn1d"/><path id="L_CheckBalance_CheckRate_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m269.505 646-12.311 6.167c-12.311 6.166-36.934 18.5-49.246 30.166C195.637 694 195.637 705 195.637 710.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckBalance_CheckRate_0" data-points="W3sieCI6MjY5LjUwNTQ5OTU4ODgxNTgsInkiOjY0Nn0seyJ4IjoxOTUuNjM2NzE4NzUsInkiOjY4M30seyJ4IjoxOTUuNjM2NzE4NzUsInkiOjcyMH1d"/><path id="L_CheckRate_Return4_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m137.331 798-9.219 6.167c-9.219 6.166-27.658 18.5-36.877 30.166S82.016 857 82.016 862.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckRate_Return4_0" data-points="W3sieCI6MTM3LjMzMTE1NzQ4MzU1MjYzLCJ5Ijo3OTh9LHsieCI6ODIuMDE1NjI1LCJ5Ijo4MzV9LHsieCI6ODIuMDE1NjI1LCJ5Ijo4NzJ9XQ=="/><path id="L_CheckRate_Execute_0" marker-end="url(#mermaid-sft7t4y3mpm_flowchart-v2-pointEnd)" d="m253.942 798 9.22 6.167c9.219 6.166 27.657 18.5 36.877 30.166C309.258 846 309.258 857 309.258 862.5v5.5" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CheckRate_Execute_0" data-points="W3sieCI6MjUzLjk0MjI4MDAxNjQ0NzM3LCJ5Ijo3OTh9LHsieCI6MzA5LjI1NzgxMjUsInkiOjgzNX0seyJ4IjozMDkuMjU3ODEyNSwieSI6ODcyfV0="/></g><g class="nodes"><g id="flowchart-MsgReceived-0" class="node default"><path d="M474.922 8h195.672v54H474.922z" class="basic label-container"/><rect class="label" transform="translate(504.922 23)"/></g><g id="flowchart-ValidateBasic-1" class="node default"><path d="M459.563 112h226.39v102h-226.39z" class="basic label-container"/><rect class="label" transform="translate(489.563 127)"/></g><g id="flowchart-MsgServer-2" class="node default"><path d="M361.09 288h199.547v54H361.09z" class="basic label-container"/><rect class="label" transform="translate(391.09 303)"/></g><g id="flowchart-GetHostZone-3" class="node default"><path d="M348.91 392h223.906v102H348.91z" class="basic label-container"/><rect class="label" transform="translate(378.91 407)"/></g><g id="flowchart-CheckBalance-4" class="node default"><path d="M244.39 568h205.953v78H244.39z" class="basic label-container"/><rect class="label" transform="translate(274.39 583)"/></g><g id="flowchart-CheckRate-5" class="node default"><path d="M16.192 720h358.89v78H16.193z" class="basic label-container"/><rect class="label" transform="translate(46.191 735)"/></g><g id="flowchart-Execute-6" class="node default"><path d="M206.03 872h206.454v54H206.03z" class="basic label-container"/><rect class="label" transform="translate(236.031 887)"/></g><g id="flowchart-Return1-12" class="node default"><path d="M610.636 288h148.031v54h-148.03z" class="basic label-container"/><rect class="label" transform="translate(640.637 303)"/></g><g id="flowchart-Return2-16" class="node default"><path d="M500.343 580h148.031v54h-148.03z" class="basic label-container"/><rect class="label" transform="translate(530.344 595)"/></g><g id="flowchart-Return3-20" class="node default"><path d="M425.082 732h148.03v54h-148.03z" class="basic label-container"/><rect class="label" transform="translate(455.082 747)"/></g><g id="flowchart-Return4-24" class="node default"><path d="M8 872h148.03v54H8z" class="basic label-container"/><rect class="label" transform="translate(38 887)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307) [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54)

### CLI Error Messages

Errors propagate to CLI with full context:

<div class="deepwiki-diagram">
<svg xmlns="http://www.w3.org/2000/svg" id="mermaid-fywpcggx6bi" aria-roledescription="flowchart-v2" class="flowchart" style="font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica;font-size:16px;fill:#333;max-width:100%;touch-action:none;user-select:none;cursor:grab;min-height:fit-content;max-height:100%"><style>@keyframes edge-animation-frame{0%{stroke-dashoffset:0}}@keyframes dash{to{stroke-dashoffset:0}}#mermaid-fywpcggx6bi .edge-thickness-normal{stroke-width:1px}#mermaid-fywpcggx6bi .edge-pattern-solid{stroke-dasharray:0}#mermaid-fywpcggx6bi .marker{fill:#999;stroke:#999}#mermaid-fywpcggx6bi .marker.cross{stroke:#999}#mermaid-fywpcggx6bi .label,#mermaid-fywpcggx6bi svg{font-family:ui-sans-serif,-apple-system,system-ui,Segoe UI,Helvetica}#mermaid-fywpcggx6bi svg{font-size:16px}#mermaid-fywpcggx6bi .label{color:#333}#mermaid-fywpcggx6bi .node circle,#mermaid-fywpcggx6bi .node path,#mermaid-fywpcggx6bi .node rect{fill:#fff;stroke:#ddd;stroke-width:1px}#mermaid-fywpcggx6bi .node .label{text-align:center}#mermaid-fywpcggx6bi .flowchart-link{stroke:#999;fill:none}#mermaid-fywpcggx6bi :root{--mermaid-font-family:&quot;trebuchet ms&quot;,verdana,arial,sans-serif}</style><marker id="mermaid-fywpcggx6bi_flowchart-v2-pointEnd" class="marker flowchart-v2" orient="auto"><path d="m0 0 10 5-10 5z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fywpcggx6bi_flowchart-v2-pointStart" class="marker flowchart-v2" orient="auto"><path d="m0 5 10 5V0z" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fywpcggx6bi_flowchart-v2-circleEnd" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fywpcggx6bi_flowchart-v2-circleStart" class="marker flowchart-v2" orient="auto"><circle cx="5" cy="5" r="5" class="arrowMarkerPath" style="stroke-width:1;stroke-dasharray:1,0"/></marker><marker id="mermaid-fywpcggx6bi_flowchart-v2-crossEnd" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><marker id="mermaid-fywpcggx6bi_flowchart-v2-crossStart" class="marker cross flowchart-v2" orient="auto"><path d="m1 1 9 9m0-9-9 9" class="arrowMarkerPath" style="stroke-width:2;stroke-dasharray:1,0"/></marker><g class="root"><g class="edgePaths"><path id="L_CLI_MsgConstruction_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="M268 79h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_CLI_MsgConstruction_0" data-points="W3sieCI6MjY4LCJ5Ijo3OX0seyJ4IjoyOTMsInkiOjc5fSx7IngiOjMxOCwieSI6Nzl9XQ=="/><path id="L_MsgConstruction_Response_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m540.001 40 9.439-3.333c9.439-3.334 28.316-10 70.921-13.334S729.299 20 790.551 20h593.254c53.64 0 107.281 0 148.944 7.693 41.664 7.693 71.35 23.08 86.193 30.773l14.843 7.693" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgConstruction_Response_0" data-points="W3sieCI6NTQwLjAwMTQ1NjU2Nzc5NjYsInkiOjQwfSx7IngiOjU5Ni42MzI4MTI1LCJ5IjoyMH0seyJ4Ijo3OTUuNjMyODEyNSwieSI6MjB9LHsieCI6OTY0LjE0MDYyNSwieSI6MjB9LHsieCI6MTA3OC4yNjU2MjUsInkiOjIwfSx7IngiOjEyMjIuODgyODEyNSwieSI6MjB9LHsieCI6MTM4My44MDQ2ODc1LCJ5IjoyMH0seyJ4IjoxNTQ0LjcyNjU2MjUsInkiOjIwfSx7IngiOjE2MzcuMzM2NTYyNSwieSI6Njh9XQ=="/><path id="L_MsgConstruction_TxBroadcast_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m541.141 107.717 9.248 2.38c9.249 2.381 27.746 7.142 45.577 9.522S630.961 122 639.543 122h8.582" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgConstruction_TxBroadcast_0" data-points="W3sieCI6NTQxLjE0MDYyNSwieSI6MTA3LjcxNjkzNzg5NzQ5MzQ1fSx7IngiOjU5Ni42MzI4MTI1LCJ5IjoxMjJ9LHsieCI6NjUyLjEyNSwieSI6MTIyfV0="/><path id="L_TxBroadcast_ValidateBasic_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="M939.141 122h46" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_TxBroadcast_ValidateBasic_0" data-points="W3sieCI6OTM5LjE0MDYyNSwieSI6MTIyfSx7IngiOjk2NC4xNDA2MjUsInkiOjEyMn0seyJ4Ijo5ODkuMTQwNjI1LCJ5IjoxMjJ9XQ=="/><path id="L_ValidateBasic_Response_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m1167.391 95.5 9.248-2.75c9.249-2.75 27.746-8.25 63.815-11s89.71-2.75 143.351-2.75c53.64 0 107.281 0 142.687.949 35.407.95 52.579 2.848 61.165 3.798l8.586.949" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateBasic_Response_0" data-points="W3sieCI6MTE2Ny4zOTA2MjUsInkiOjk1LjQ5OTg2NDk0NTE2NzczfSx7IngiOjEyMjIuODgyODEyNSwieSI6Nzl9LHsieCI6MTM4My44MDQ2ODc1LCJ5Ijo3OX0seyJ4IjoxNTQ0LjcyNjU2MjUsInkiOjc5fSx7IngiOjE2MDAuMjE4NzUsInkiOjg1LjEzNTgzODQ2MjM2OTA4fV0="/><path id="L_ValidateBasic_MsgServer_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m1167.391 148.5 9.248 2.75c9.249 2.75 27.746 8.25 45.577 11s34.995 2.75 43.577 2.75h8.582" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_ValidateBasic_MsgServer_0" data-points="W3sieCI6MTE2Ny4zOTA2MjUsInkiOjE0OC41MDAxMzUwNTQ4MzIyN30seyJ4IjoxMjIyLjg4MjgxMjUsInkiOjE2NX0seyJ4IjoxMjc4LjM3NSwieSI6MTY1fV0="/><path id="L_MsgServer_Response_0" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m1489.234 147.311 9.249-1.552c9.249-1.552 27.746-4.655 45.605-8.766s35.077-9.227 43.687-11.785l8.609-2.559" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgServer_Response_0" data-points="W3sieCI6MTQ4OS4yMzQzNzUsInkiOjE0Ny4zMTA2NjEyMjkyNDU1N30seyJ4IjoxNTQ0LjcyNjU2MjUsInkiOjEzOH0seyJ4IjoxNjAwLjIxODc1LCJ5IjoxMjEuNTA5OTM0MTMyMzgzMTF9XQ=="/><path id="L_MsgServer_Response_2" marker-end="url(#mermaid-fywpcggx6bi_flowchart-v2-pointEnd)" d="m1489.234 179.414 9.249 1.264c9.249 1.264 27.746 3.793 53.472-5.418 25.725-9.211 58.678-30.163 75.155-40.638l16.477-10.476" class="edge-thickness-normal edge-pattern-solid edge-thickness-normal edge-pattern-solid flowchart-link" data-edge="true" data-et="edge" data-id="L_MsgServer_Response_2" data-points="W3sieCI6MTQ4OS4yMzQzNzUsInkiOjE3OS40MTM1MzUyOTQ2ODg4fSx7IngiOjE1NDQuNzI2NTYyNSwieSI6MTg3fSx7IngiOjE2NDYuOTYyNDY2MDMyNjA4NywieSI6MTIyfV0="/></g><g class="nodes"><g id="flowchart-CLI-0" class="node default"><path d="M8 28h260v102H8z" class="basic label-container"/><rect class="label" transform="translate(38 43)"/></g><g id="flowchart-MsgConstruction-1" class="node default"><path d="M318 40h223.141v78h-223.14z" class="basic label-container"/><rect class="label" transform="translate(348 55)"/></g><g id="flowchart-TxBroadcast-2" class="node default"><path d="M652.125 95H939.14v54H652.125z" class="basic label-container"/><rect class="label" transform="translate(682.125 110)"/></g><g id="flowchart-ValidateBasic-3" class="node default"><path d="M989.14 83h178.25v78H989.14z" class="basic label-container"/><rect class="label" transform="translate(1019.14 98)"/></g><g id="flowchart-MsgServer-4" class="node default"><path d="M1278.375 126h210.859v78h-210.86z" class="basic label-container"/><rect class="label" transform="translate(1308.375 141)"/></g><g id="flowchart-Response-5" class="node default"><path d="M1600.219 68h178.422v54h-178.422z" class="basic label-container"/><rect class="label" transform="translate(1630.219 83)"/></g></g></g></svg>
</div>

**Sources:** [x/stakeibc/client/cli/tx.go64-96](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/client/cli/tx.go#L64-L96)

## Common Error Scenarios

### Liquid Stake Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrInvalidToken (1502)` | Token denom not IBC format | Transfer native tokens via IBC first |
| `ErrHostZoneNotFound (1519)` | Host zone doesn't exist | Check `strided query stakeibc list-host-zone` |
| `ErrHaltedHostZone (1542)` | Host zone halted | Wait for admin to resume or governance action |
| `ErrInsufficientFunds (1514)` | Balance < amount | Check balance with `strided query bank balances` |
| `ErrInsufficientLiquidStake (1543)` | Amount too small (would mint 0 stTokens) | Increase liquid stake amount |
| `ErrRedemptionRateOutsideSafetyBounds (1527)` | Redemption rate unsafe | System automatically halts, wait for resolution |

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307)

### LSM Liquid Stake Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrInvalidLSMToken (1545)` | LSM token format invalid | Verify LSM token denomination format |
| `ErrLSMLiquidStakeDisabledForHostZone (1549)` | Host zone has `lsm_liquid_stake_enabled=false` | Use regular liquid stake instead |
| `ErrValidatorWasSlashed (1546)` | Validator slash detected | System prevents accepting slashed tokens |
| `ErrValidatorSharesToTokensRateNotKnown (1547)` | Rate not yet queried | Transaction pends until ICQ completes |

**Sources:** [x/stakeibc/keeper/msg\_server.go332-405](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L332-L405)

### Redemption Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrUnableToRedeemStake (1555)` | Redemption operation failed | Check logs for specific cause |
| `ErrRedemptionsDisabled (1565)` | `redemptions_enabled=false` on host zone | Wait for feature enablement |
| `ErrStTokenNotFound (1544)` | stToken denom not recognized | Verify stToken denomination |
| `ErrInsufficientFunds (1514)` | Insufficient stToken balance | Check stToken balance |

**Sources:** [x/stakeibc/keeper/msg\_server.go309-312](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L309-L312)

### Validator Management Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrValidatorAlreadyExists (1508)` | Adding duplicate validator | Check existing validators first |
| `ErrValidatorNotFound (1510)` | Operating on non-existent validator | Verify validator address |
| `ErrNoValidatorWeights (1509)` | All validators have weight 0 | Assign non-zero weights |
| `ErrValidatorExceedsWeightCap (1560)` | Validator weight > 10% of total | Redistribute weights |
| `ErrUnableToRemoveValidator (1550)` | Validator has non-zero delegation | Undelegate first, then remove |
| `ErrMaxNumValidators (1539)` | Too many validators | Remove validators before adding |

**Sources:** [x/stakeibc/keeper/msg\_server.go87-152](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L87-L152)

### ICA/ICQ Operation Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrICAAccountNotFound (1531)` | Required ICA not registered | Register ICA via restore command |
| `ErrICATxFailed (1532)` | ICA transaction submission failed | Check IBC connection and channel |
| `ErrICQFailed (1533)` | ICQ submission failed | Verify ICQ relayer is running |
| `ErrOutsideIcqWindow (1520)` | ICQ submitted at wrong time | Wait for appropriate epoch |

**Sources:** [x/stakeibc/keeper/msg\_server.go164-209](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L164-L209)

### Host Zone Registration Failures

| Error | Scenario | Resolution |
| --- | --- | --- |
| `ErrFailedToRegisterHostZone (1529)` | Host zone registration failed | Check all required fields |
| `ErrInvalidInterchainAccountAddress (1530)` | ICA address format invalid | Verify bech32 format |
| `ErrInvalidBounds (1551)` | Inner bounds exceed outer bounds | Adjust redemption rate bounds |
| `ErrClientStateNotTendermint (1558)` | IBC client not Tendermint | Use Tendermint-based chain |

**Sources:** [x/stakeibc/keeper/msg\_server.go40-43](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L40-L43)

### Safety Bound Violations

When redemption rates violate safety bounds:

1. Host zone is automatically halted (`Halted = true`)
2. `ErrHaltedHostZone (1542)` prevents new liquid stakes
3. `ErrRedemptionRateOutsideSafetyBounds (1527)` indicates the specific violation
4. Admin must investigate root cause before resuming

**Recovery Steps:**

- Update inner bounds: `strided tx stakeibc set-redemption-rate-bounds`
- Resume host zone: `strided tx stakeibc resume-host-zone`

**Sources:** [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54) [x/stakeibc/keeper/msg\_server.go232-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L232-L234) [x/stakeibc/keeper/msg\_server.go247-250](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L247-L250)
