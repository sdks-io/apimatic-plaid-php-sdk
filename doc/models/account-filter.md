
# Account Filter

Enumerates the account subtypes that the application wishes for the user to be able to select from. For more details refer to Plaid documentation on account filters.

*This model accepts additional fields of type array.*

## Structure

`AccountFilter`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `depository` | `?(string[])` | Optional | A list of account subtypes to be filtered. | getDepository(): ?array | setDepository(?array depository): void |
| `credit` | `?(string[])` | Optional | A list of account subtypes to be filtered. | getCredit(): ?array | setCredit(?array credit): void |
| `loan` | `?(string[])` | Optional | A list of account subtypes to be filtered. | getLoan(): ?array | setLoan(?array loan): void |
| `investment` | `?(string[])` | Optional | A list of account subtypes to be filtered. | getInvestment(): ?array | setInvestment(?array investment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "depository": [
    "depository9"
  ],
  "credit": [
    "credit0",
    "credit1",
    "credit2"
  ],
  "loan": [
    "loan5",
    "loan4",
    "loan3"
  ],
  "investment": [
    "investment9",
    "investment0"
  ],
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

