
# Pay Period Details

Details about the pay period.

*This model accepts additional fields of type array.*

## Structure

`PayPeriodDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `?DateTime` | Required | The pay period start date, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format: "yyyy-mm-dd". | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Required | The pay period end date, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format: "yyyy-mm-dd". | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `payDay` | `?DateTime` | Required | The date on which the paystub was issued, in [ISO 8601](https://wikipedia.org/wiki/ISO_8601) format ("yyyy-mm-dd"). | getPayDay(): ?\DateTime | setPayDay(?\DateTime payDay): void |
| `grossEarnings` | `?float` | Required | Total earnings before tax. | getGrossEarnings(): ?float | setGrossEarnings(?float grossEarnings): void |
| `checkAmount` | `?float` | Required | The net amount of the paycheck. | getCheckAmount(): ?float | setCheckAmount(?float checkAmount): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "start_date": "2016-03-13",
  "end_date": "2016-03-13",
  "pay_day": "2016-03-13",
  "gross_earnings": 169.08,
  "check_amount": 244.9,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

