
# Income Verification Precheck Employer

*This model accepts additional fields of type array.*

## Structure

`IncomeVerificationPrecheckEmployer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Optional | The employer's name | getName(): ?string | setName(?string name): void |
| `taxId` | `?string` | Optional | The employer's tax id | getTaxId(): ?string | setTaxId(?string taxId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name2",
  "tax_id": "tax_id2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

