
# Automatically Verified Webhook

Fired when an Item is verified via automated micro-deposits. We recommend communicating to your users when this event is received to notify them that their account is verified and ready for use.

*This model accepts additional fields of type array.*

## Structure

`AutomaticallyVerifiedWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookType` | `string` | Required | `AUTH` | getWebhookType(): string | setWebhookType(string webhookType): void |
| `webhookCode` | `string` | Required | `AUTOMATICALLY_VERIFIED` | getWebhookCode(): string | setWebhookCode(string webhookCode): void |
| `accountId` | `string` | Required | The `account_id` of the account associated with the webhook | getAccountId(): string | setAccountId(string accountId): void |
| `itemId` | `string` | Required | The `item_id` of the Item associated with this webhook, warning, or error | getItemId(): string | setItemId(string itemId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_type": "webhook_type2",
  "webhook_code": "webhook_code8",
  "account_id": "account_id0",
  "item_id": "item_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

