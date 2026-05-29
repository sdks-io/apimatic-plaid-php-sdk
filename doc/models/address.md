
# Address

A physical mailing address.

*This model accepts additional fields of type array.*

## Structure

`Address`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `data` | [`AddressData`](../../doc/models/address-data.md) | Required | Data about the components comprising an address. | getData(): AddressData | setData(AddressData data): void |
| `primary` | `?bool` | Optional | When `true`, identifies the address as the primary address on an account. | getPrimary(): ?bool | setPrimary(?bool primary): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "data": {
    "city": "city0",
    "region": "region6",
    "street": "street0",
    "postal_code": "postal_code2",
    "country": "country4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "primary": false,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

