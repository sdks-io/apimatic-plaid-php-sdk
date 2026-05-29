
# Verification Expired Webhook

Fired when an Item was not verified via automated micro-deposits after ten days since the automated micro-deposit was made.

*This model accepts additional fields of type array.*

## Structure

`VerificationExpiredWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookType` | `string` | Required | `AUTH` | getWebhookType(): string | setWebhookType(string webhookType): void |
| `webhookCode` | `string` | Required | `VERIFICATION_EXPIRED` | getWebhookCode(): string | setWebhookCode(string webhookCode): void |
| `itemId` | `string` | Required | The `item_id` of the Item associated with this webhook, warning, or error | getItemId(): string | setItemId(string itemId): void |
| `accountId` | `string` | Required | The `account_id` of the account associated with the webhook | getAccountId(): string | setAccountId(string accountId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_type": "webhook_type0",
  "webhook_code": "webhook_code0",
  "item_id": "item_id4",
  "account_id": "account_id8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

