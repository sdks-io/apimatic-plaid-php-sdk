
# Mortgage Interest Rate

Object containing metadata about the interest rate for the mortgage.

*This model accepts additional fields of type array.*

## Structure

`MortgageInterestRate`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `percentage` | `?float` | Required | Percentage value (interest rate of current mortgage, not APR) of interest payable on a loan. | getPercentage(): ?float | setPercentage(?float percentage): void |
| `type` | `?string` | Required | The type of interest charged (fixed or variable). | getType(): ?string | setType(?string type): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "percentage": 151.72,
  "type": "type6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

