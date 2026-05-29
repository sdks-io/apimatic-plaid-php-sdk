
# Item Webhook Update Request

ItemWebhookUpdateRequest defines the request schema for `/item/webhook/update`

*This model accepts additional fields of type array.*

## Structure

`ItemWebhookUpdateRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `clientId` | `?string` | Optional | Your Plaid API `client_id`. The `client_id` is required and may be provided either in the `PLAID-CLIENT-ID` header or as part of a request body. | getClientId(): ?string | setClientId(?string clientId): void |
| `secret` | `?string` | Optional | Your Plaid API `secret`. The `secret` is required and may be provided either in the `PLAID-SECRET` header or as part of a request body. | getSecret(): ?string | setSecret(?string secret): void |
| `accessToken` | `string` | Required | The access token associated with the Item data is being requested for. | getAccessToken(): string | setAccessToken(string accessToken): void |
| `webhook` | `string` | Required | The new webhook URL to associate with the Item. | getWebhook(): string | setWebhook(string webhook): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "client_id": "client_id2",
  "secret": "secret4",
  "access_token": "access_token8",
  "webhook": "webhook8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

