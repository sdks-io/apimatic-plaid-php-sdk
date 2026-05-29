
# Phone Number

A phone number

*This model accepts additional fields of type array.*

## Structure

`PhoneNumber`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | `string` | Required | The phone number. | getData(): string | setData(string data): void |
| `primary` | `bool` | Required | When `true`, identifies the phone number as the primary number on an account. | getPrimary(): bool | setPrimary(bool primary): void |
| `type` | [`string(Type)`](../../doc/models/type.md) | Required | The type of phone number. | getType(): string | setType(string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "data": "data2",
  "primary": false,
  "type": "home",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

