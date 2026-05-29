
# Employee

Data about the employee.

*This model accepts additional fields of type array.*

## Structure

`Employee`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `name` | `?string` | Required | The name of the employee. | getName(): ?string | setName(?string name): void |
| `address` | [`Address2`](../../doc/models/address-2.md) | Required | - | getAddress(): Address2 | setAddress(Address2 address): void |
| `maritalStatus` | `?string` | Optional | Marital status of the employee. | getMaritalStatus(): ?string | setMaritalStatus(?string maritalStatus): void |
| `taxpayerId` | [`?TaxpayerId`](../../doc/models/taxpayer-id.md) | Optional | - | getTaxpayerId(): ?TaxpayerId | setTaxpayerId(?TaxpayerId taxpayerId): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "name": "name6",
  "address": {
    "city": "city6",
    "street": "street6",
    "line1": "line18",
    "line2": "line20",
    "postal_code": "postal_code8",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "marital_status": "marital_status4",
  "taxpayer_id": {
    "id_type": "id_type8",
    "last_4_digits": "last_4_digits6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

