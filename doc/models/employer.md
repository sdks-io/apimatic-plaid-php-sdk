
# Employer

Data about the employer.

*This model accepts additional fields of type array.*

## Structure

`Employer`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `employerId` | `string` | Required | Plaid's unique identifier for the employer. | getEmployerId(): string | setEmployerId(string employerId): void |
| `name` | `string` | Required | The name of the employer | getName(): string | setName(string name): void |
| `address` | [`AddressDataNullable`](../../doc/models/address-data-nullable.md) | Required | - | getAddress(): AddressDataNullable | setAddress(AddressDataNullable address): void |
| `confidenceScore` | `float` | Required | A number from 0 to 1 indicating Plaid's level of confidence in the pairing between the employer and the institution (not yet implemented). | getConfidenceScore(): float | setConfidenceScore(float confidenceScore): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "employer_id": "employer_id0",
  "name": "name6",
  "address": {
    "city": "city6",
    "region": "region2",
    "street": "street6",
    "postal_code": "postal_code8",
    "country": "country0",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "confidence_score": 116.56,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

