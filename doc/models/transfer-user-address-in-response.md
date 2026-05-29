
# Transfer User Address in Response

The address associated with the account holder.

*This model accepts additional fields of type array.*

## Structure

`TransferUserAddressInResponse`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `street` | `?string` | Required | The street number and name (i.e., "100 Market St."). | getStreet(): ?string | setStreet(?string street): void |
| `city` | `?string` | Required | Ex. "San Francisco" | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Required | The state or province (e.g., "California"). | getRegion(): ?string | setRegion(?string region): void |
| `postalCode` | `?string` | Required | The postal code (e.g., "94103"). | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Required | A two-letter country code (e.g., "US"). | getCountry(): ?string | setCountry(?string country): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "street": "street8",
  "city": "city2",
  "region": "region4",
  "postal_code": "postal_code0",
  "country": "country2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

