
# Sandbox Item Fire Webhook Response

SandboxItemFireWebhookResponse defines the response schema for `/sandbox/item/fire_webhook`

*This model accepts additional fields of type array.*

## Structure

`SandboxItemFireWebhookResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `webhookFired` | `bool` | Required | Value is `true`  if the test` webhook_code`  was successfully fired. | getWebhookFired(): bool | setWebhookFired(bool webhookFired): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "webhook_fired": false,
  "request_id": "request_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

