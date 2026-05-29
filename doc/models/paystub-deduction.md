
# Paystub Deduction

*This model accepts additional fields of type array.*

## Structure

`PaystubDeduction`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `type` | `?string` | Required | The description of the deduction, as provided on the paystub. For example: `"401(k)"`, `"FICA MED TAX"`. | getType(): ?string | setType(?string type): void |
| `isPretax` | `?bool` | Required | `true` if the deduction is pre-tax; `false` otherwise. | getIsPretax(): ?bool | setIsPretax(?bool isPretax): void |
| `total` | `?float` | Required | The amount of the deduction. | getTotal(): ?float | setTotal(?float total): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "type": "type2",
  "is_pretax": false,
  "total": 221.52,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

