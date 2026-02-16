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

**Example Pattern:**

- [x/stakeibc/keeper/host\_zone.go48-49](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L48-L49) - Wrapping `ErrHostZoneNotFound` with chain ID
- [x/stakeibc/keeper/msg\_server.go228-229](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L228-L229) - Wrapping `ErrInvalidToken` with denom details

**Sources:** [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54) [x/stakeibc/keeper/msg\_server.go226-234](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L226-L234)

### Validation Flow

**Sources:** [x/stakeibc/keeper/msg\_server.go222-307](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/msg_server.go#L222-L307) [x/stakeibc/keeper/host\_zone.go45-54](https://github.com/moonyandfriends/stride/blob/fec6f9e4/x/stakeibc/keeper/host_zone.go#L45-L54)

### CLI Error Messages

Errors propagate to CLI with full context:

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
