
# Item Public Token Exchange Response

ItemPublicTokenExchangeResponse defines the response schema for `/item/public_token/exchange`

*This model accepts additional fields of type array.*

## Structure

`ItemPublicTokenExchangeResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `accessToken` | `string` | Required | The access token associated with the Item data is being requested for. | getAccessToken(): string | setAccessToken(string accessToken): void |
| `itemId` | `string` | Required | The `item_id` value of the Item associated with the returned `access_token` | getItemId(): string | setItemId(string itemId): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "access_token": "access_token4",
  "item_id": "item_id6",
  "request_id": "request_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

