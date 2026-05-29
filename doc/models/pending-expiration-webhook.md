
# Pending Expiration Webhook

Fired when an Item’s access consent is expiring in 7 days. Some Items have explicit expiration times and we try to relay this when possible to reduce service disruption. This can be resolved by having the user go through Link’s update mode.

*This model accepts additional fields of type array.*

## Structure

`PendingExpirationWebhook`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookType` | `string` | Required | `ITEM` | getWebhookType(): string | setWebhookType(string webhookType): void |
| `webhookCode` | `string` | Required | `PENDING_EXPIRATION` | getWebhookCode(): string | setWebhookCode(string webhookCode): void |
| `itemId` | `string` | Required | The `item_id` of the Item associated with this webhook, warning, or error | getItemId(): string | setItemId(string itemId): void |
| `consentExpirationTime` | `DateTime` | Required | The date and time at which the Item's access consent will expire, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format | getConsentExpirationTime(): \DateTime | setConsentExpirationTime(\DateTime consentExpirationTime): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_type": "webhook_type4",
  "webhook_code": "webhook_code6",
  "item_id": "item_id0",
  "consent_expiration_time": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

