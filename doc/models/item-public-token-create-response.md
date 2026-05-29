
# Item Public Token Create Response

ItemPublicTokenCreateResponse defines the response schema for `/item/public_token/create`

*This model accepts additional fields of type array.*

## Structure

`ItemPublicTokenCreateResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `publicToken` | `string` | Required | A `public_token` for the particular Item corresponding to the specified `access_token` | getPublicToken(): string | setPublicToken(string publicToken): void |
| `expiration` | `?DateTime` | Optional | - | getExpiration(): ?\DateTime | setExpiration(?\DateTime expiration): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "public_token": "public_token4",
  "expiration": "2016-03-13T12:52:32.123Z",
  "request_id": "request_id6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

