
# Account Filters Response

The `account_filters` specified in the original call to `/link/token/create`.

*This model accepts additional fields of type array.*

## Structure

`AccountFiltersResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `depository` | [`?DepositoryFilter`](../../doc/models/depository-filter.md) | Optional | A filter to apply to `depository`-type accounts | getDepository(): ?DepositoryFilter | setDepository(?DepositoryFilter depository): void |
| `credit` | [`?CreditFilter`](../../doc/models/credit-filter.md) | Optional | A filter to apply to `credit`-type accounts | getCredit(): ?CreditFilter | setCredit(?CreditFilter credit): void |
| `loan` | [`?LoanFilter`](../../doc/models/loan-filter.md) | Optional | A filter to apply to `loan`-type accounts | getLoan(): ?LoanFilter | setLoan(?LoanFilter loan): void |
| `investment` | [`?InvestmentFilter`](../../doc/models/investment-filter.md) | Optional | A filter to apply to `investment`-type accounts | getInvestment(): ?InvestmentFilter | setInvestment(?InvestmentFilter investment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "depository": {
    "account_subtypes": [
      "non-taxable brokerage account",
      "other"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "credit": {
    "account_subtypes": [
      "ugma",
      "utma",
      "variable annuity"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "loan": {
    "account_subtypes": [
      "checking",
      "savings",
      "money market"
    ],
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "investment": {
    "account_subtypes": [
      "consumer",
      "home"
    ],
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

