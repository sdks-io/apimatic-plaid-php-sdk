
# Signal Return Report Request

SignalReturnReportRequest defines the request schema for `/signal/return/report`

*This model accepts additional fields of type array.*

## Structure

`SignalReturnReportRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `clientTransactionId` | `string` | Required | Must be the same as the `client_transaction_id` supplied when calling `/signal/evaluate` | getClientTransactionId(): string | setClientTransactionId(string clientTransactionId): void |
| `returnCode` | `string` | Required | Must be a valid ACH return code (e.g. "R01") | getReturnCode(): string | setReturnCode(string returnCode): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id8",
  "secret": "secret8",
  "client_transaction_id": "client_transaction_id6",
  "return_code": "return_code6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

