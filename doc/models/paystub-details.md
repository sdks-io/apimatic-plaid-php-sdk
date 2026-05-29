
# Paystub Details

An object representing details that can be found on the paystub.

*This model accepts additional fields of type array.*

## Structure

`PaystubDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `payPeriodStartDate` | `?DateTime` | Optional | Beginning date of the pay period on the paystub in the 'YYYY-MM-DD' format. | getPayPeriodStartDate(): ?\DateTime | setPayPeriodStartDate(?\DateTime payPeriodStartDate): void |
| `payPeriodEndDate` | `?DateTime` | Optional | Ending date of the pay period on the paystub in the 'YYYY-MM-DD' format. | getPayPeriodEndDate(): ?\DateTime | setPayPeriodEndDate(?\DateTime payPeriodEndDate): void |
| `payDate` | `?DateTime` | Optional | Pay date on the paystub in the 'YYYY-MM-DD' format. | getPayDate(): ?\DateTime | setPayDate(?\DateTime payDate): void |
| `paystubProvider` | `?string` | Optional | The name of the payroll provider that generated the paystub, e.g. ADP | getPaystubProvider(): ?string | setPaystubProvider(?string paystubProvider): void |
| `payFrequency` | [`?string(PayFrequency1)`](../../doc/models/pay-frequency-1.md) | Optional | The frequency at which the employee is paid. Possible values: `MONTHLY`, `BI-WEEKLY`, `WEEKLY`, `SEMI-MONTHLY`. | getPayFrequency(): ?string | setPayFrequency(?string payFrequency): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "pay_period_start_date": "2016-03-13",
  "pay_period_end_date": "2016-03-13",
  "pay_date": "2016-03-13",
  "paystub_provider": "paystub_provider8",
  "pay_frequency": "WEEKLY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

