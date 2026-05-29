
# Transaction Location

A representation of where a transaction took place

*This model accepts additional fields of type array.*

## Structure

`TransactionLocation`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `address` | `?string` | Required | The street address where the transaction occurred. | getAddress(): ?string | setAddress(?string address): void |
| `city` | `?string` | Required | The city where the transaction occurred. | getCity(): ?string | setCity(?string city): void |
| `region` | `?string` | Required | The region or state where the transaction occurred. | getRegion(): ?string | setRegion(?string region): void |
| `postalCode` | `?string` | Required | The postal code where the transaction occurred. | getPostalCode(): ?string | setPostalCode(?string postalCode): void |
| `country` | `?string` | Required | The ISO 3166-1 alpha-2 country code where the transaction occurred. | getCountry(): ?string | setCountry(?string country): void |
| `lat` | `?float` | Required | The latitude where the transaction occurred. | getLat(): ?float | setLat(?float lat): void |
| `lon` | `?float` | Required | The longitude where the transaction occurred. | getLon(): ?float | setLon(?float lon): void |
| `storeNumber` | `?string` | Required | The merchant defined store number where the transaction occurred. | getStoreNumber(): ?string | setStoreNumber(?string storeNumber): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "address": "address8",
  "city": "city8",
  "region": "region8",
  "postal_code": "postal_code4",
  "country": "country6",
  "lat": 198.3,
  "lon": 224.6,
  "store_number": "store_number8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

