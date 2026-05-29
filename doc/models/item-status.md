
# Item Status

An object with information about the status of the Item.

*This model accepts additional fields of type array.*

## Structure

`ItemStatus`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `investments` | [`?ItemStatusInvestments`](../../doc/models/item-status-investments.md) | Optional | Information about the last successful and failed investments update for the Item. | getInvestments(): ?ItemStatusInvestments | setInvestments(?ItemStatusInvestments investments): void |
| `transactions` | [`?ItemStatusTransactions`](../../doc/models/item-status-transactions.md) | Optional | Information about the last successful and failed transactions update for the Item. | getTransactions(): ?ItemStatusTransactions | setTransactions(?ItemStatusTransactions transactions): void |
| `lastWebhook` | [`?ItemStatusLastWebhook`](../../doc/models/item-status-last-webhook.md) | Optional | Information about the last webhook fired for the Item. | getLastWebhook(): ?ItemStatusLastWebhook | setLastWebhook(?ItemStatusLastWebhook lastWebhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "investments": {
    "last_successful_update": "2016-03-13T12:52:32.123Z",
    "last_failed_update": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "transactions": {
    "last_successful_update": "2016-03-13T12:52:32.123Z",
    "last_failed_update": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "last_webhook": {
    "sent_at": "2016-03-13T12:52:32.123Z",
    "code_sent": "code_sent2",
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

