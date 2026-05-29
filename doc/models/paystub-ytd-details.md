
# Paystub Ytd Details

The amount of income earned year to date, as based on paystub data.

*This model accepts additional fields of type array.*

## Structure

`PaystubYtdDetails`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `grossEarnings` | `?float` | Optional | Year-to-date gross earnings. | getGrossEarnings(): ?float | setGrossEarnings(?float grossEarnings): void |
| `netEarnings` | `?float` | Optional | Year-to-date net (take home) earnings. | getNetEarnings(): ?float | setNetEarnings(?float netEarnings): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "gross_earnings": 11.24,
  "net_earnings": 55.46,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

