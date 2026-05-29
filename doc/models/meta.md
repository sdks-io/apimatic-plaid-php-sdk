
# Meta

Allows specifying the metadata of the test account

*This model accepts additional fields of type array.*

## Structure

`Meta`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `string` | Required | The account's name | getName(): string | setName(string name): void |
| `officialName` | `string` | Required | The account's official name | getOfficialName(): string | setOfficialName(string officialName): void |
| `limit` | `float` | Required | The account's limit | getLimit(): float | setLimit(float limit): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name8",
  "official_name": "official_name0",
  "limit": 109.44,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

