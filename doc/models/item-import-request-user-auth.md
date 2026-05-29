
# Item Import Request User Auth

Object of user ID and auth token pair, permitting Plaid to aggregate a user’s accounts

*This model accepts additional fields of type array.*

## Structure

`ItemImportRequestUserAuth`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `userId` | `string` | Required | Opaque user identifier | getUserId(): string | setUserId(string userId): void |
| `authToken` | `string` | Required | Authorization token Plaid will use to aggregate this user’s accounts | getAuthToken(): string | setAuthToken(string authToken): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "user_id": "user_id2",
  "auth_token": "auth_token0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

