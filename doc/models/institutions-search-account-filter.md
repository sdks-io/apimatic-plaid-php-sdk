
# Institutions Search Account Filter

*This model accepts additional fields of type array.*

## Structure

`InstitutionsSearchAccountFilter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `loan` | [`?(string(AccountSubtype)[])`](../../doc/models/account-subtype.md) | Optional | - | getLoan(): ?array | setLoan(?array loan): void |
| `depository` | [`?(string(AccountSubtype)[])`](../../doc/models/account-subtype.md) | Optional | - | getDepository(): ?array | setDepository(?array depository): void |
| `credit` | [`?(string(AccountSubtype)[])`](../../doc/models/account-subtype.md) | Optional | - | getCredit(): ?array | setCredit(?array credit): void |
| `investment` | [`?(string(AccountSubtype)[])`](../../doc/models/account-subtype.md) | Optional | - | getInvestment(): ?array | setInvestment(?array investment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "loan": [
    "cd",
    "paypal"
  ],
  "depository": [
    "retirement",
    "roth",
    "roth 401k"
  ],
  "credit": [
    "rrsp",
    "sep ira"
  ],
  "investment": [
    "construction"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

