
# Liabilities Default Update Webhook

The webhook of type `LIABILITIES` and code `DEFAULT_UPDATE` will be fired when new or updated liabilities have been detected on a liabilities item.

*This model accepts additional fields of type array.*

## Structure

`LiabilitiesDefaultUpdateWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookType` | `string` | Required | `LIABILITIES` | getWebhookType(): string | setWebhookType(string webhookType): void |
| `webhookCode` | `string` | Required | `DEFAULT_UPDATE` | getWebhookCode(): string | setWebhookCode(string webhookCode): void |
| `itemId` | `string` | Required | The `item_id` of the Item associated with this webhook, warning, or error | getItemId(): string | setItemId(string itemId): void |
| `error` | [`Error`](../../doc/models/error.md) | Required | We use standard HTTP response codes for success and failure notifications, and our errors are further classified by `error_type`. In general, 200 HTTP codes correspond to success, 40X codes are for developer- or user-related failures, and 50X codes are for Plaid-related issues.  Error fields will be `null` if no error has occurred. | getError(): Error | setError(Error error): void |
| `accountIdsWithNewLiabilities` | `string[]` | Required | An array of `account_id`'s for accounts that contain new liabilities. | getAccountIdsWithNewLiabilities(): array | setAccountIdsWithNewLiabilities(array accountIdsWithNewLiabilities): void |
| `accountIdsWithUpdatedLiabilities` | `array` | Required | An object with keys of `account_id`'s that are mapped to their respective liabilities fields that changed.<br><br>Example: `{ "XMBvvyMGQ1UoLbKByoMqH3nXMj84ALSdE5B58": ["past_amount_due"] }` | getAccountIdsWithUpdatedLiabilities(): array | setAccountIdsWithUpdatedLiabilities(array accountIdsWithUpdatedLiabilities): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_type": "webhook_type8",
  "webhook_code": "webhook_code8",
  "item_id": "item_id4",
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
  "account_ids_with_new_liabilities": [
    "account_ids_with_new_liabilities7"
  ],
  "account_ids_with_updated_liabilities": {
    "key0": {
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

