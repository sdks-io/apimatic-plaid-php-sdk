
# W2 State and Local Wages

*This model accepts additional fields of type array.*

## Structure

`W2StateAndLocalWages`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `state` | `?string` | Optional | State associated with the wage. | getState(): ?string | setState(?string state): void |
| `employerStateIdNumber` | `?string` | Optional | State identification number of the employer. | getEmployerStateIdNumber(): ?string | setEmployerStateIdNumber(?string employerStateIdNumber): void |
| `stateWagesTips` | `?string` | Optional | Wages and tips from the specified state. | getStateWagesTips(): ?string | setStateWagesTips(?string stateWagesTips): void |
| `stateIncomeTax` | `?string` | Optional | Income tax from the specified state. | getStateIncomeTax(): ?string | setStateIncomeTax(?string stateIncomeTax): void |
| `localWagesTips` | `?string` | Optional | Wages and tips from the locality. | getLocalWagesTips(): ?string | setLocalWagesTips(?string localWagesTips): void |
| `localIncomeTax` | `?string` | Optional | Income tax from the locality. | getLocalIncomeTax(): ?string | setLocalIncomeTax(?string localIncomeTax): void |
| `localityName` | `?string` | Optional | Name of the locality. | getLocalityName(): ?string | setLocalityName(?string localityName): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "state": "state8",
  "employer_state_id_number": "employer_state_id_number4",
  "state_wages_tips": "state_wages_tips4",
  "state_income_tax": "state_income_tax0",
  "local_wages_tips": "local_wages_tips4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

