
# Sandbox Item Reset Login Response

SandboxItemResetLoginResponse defines the response schema for `/sandbox/item/reset_login`

*This model accepts additional fields of type array.*

## Structure

`SandboxItemResetLoginResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `resetLogin` | `bool` | Required | `true` if the call succeeded | getResetLogin(): bool | setResetLogin(bool resetLogin): void |
| `requestId` | `string` | Required | A unique identifier for the request, which can be used for troubleshooting. This identifier, like all Plaid identifiers, is case sensitive. | getRequestId(): string | setRequestId(string requestId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "reset_login": false,
  "request_id": "request_id4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

