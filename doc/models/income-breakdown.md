
# Income Breakdown

An object representing a breakdown of the different income types on the paystub.

*This model accepts additional fields of type array.*

## Structure

`IncomeBreakdown`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | [`string(Type5)`](../../doc/models/type-5.md) | Required | The type of income. Possible values include:<br>`"regular"`: regular income<br>`"overtime"`: overtime income<br>`"bonus"`: bonus income | getType(): string | setType(string type): void |
| `rate` | `?float` | Required | The hourly rate at which the income is paid. | getRate(): ?float | setRate(?float rate): void |
| `hours` | `?float` | Required | The number of hours logged for this income for this pay period. | getHours(): ?float | setHours(?float hours): void |
| `total` | `?float` | Required | The total pay for this pay period. | getTotal(): ?float | setTotal(?float total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "regular",
  "rate": 190.0,
  "hours": 102.08,
  "total": 23.2,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

