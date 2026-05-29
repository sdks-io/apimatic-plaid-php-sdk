
# Sell Type

Selling an investment

*This model accepts additional fields of type array.*

## Structure

`SellType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `distribution` | `?string` | Optional | Outflow of assets from a tax-advantaged account | getDistribution(): ?string | setDistribution(?string distribution): void |
| `exercise` | `?string` | Optional | Exercise of an option or warrant contract | getExercise(): ?string | setExercise(?string exercise): void |
| `sell` | `?string` | Optional | Sell to close or decrease an existing holding | getSell(): ?string | setSell(?string sell): void |
| `sellShort` | `?string` | Optional | Sell to open a short position | getSellShort(): ?string | setSellShort(?string sellShort): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "distribution": "distribution8",
  "exercise": "exercise0",
  "sell": "sell0",
  "sell short": "sell short0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

