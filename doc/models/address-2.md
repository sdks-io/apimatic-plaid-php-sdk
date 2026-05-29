
# Address 2

*This model accepts additional fields of type array.*

## Structure

`Address2`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `city` | `?string` | Optional | The full city name. | getCity(): ?string | setCity(?string city): void |
| `street` | `?string` | Optional | The listed street address. | getStreet(): ?string | setStreet(?string street): void |
| `line1` | `?string` | Optional | Street address line 1. | getLine1(): ?string | setLine1(?string line1): void |
| `line2` | `?string` | Optional | Street address line 2. | getLine2(): ?string | setLine2(?string line2): void |
| `postalCode` | `?string` | Optional | 5 digit postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `region` | `?string` | Optional | The region or state<br>Example: `"NC"` | getRegion(): ?string | setRegion(?string region): void |
| `stateCode` | `?string` | Optional | The region or state<br>Example: `"NC"` | getStateCode(): ?string | setStateCode(?string stateCode): void |
| `country` | `?string` | Optional | The country of the address. | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "city": "city0",
  "street": "street0",
  "line1": "line12",
  "line2": "line24",
  "postal_code": "postal_code2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

