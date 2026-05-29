
# Status Breakdown

A detailed breakdown of the institution's performance for a request type. The values for `success`, `error_plaid`, and `error_institution` sum to 1.

*This model accepts additional fields of type array.*

## Structure

`StatusBreakdown`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `success` | `float` | Required | The percentage of login attempts that are successful, expressed as a decimal. | getSuccess(): float | setSuccess(float success): void |
| `errorPlaid` | `float` | Required | The percentage of logins that are failing due to an internal Plaid issue, expressed as a decimal. | getErrorPlaid(): float | setErrorPlaid(float errorPlaid): void |
| `errorInstitution` | `float` | Required | The percentage of logins that are failing due to an issue in the institution's system, expressed as a decimal. | getErrorInstitution(): float | setErrorInstitution(float errorInstitution): void |
| `refreshInterval` | [`?string(RefreshInterval)`](../../doc/models/refresh-interval.md) | Optional | The `refresh_interval` may be `DELAYED` or `STOPPED` even when the success rate is high. This value is only returned for Transactions status breakdowns. | getRefreshInterval(): ?string | setRefreshInterval(?string refreshInterval): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "success": 66.52,
  "error_plaid": 103.46,
  "error_institution": 133.82,
  "refresh_interval": "STOPPED",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

