
# Personal Finance Category 2

*This model accepts additional fields of type array.*

## Structure

`PersonalFinanceCategory2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `primary` | `string` | Required | A high level category that communicates the broad category of the transaction. | getPrimary(): string | setPrimary(string primary): void |
| `detailed` | `string` | Required | Provides additional granularity to the primary categorization. | getDetailed(): string | setDetailed(string detailed): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "primary": "primary6",
  "detailed": "detailed6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

