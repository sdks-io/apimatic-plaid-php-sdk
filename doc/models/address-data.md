
# Address Data

Data about the components comprising an address.

*This model accepts additional fields of type array.*

## Structure

`AddressData`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `city` | `string` | Required | The full city name | getCity(): string | setCity(string city): void |
| `region` | `?string` | Required | The region or state<br>Example: `"NC"` | getRegion(): ?string | setRegion(?string region): void |
| `street` | `string` | Required | The full street address<br>Example: `"564 Main Street, APT 15"` | getStreet(): string | setStreet(string street): void |
| `postalCode` | `?string` | Required | The postal code | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Required | The ISO 3166-1 alpha-2 country code | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "city": "city4",
  "region": "region0",
  "street": "street4",
  "postal_code": "postal_code6",
  "country": "country8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

