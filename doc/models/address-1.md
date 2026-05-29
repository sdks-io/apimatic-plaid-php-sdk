
# Address 1

The address of the employee.

*This model accepts additional fields of type array.*

## Structure

`Address1`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `city` | `?string` | Optional | The full city name. | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Optional | The region or state<br>Example: `"NC"` | getRegion(): ?string | setRegion(?string region): void |
| `street` | `?string` | Optional | The full street address<br>Example: `"564 Main Street, APT 15"` | getStreet(): ?string | setStreet(?string street): void |
| `postalCode` | `?string` | Optional | 5 digit postal code. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | The country of the address. | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "city": "city2",
  "region": "region8",
  "street": "street2",
  "postal_code": "postal_code4",
  "country": "country6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

