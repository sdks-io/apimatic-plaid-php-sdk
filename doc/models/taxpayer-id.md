
# Taxpayer Id

*This model accepts additional fields of type array.*

## Structure

`TaxpayerId`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `idType` | `?string` | Optional | Type of ID, e.g. 'SSN' | getIdType(): ?string | setIdType(?string idType): void |
| `last4Digits` | `?string` | Optional | Last 4 digits of unique number of ID.<br><br>**Constraints**: *Minimum Length*: `4`, *Maximum Length*: `4` | getLast4Digits(): ?string | setLast4Digits(?string last4Digits): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "id_type": "id_type4",
  "last_4_digits": "last_4_digits0",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

