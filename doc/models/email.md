
# Email

An object representing an email address

*This model accepts additional fields of type array.*

## Structure

`Email`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | `string` | Required | The email address. | getData(): string | setData(string data): void |
| `primary` | `bool` | Required | When `true`, identifies the email address as the primary email on an account. | getPrimary(): bool | setPrimary(bool primary): void |
| `type` | [`string(Type1)`](../../doc/models/type-1.md) | Required | The type of email account as described by the financial institution. | getType(): string | setType(string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "data": "data4",
  "primary": false,
  "type": "other",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

