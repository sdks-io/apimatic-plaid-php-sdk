
# Sandbox Bank Transfer Simulate Request

Defines the request schema for `/sandbox/bank_transfer/simulate`

*This model accepts additional fields of type array.*

## Structure

`SandboxBankTransferSimulateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `bankTransferId` | `string` | Required | Plaid’s unique identifier for a bank transfer. | getBankTransferId(): string | setBankTransferId(string bankTransferId): void |
| `eventType` | `string` | Required | The asynchronous event to be simulated. May be: `posted`, `failed`, or `reversed`.<br><br>An error will be returned if the event type is incompatible with the current transfer status. Compatible status --> event type transitions include:<br><br>`pending` --> `failed`<br><br>`pending` --> `posted`<br><br>`posted` --> `reversed` | getEventType(): string | setEventType(string eventType): void |
| `failureReason` | [`?BankTransferFailure`](../../doc/models/bank-transfer-failure.md) | Optional | The failure reason if the type of this transfer is `"failed"` or `"reversed"`. Null value otherwise. | getFailureReason(): ?BankTransferFailure | setFailureReason(?BankTransferFailure failureReason): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id0",
  "secret": "secret4",
  "bank_transfer_id": "bank_transfer_id4",
  "event_type": "event_type8",
  "failure_reason": {
    "ach_return_code": "ach_return_code6",
    "description": "description0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

