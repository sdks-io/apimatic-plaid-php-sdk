
# Transfer User Address in Request

The address associated with the account holder.

*This model accepts additional fields of type array.*

## Structure

`TransferUserAddressInRequest`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `street` | `?string` | Optional | The street number and name (i.e., "100 Market St."). | getStreet(): ?string | setStreet(?string street): void |
| `city` | `?string` | Optional | Ex. "San Francisco" | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Optional | The state or province (e.g., "California"). | getRegion(): ?string | setRegion(?string region): void |
| `postalCode` | `?string` | Optional | The postal code (e.g., "94103"). | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Optional | A two-letter country code (e.g., "US"). | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "street": "street0",
  "city": "city0",
  "region": "region6",
  "postal_code": "postal_code2",
  "country": "country4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

