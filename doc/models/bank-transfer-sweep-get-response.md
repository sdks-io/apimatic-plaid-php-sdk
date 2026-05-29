
# Bank Transfer Sweep Get Response

BankTransferSweepGetResponse defines the response schema for `/bank_transfer/sweep/get`

*This model accepts additional fields of type array.*

## Structure

`BankTransferSweepGetResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `sweep` | [`BankTransferSweep`](../../doc/models/bank-transfer-sweep.md) | Required | BankTransferSweep describes a sweep transfer. | getSweep(): BankTransferSweep | setSweep(BankTransferSweep sweep): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "sweep": {
    "id": 246,
    "transfer_id": "transfer_id8",
    "created_at": "2016-03-13T12:52:32.123Z",
    "amount": "amount4",
    "iso_currency_code": "iso_currency_code4",
    "sweep_account": {
      "account_number": "account_number2",
      "routing_number": "routing_number2",
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    },
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "request_id": "request_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

