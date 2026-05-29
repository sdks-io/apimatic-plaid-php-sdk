
# Total

An object representing both the current pay period and year to date amount for a category.

*This model accepts additional fields of type array.*

## Structure

`Total`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `canonicalDescription` | [`?string(CanonicalDescription)`](../../doc/models/canonical-description.md) | Optional | Commonly used term to describe the line item. | getCanonicalDescription(): ?string | setCanonicalDescription(?string canonicalDescription): void |
| `description` | `?string` | Optional | Text of the line item as printed on the paystub. | getDescription(): ?string | setDescription(?string description): void |
| `currentPay` | [`?Pay`](../../doc/models/pay.md) | Optional | An object representing a monetary amount. | getCurrentPay(): ?Pay | setCurrentPay(?Pay currentPay): void |
| `ytdPay` | [`?Pay`](../../doc/models/pay.md) | Optional | An object representing a monetary amount. | getYtdPay(): ?Pay | setYtdPay(?Pay ytdPay): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "canonical_description": "SOCIAL SECURITY EMPLOYEE TAX",
  "description": "description0",
  "current_pay": {
    "amount": 45.16,
    "currency": "currency4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "ytd_pay": {
    "amount": 28.98,
    "currency": "currency0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

