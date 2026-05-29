
# Buy Type

Buying an investment

*This model accepts additional fields of type array.*

## Structure

`BuyType`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `assignment` | `?string` | Optional | Assignment of short option holding | getAssignment(): ?string | setAssignment(?string assignment): void |
| `contribution` | `?string` | Optional | Inflow of assets into a tax-advantaged account | getContribution(): ?string | setContribution(?string contribution): void |
| `buy` | `?string` | Optional | Purchase to open or increase a position | getBuy(): ?string | setBuy(?string buy): void |
| `buyToCover` | `?string` | Optional | Purchase to close a short position | getBuyToCover(): ?string | setBuyToCover(?string buyToCover): void |
| `dividendReinvestment` | `?string` | Optional | Purchase using proceeds from a cash dividend | getDividendReinvestment(): ?string | setDividendReinvestment(?string dividendReinvestment): void |
| `interestReinvestment` | `?string` | Optional | Purchase using proceeds from a cash interest payment | getInterestReinvestment(): ?string | setInterestReinvestment(?string interestReinvestment): void |
| `longTermCapitalGainReinvestment` | `?string` | Optional | Purchase using long-term capital gain cash proceeds | getLongTermCapitalGainReinvestment(): ?string | setLongTermCapitalGainReinvestment(?string longTermCapitalGainReinvestment): void |
| `shortTermCapitalGainReinvestment` | `?string` | Optional | Purchase using short-term capital gain cash proceeds | getShortTermCapitalGainReinvestment(): ?string | setShortTermCapitalGainReinvestment(?string shortTermCapitalGainReinvestment): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "assignment": "assignment8",
  "contribution": "contribution2",
  "buy": "buy6",
  "buy to cover": "buy to cover8",
  "dividend reinvestment": "dividend reinvestment2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

