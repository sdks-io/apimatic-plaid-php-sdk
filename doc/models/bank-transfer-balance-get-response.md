
# Bank Transfer Balance Get Response

Defines the response schema for `/bank_transfer/balance/get`

*This model accepts additional fields of type array.*

## Structure

`BankTransferBalanceGetResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `balance` | [`BankTransferBalance`](../../doc/models/bank-transfer-balance.md) | Required | - | getBalance(): BankTransferBalance | setBalance(BankTransferBalance balance): void |
| `originationAccountId` | `?string` | Required | The ID of the origination account that this balance belongs to. | getOriginationAccountId(): ?string | setOriginationAccountId(?string originationAccountId): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "balance": {
    "available": "available8",
    "transactable": "transactable6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "origination_account_id": "origination_account_id6",
  "request_id": "request_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

