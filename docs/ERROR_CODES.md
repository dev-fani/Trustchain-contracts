# Error Codes

## Settlement Contract (`SettlementError`)

| Code | Variant | Description |
|------|---------|-------------|
| 1 | `SwapNotImplemented` | Swap functionality is not implemented. |
| 2 | `InvalidSwapAmount` | Swap amount is invalid. |
| 3 | `InvalidSwapToken` | Swap token is invalid. |
| 4 | `SwapExpired` | Swap has expired. |
| 5 | `SwapNotAuthorized` | Caller is not authorized to perform the swap. |
| 6 | `InvalidSwapRouter` | Swap router address is invalid. |
| 7 | `SwapRouterNotSet` | Swap router has not been configured. |
| 8 | `InvalidPreferenceToken` | Preference token is invalid. |
| 9 | `SwapAlreadySettled` | Swap has already been settled (replay detected). |
| 10 | `PreferenceMismatch` | Swap preference does not match the settlement preference. |
| 11 | `InvalidSwapRecipient` | Swap recipient address is invalid. |
