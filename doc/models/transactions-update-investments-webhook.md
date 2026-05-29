
# Transactions Update Investments Webhook

Fired when new or canceled transactions have been detected on an investment account.

*This model accepts additional fields of type array.*

## Structure

`TransactionsUpdateInvestmentsWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookType` | `string` | Required | `INVESTMENTS_TRANSACTIONS` | getWebhookType(): string | setWebhookType(string webhookType): void |
| `webhookCode` | `string` | Required | `DEFAULT_UPDATE` | getWebhookCode(): string | setWebhookCode(string webhookCode): void |
| `itemId` | `string` | Required | The `item_id` of the Item associated with this webhook, warning, or error | getItemId(): string | setItemId(string itemId): void |
| `error` | [`?Error`](../../doc/models/error.md) | Optional | We use standard HTTP response codes for success and failure notifications, and our errors are further classified by `error_type`. In general, 200 HTTP codes correspond to success, 40X codes are for developer- or user-related failures, and 50X codes are for Plaid-related issues.  Error fields will be `null` if no error has occurred. | getError(): ?Error | setError(?Error error): void |
| `newInvestmentsTransactions` | `float` | Required | The number of new transactions reported since the last time this webhook was fired. | getNewInvestmentsTransactions(): float | setNewInvestmentsTransactions(float newInvestmentsTransactions): void |
| `canceledInvestmentsTransactions` | `float` | Required | The number of canceled transactions reported since the last time this webhook was fired. | getCanceledInvestmentsTransactions(): float | setCanceledInvestmentsTransactions(float canceledInvestmentsTransactions): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_type": "webhook_type6",
  "webhook_code": "webhook_code6",
  "item_id": "item_id2",
  "error": {
    "error_type": "RECAPTCHA_ERROR",
    "error_code": "error_code6",
    "error_message": "error_message6",
    "display_message": "display_message8",
    "request_id": "request_id4",
    "causes": [
      {
        "key1": "val1",
        "key2": "val2"
      },
      {
        "key1": "val1",
        "key2": "val2"
      },
      {
        "key1": "val1",
        "key2": "val2"
      }
    ],
    "status": 217.06,
    "documentation_url": "documentation_url6",
    "suggested_action": "suggested_action0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "new_investments_transactions": 70.96,
  "canceled_investments_transactions": 22.1,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

