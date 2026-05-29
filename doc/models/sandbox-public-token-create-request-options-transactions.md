
# Sandbox Public Token Create Request Options Transactions

SandboxPublicTokenCreateRequestOptionsTransactions is an optional set of parameters corresponding to transactions options.

*This model accepts additional fields of type array.*

## Structure

`SandboxPublicTokenCreateRequestOptionsTransactions`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `startDate` | `?DateTime` | Optional | The earliest date for which to fetch transaction history. Dates should be formatted as YYYY-MM-DD. | getStartDate(): ?\DateTime | setStartDate(?\DateTime startDate): void |
| `endDate` | `?DateTime` | Optional | The most recent date for which to fetch transaction history. Dates should be formatted as YYYY-MM-DD. | getEndDate(): ?\DateTime | setEndDate(?\DateTime endDate): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "start_date": "2016-03-13",
  "end_date": "2016-03-13",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

