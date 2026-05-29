
# Bank Transfer Cancel Request

Defines the request schema for `/bank_transfer/cancel`

*This model accepts additional fields of type array.*

## Structure

`BankTransferCancelRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `bankTransferId` | `string` | Required | Plaid’s unique identifier for a bank transfer. | getBankTransferId(): string | setBankTransferId(string bankTransferId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id8",
  "secret": "secret8",
  "bank_transfer_id": "bank_transfer_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

