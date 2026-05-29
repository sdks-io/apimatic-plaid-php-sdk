
# Mortgage Property Address

Object containing fields describing property address.

*This model accepts additional fields of type array.*

## Structure

`MortgagePropertyAddress`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `city` | `?string` | Required | The city name. | getCity(): ?string | setCity(?string city): void |
| `country` | `?string` | Required | The ISO 3166-1 alpha-2 country code. | getCountry(): ?string | setCountry(?string country): void |
| `postalCode` | `?string` | Required | The five or nine digit postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `region` | `?string` | Required | The region or state (example "NC"). | getRegion(): ?string | setRegion(?string region): void |
| `street` | `?string` | Required | The full street address (example "564 Main Street, Apt 15"). | getStreet(): ?string | setStreet(?string street): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "city": "city6",
  "country": "country0",
  "postal_code": "postal_code8",
  "region": "region2",
  "street": "street6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

