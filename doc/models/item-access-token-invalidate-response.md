
# Item Access Token Invalidate Response

ItemAccessTokenInvalidateResponse defines the response schema for `/item/access_token/invalidate`

*This model accepts additional fields of type array.*

## Structure

`ItemAccessTokenInvalidateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `newAccessToken` | `string` | Required | The access token associated with the Item data is being requested for. | getNewAccessToken(): string | setNewAccessToken(string newAccessToken): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "new_access_token": "new_access_token4",
  "request_id": "request_id0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

