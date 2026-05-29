
# Income Verification Precheck Military Info

*This model accepts additional fields of type array.*

## Structure

`IncomeVerificationPrecheckMilitaryInfo`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `isActiveDuty` | `?bool` | Optional | Is the user currently active duty in the US military | getIsActiveDuty(): ?bool | setIsActiveDuty(?bool isActiveDuty): void |
| `branch` | [`?string(Branch)`](../../doc/models/branch.md) | Optional | If the user is currently serving in the US military, the branch of the military they are serving in | getBranch(): ?string | setBranch(?string branch): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "is_active_duty": false,
  "branch": "NAVY",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

