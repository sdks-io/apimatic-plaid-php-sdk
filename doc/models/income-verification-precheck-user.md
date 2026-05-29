
# Income Verification Precheck User

*This model accepts additional fields of type array.*

## Structure

`IncomeVerificationPrecheckUser`

## Fields

| Name | Type | Tags | Description | Getter | Setter |
|  --- | --- | --- | --- | --- | --- |
| `firstName` | `?string` | Optional | The user's first name | getFirstName(): ?string | setFirstName(?string firstName): void |
| `lastName` | `?string` | Optional | The user's last name | getLastName(): ?string | setLastName(?string lastName): void |
| `emailAddress` | `?string` | Optional | The user's email address | getEmailAddress(): ?string | setEmailAddress(?string emailAddress): void |
| `homeAddress` | [`?AddressData1`](../../doc/models/address-data-1.md) | Optional | Data about the components comprising an address. | getHomeAddress(): ?AddressData1 | setHomeAddress(?AddressData1 homeAddress): void |
| `additionalProperties` | `array<string, array>` | Optional | - | findAdditionalProperty(string key): array | additionalProperty(string key, array value): void |

## Example (as JSON)

```json
{
  "first_name": "first_name4",
  "last_name": "last_name2",
  "email_address": "email_address8",
  "home_address": {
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
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

