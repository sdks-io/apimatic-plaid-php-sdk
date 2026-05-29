
# Transfer Event Sync Response

Defines the response schema for `/transfer/event/sync`

*This model accepts additional fields of type array.*

## Structure

`TransferEventSyncResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `transferEvents` | [`TransferEvent[]`](../../doc/models/transfer-event.md) | Required | - | getTransferEvents(): array | setTransferEvents(array transferEvents): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "transfer_events": [
    {
      "event_id": 90,
      "timestamp": "2016-03-13T12:52:32.123Z",
      "event_type": "reversed",
      "account_id": "account_id8",
      "transfer_id": "transfer_id2",
      "origination_account_id": "origination_account_id6",
      "transfer_type": "debit",
      "transfer_amount": "transfer_amount8",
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
  ],
  "request_id": "request_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

